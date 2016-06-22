Guides to setting up CTFd under various SQL servers

SQLite
------

It works out of the box!  You're done!

PostgreSQL
----------

1. Install necessary packages.  For example, on debian:

    # aptitude install postgresql psycopg2

2. Create a database and user for CTFd:

    $ sudo -u postgres psql
    postgres=# CREATE USER ctfdbuser WITH ENCRYPTED PASSWORD 'foobar';
    postgres=# CREATE DATABASE ctfdb;
    postgres=# GRANT ALL PRIVILEGES ON DATABASE ctfdb TO ctfdbuser;
    postgres=# \q

3.  Modify the connection string in ``CTFd/config.py``:

    SQLALCHEMY_DATABASE_URI = 'postgresql://ctfdbuser:foobar@localhost/ctfdb'

That's all!

MySQL/MariaDB
-------------

**TODO**
    