## Initialize a blog

Create a new directory to store your blog application, and enter it.

```shell
mkdir my_blog
cd my_blog
```

Then execute this command:

```shell
delogx init
```

and follow the instructions to finish the initialization.

## Deployment

You should have already initialized a blog before deploying.

### Deploy in a WSGI container

We use [Gunicorn](http://gunicorn.org/) as an example. First, install gunicorn with pip:

```shell
pip3 install gunicorn
```

To start a DelogX server, run:

```shell
gunicorn -w 4 --chdir <your_blog_path> -b <address>:<port> uwsgi:application
```

We recommand you to setup gunicorn in a process manager such as systemd or pm2, and deploy that behind an Nginx proxy.

### Deploy behind Nginx proxy

Follow the steps in [the documentation of Flask](http://flask.pocoo.org/docs/1.0/deploying/wsgi-standalone/#proxy-setups).

### Deploy on Apache 2 (mod_wsgi)

Follow the steps in [the documentation of Flask](http://flask.pocoo.org/docs/1.0/deploying/mod_wsgi/), but use <your_blog_path>/uwsgi.py as the wsgi file.
