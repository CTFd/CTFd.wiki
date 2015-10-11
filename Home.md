![CTFd logo](https://raw.githubusercontent.com/isislab/CTFd/master/CTFd/static/img/logo.png)

**Welcome to CTFd** - the easy to use CTF framework that powers CSAW CTF. 

This wiki is where you can find information on deploying CTFd and efficiently running your CTF.

Basic Installation:
 1. `./prepare.sh` to install dependencies using apt.
 2. Modify [CTFd/config.py](https://github.com/isislab/CTFd/blob/master/CTFd/config.py) to your liking.
 3. Use `python serve.py` in a terminal to drop into debug mode.
 4. [Here](http://flask.pocoo.org/docs/0.10/deploying/) are some Flask deployment options