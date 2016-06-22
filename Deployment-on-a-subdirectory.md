Introduction
------------

This page documents how to set up CTFd to run on a subdirectory.  I will assume that you are using nginx as your main server, and give examples for running from raw python (e.g. debug mode) and uWSGI.  All examples will use ``/ctf`` as the directory to mount CTFd on - feel free to ``s|/ctf|/[a-zA-Z0-9%/]+|g`` - and /var/www/ctfd as the location of the ctfd source code (again, modify as appropriate).

CTFd Configuration
------------------

Configuring CTFd to run on a subdirectory itself is not too difficult.  All that needs to be done is to add one line to ``CTFd/config.py``:

    APPLICATION_ROOT = '/ctf'

Running in Debug Mode
---------------------

Based off ``serve.py``, we're going to make another python script for serving in debug mode behind the nginx reverse proxy.  This code is based on [this](http://flask.pocoo.org/snippets/35/) middleware:

    from CTFd import create_app
    
    class ReverseProxied(object):
        # See flask.pocoo.org/snippets/35
        def __init__(self, app):
            self.app = app
    
        def __call__(self, environ, start_response):
            script_name = environ.get('HTTP_X_SCRIPT_NAME', '')
            if script_name:
                environ['SCRIPT_NAME'] = script_name
                path_info = environ['PATH_INFO']
                if path_info.startswith(script_name):
                    environ['PATH_INFO'] = path_info[len(script_name):]
                scheme = environ.get('HTTP_X_SCHEME')
                if scheme:
                    environ['wsgi.url_scheme'] = scheme
                return self.app(environ, start_response)
    
    app = create_app()
    app.wsgi_app = ReverseProxied(app.wsgi_app)
    app.run(debug=True, host="0.0.0.0", port=4000)

Then, add the following location block to the nginx configuration:

    location = /ctf { rewrite ^ /ctf/; }
    location /ctf {
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Scheme $scheme;
        proxy_set_header X-Script-Name /ctf;
        proxy_pass http://127.0.0.1:4000;
    }

Restart nginx, run ``python debug.py``, and you should be good!

Deploying with uWSGI
--------------------

In a production environment, you'll probably want to use a more efficient server.  One of the fastest for integration with nginx is uWSGI.  Configuring uWSGI is a bit tricky, and I'm going to assume your server runs debian - some modifications may be necessary for other distributions.

First, install the necessary uWSGI packages:

    # aptitude install uwsgi uwsgi-plugin-python

Create a simple ``wsgi.py`` file in your CTFd directory for a production server:

    from CTFd import create_app
    app = create_app()

Then, create a file at ``/etc/uwsgi/apps-available/ctfd.ini`` and fill it with the following, modifying the ``chdir`` and ``mount`` options as appropriate:

    [uwsgi]
    plugin = python
    module = wsgi
    
    master = true
    processes = 1
    threads = 1
    vacuum = true
    die-on-term = true
    
    chdir = /var/www/ctfd/
    wsgi-file = wsgi.py
    callable = app
    mount = /ctf=wsgi.py
    manage-script-name = true

Enable it:

    # cd /etc/uwsgi/apps-enabled
    # ln -s ../apps-available/ctfd.ini

Add the following to your nginx configuration, modifying the alias line as appropriate:

    location = /ctf { rewrite ^ /ctf/; }
    location /ctf { 
        include uwsgi_params;
        uwsgi_pass unix:/run/uwsgi/app/ctfd/socket;
    }
    # Don't need to go through WSGI
    location /ctf/static {
        alias /var/www/ctfd/CTFd/static;
    }

Then, all you should need to do is to restart the nginx and uwsgi services:

    # service nginx restart
    # service uwsgi restart

Main server log will be located in ``/var/log/uwsgi/app/ctfd.log``