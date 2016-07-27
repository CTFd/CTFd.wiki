![CTFd logo](https://raw.githubusercontent.com/isislab/CTFd/master/CTFd/static/original/img/logo.png)

**Welcome to CTFd** - the easy to use CTF framework that powers CSAW CTF. 

This wiki is where you can find information on deploying CTFd and efficiently running your CTF.

**Basic Installation:**
 1. `./prepare.sh` to install dependencies using apt.
 2. Modify [CTFd/config.py](https://github.com/isislab/CTFd/blob/master/CTFd/config.py) to your liking.
 3. Use `python serve.py` in a terminal to drop into debug mode.
 4. [Here](http://flask.pocoo.org/docs/0.10/deploying/) are some Flask deployment options

**CTFTime Integration:**

CTFd supports the [CTFTime minimal scoreboard feed feature](https://ctftime.org/json-scoreboard-feed) by keeping the `/scores` endpoint inline with the CTFTime requirements. This means that you merely need to provide CTFTime `http://<CTF_URL>/scores` for CTFTime to have your CTF's scoreboard. `/scores` is also used by CTFd for it's own scoreboard updates. 
