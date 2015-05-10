apt-get install uwsgi-plugin-python3
--

```[uwsgi]
socket = /var/run/flask-uwsgi/flask-uwsgi.sock
base = /var/flask-uwsgi
app = app
module = %(app)
home = %(base)/venv
callable = app 
master = true
uid = 33
gid = 33
die-on-term = true
processes = 4
threads = 2
logger = file:/var/log/flask-uwsgi/flask-uwsgi.log```