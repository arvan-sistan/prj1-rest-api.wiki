# Gunicorn | 🦄
## What is Gunicorn ?
```css
Gunicorn 'Green Unicorn' is a Python WSGI (Web Server Gateway Interface) HTTP Server for UNIX. It's a pre-fork worker model. The Gunicorn server is broadly compatible with various web frameworks, simply implemented, light on server resources, and fairly speedy.
```

## What is WSGI ?
```css
WSGI is the Web Server Gateway Interface. It is a specification that describes how a web server communicates with web applications, and how web applications can be chained together to process one request.
```

## How I can use it ?
```css
In this project I write an flask api, so I can run my api with this WSGI server
```
![](./gunicorn.jpg)

Installation
```sh
pip install gunicorn
apt install gunicorn
```

## Running (Without config)
```sh
gunicorn wsgi:app

## wsgi = your python script without .py
## app  = Runable function name in your python script
```

## Running with config file 
<blockquote>
we have many options for running an application with gunicorn, I use some of them for running my app and if you want to know more about this options in detail you can read this <a href="https://docs.gunicorn.org/en/stable/settings.html">page</a>
</blockquote>
<br>

```sh
--bind 0.0.0.0:5000            = You can bind your gunicorn server on another ip:port
--pid  /home/user/app/app.pid  = In this pid file you can see master pid of gunicorn
-w  4                          = You can set number of instance that you want  
loglevel                       = 'debug' | 'info' | 'warning' | 'error' | 'critical'
accesslog                      = path of access log file 
access_log_format              = format of log record
errorlog                       = path of error log file

# For running app with this options we can create an config.py file and put them into it
```

```py
# config.py

bind = '0.0.0.0:5000'
pid  = 'app.pid'
workers = 4
loglevel = 'debug'
accesslog = 'access.log'
access_log_format = '%(h)s %(l)s %(u)s %(t)s "%(r)s" %(s)s %(b)s "%(f)s" "%(a)s"'
errorlog = 'error.log'
```
Then for running app with this file we can pass it with --config flag

```sh
gunicorn --config config.py
```

## Good Luck

