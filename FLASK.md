# Install de python3.4 + Flask (web framework)#
[install pip] https://packaging.python.org/install_requirements_linux/#installing-pip-setuptools-wheel-with-linux-package-managers
```bash
$sudo apt-get install python3-pip
```
# Install Flask#
[install Flask] http://flask.pocoo.org/docs/0.11/installation/
```bash
$sudo apt-get install python-virtualenv
$mkdir myproject
$cd myproject
$ virtualenv venv
New python executable in venv/bin/python
Installing setuptools, pip............done.
$ . venv/bin/activate

And if you want to go back to the real world, use the following command:
$ deactivate
```
[1st step on FLASK] https://teamtreehouse.com/library/flask-basics/welcome-to-flask/first-steps
```python
$nano simpl_app.py
from flask import Flask

app = Flask(__name__)

@app.route('/')
def index():
    return "Hello from Treehouse"

app.run(debug=True, port=8000, host='0.0.0.0')
```
http://localhost:8000   -----> Hello from Treehouse.

# REBOOT#
```bash
$cd myproject
$ . venv/bin/activate
$ python simple_app.py
```
http://localhost:8000   -----> Hello from Treehous