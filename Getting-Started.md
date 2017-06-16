## <a name="starting-ctfd"></a> Starting CTFd

CTFd can be started a number of ways.

The simplest is to use Docker to create a local sandboxed CTFd instance. 

> Install instructions for Docker can be found [online](https://docs.docker.com/compose/install/).

Once docker and docker-compose are installed CTFd can simply be started with:

```
git clone https://github.com/CTFd/CTFd.git
cd CTFd/
docker-compose up
```

CTFd will be running on http://localhost:8000.

Alternatively, if you wish to use a more development like setup, you can use the Flask debug server. 

First install all required Python libraries by running:

`pip install -r requirements.txt`

Then start the Flask debug server with:

`python serve.py`

CTFd will now be running on http://localhost:4000.

After navigating to CTFd (http://localhost:8000 or http://localhost:4000 by default), you will see a setup page where you can choose the name of your Capture The Flag and the credentials for the first admin user. 