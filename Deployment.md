There are a variety of ways to deploy CTFd using WSGI compliant servers. The Flask documentation tries not to lean towards any software setup, but there are some pitfalls to consider due to the design decisions of both Flask and these servers. The deployment configuration you choose will typically affect how many users can comfortably access your CTF. Flask deployment options are a little confusing so this page will break some of them down into simple instructions and cover the benefits or drawbacks of each option.

Also, we recommended using multiple worker/processes for whichever method you choose, since a single worker is rarely enough for more than a dozen users.

# The Secret Key

CTFd [automatically generates a secret session](https://github.com/isislab/CTFd/blob/master/CTFd/config.py#L5-L11) for itself named `.ctfd_secret_key`. This key is by default not committed into git by `.gitignore`. It is important that if for some reason you start to deploy CTFd on multiple servers that you either override this default value with a hardcoded value or you commit the `.ctfd_secret_key` into your source repository. 

To generate a secret key to replace in [config.py](https://github.com/isislab/CTFd/blob/master/CTFd/config.py#L26) you can run the following command: 

`python -c "import os; print repr(os.urandom(32))"`

# Database

In [CTFd/config.py](https://github.com/isislab/CTFd/blob/master/CTFd/config.py) the SQLALCHEMY_DATABASE_URI setting should be modified to support a database that is more performant than sqlite. My personal suggestion is MySQL or MariaDB, but PostgreSQL will work just fine. The associated documentation from SQLAlchemy is [here](http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls) and the database URI follows the following format:

`dialect+driver://username:password@host:port/database`

For MySQL the following example can be modified and used:

`mysql+pymysql://root:<YOUR_PASSWORD_HERE>@localhost/ctfd`

# Caching Server

CTFd makes use of [Flask-Caching](https://pythonhosted.org/Flask-Caching/) to implement its caching logic. In [config.py](https://github.com/isislab/CTFd/blob/master/CTFd/config.py#L127-L129) you can set the caching server with the following syntax:

`redis://user:password@localhost:6379/2`

In order to use a redis caching server you'll need to change the [CACHE_TYPE](https://github.com/isislab/CTFd/blob/master/CTFd/config.py#L127) in use from `simple` to `redis`

# Deployment

Once you have appropriately configured the secret key, database, caching server, and any other configuration values, you are ready to deploy CTFd using one of the following options. 

## Flask
The absolute simplest way to deploy CTFd merely involves running `python serve.py` to start Flask's built-in debugging server. This isn't recommended for anything but debugging or a CTF with under 50 users (classroom environments). To turn off debug mode and customize the port number, [serve.py](https://github.com/isislab/CTFd/blob/master/serve.py#L3) should be modified. 

## Docker

You can use also docker-compose and docker to build a CTFd container:

*In order to use docker-compose you will need a recent version of [Docker](https://docs.docker.com/engine/installation/)*

1. `pip install docker-compose`
2. `git clone https://github.com/isislab/CTFd.git`
3. `cd CTFd`
4. `docker-compose up`

*Note*: If you run into errors, try `docker-compose build --no-cache` and then `docker-compose up`

## gunicorn

gunicorn is most likely the easiest yet performant method of deploying CTFd. It is used by the associated [Dockerfile](https://github.com/isislab/CTFd/blob/master/Dockerfile) in the repo. Currently [ctfd.io](https://ctfd.io) uses nginx and gunicorn to host CTFd instances. There are two ways to deploy it:

##### Foreground

1. Install gunicorn from pip: `pip install gunicorn`
2. Run `gunicorn --bind 0.0.0.0:8000 -w 1 "CTFd:create_app()"`

This will run gunicorn in the foreground. 

##### Background

1. Install gunicorn from apt repository: `sudo apt-get install gunicorn`
2. Create gunicorn config file for CTFd: `sudo vim /etc/gunicorn.d/ctfd`


```
CONFIG = {
    'mode': 'wsgi',
    'working_dir': '/path/to/CTFd',
      'python': '/usr/bin/python',
    'user': 'daemon',
    'group': 'daemon',
    'args': (
        '--bind=0.0.0.0:8000',
        '--workers=1',
        '--umask=0027',
        '--log-level=info',
        '--access-logfile=/var/log/gunicorn/ctfd_access.log',
        'CTFd:create_app()',
    ),
}
```

3. Start the gunicorn service: `service gunicorn start`

This will run gunicorn in the background as a service. Ensure the correct file permissions are set, so that the above user set in the config file can access CTFd files. 

While gunicorn and uwsgi are similar, gunicorn is far easier to configure and is arguably all most CTFs need. 

## uwsgi

In my opinion, uwsgi is probably one of the more confusing ways of deploying CTFd, but it has native integration with nginx and can be used with other web server with a reverse proxy. 

1. Run `pip install uwsgi`
2. Run `uwsgi --http-socket :8080 -w CTFd:create_app() -p 4`. 
3. Adjust the `-p 4` switch to some appropriate value, it denotes the number of processes/workers to use for serving content. `uwsgi` documentation recommends `2*number of processors+1` for this.

Some individuals have reported that the SQLAlchemy Session in CTFd is not thread safe, meaning that you should probably run `uwsgi` with `--threads 1`

uwsgi does not use the standard logging mechanism most Flask devs will be used to so things like print statements will not show up in the server console. 

Instead of a normal print statement, use `print >> sys.stderr, msg` to print to the console. You can also use the [--tolog](http://uwsgi-docs.readthedocs.org/en/latest/Logging.html) switch to force logging to a file. 

## Tornado

Using Tornado is not recommended as Flask is synchronous which nullifies most benefits Tornado would bring. But for those who wish to setup CTFd in a means which can sustain more users than Flask very quickly, Tornado will work just fine. 

1. Run `pip install tornado` 
2. Modify [`serve.py`](https://github.com/isislab/CTFd/blob/master/serve.py) as follows and run `python serve.py`: 

```python
from tornado.wsgi import WSGIContainer
from tornado.httpserver import HTTPServer
from tornado.ioloop import IOLoop
from CTFd import create_app

app = create_app()
http_server = HTTPServer(WSGIContainer(app))
http_server.listen(8080) # Change the number here to listen on a different port
IOLoop.instance().start()
```

## Apache + mod_wsgi
The [Flask documentation](http://flask.pocoo.org/docs/0.10/deploying/mod_wsgi/) covers this option very well. The only exception will be that the wsgi file will look something like:

```python
import sys
sys.path.insert(0, '/path/to/the/application')

from CTFd import create_app
application = create_app()
```

The downside of Apache and mod_wsgi is that Apache tends to not run well on low resource web servers. I found that this option was easiest to get started with but [ctfd.io](https://ctfd.io) has since moved to nginx + gunicorn.

## Nginx + uwsgi
Again the [Flask documentation](http://flask.pocoo.org/docs/0.10/deploying/uwsgi/#configuring-nginx) covers this option very well. The only difference is that the uwsgi command will look different, run the following in the directory of serve.py:

`uwsgi -s /tmp/uwsgi.sock -w 'CTFd:create_app()'`

For most situations I would use the nginx configuration discussed that binds CTFd to the URL root.

I've found that nginx and uwsgi keep resource usage lower. But setting up uwsgi seemed rather confusing to me coming from mostly setting up Apache web servers. 