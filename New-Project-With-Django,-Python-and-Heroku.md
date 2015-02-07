# Starting a new project

1. New repository on Github: https://github.com/new
1. New Virtual Environment: 
```
mkvirtualenv {project}
cdvirtualenv
git clone https://github.com/mattharley/{project}.git
cd {project}
```
1. Install the essentials
```
easy_install readline
pip install Django south dj-database-url dj-static django-debug-toolbar django-nose django-redis gunicorn ipdb ipython mock newrelic nose psycopg2 pytz python-dateutil redis requests static wsgiref
pip freeze > requirements.txt
```
1. New app on Heroku: 
TODO: update to a [app.json](https://devcenter.heroku.com/articles/setting-up-apps-using-the-heroku-platform-api) file
```
heroku create {project}
heroku create {project}-test
git remote add heroku-test https://git.heroku.com/{project}-test.git
# Switch debug on and also now we can refer to test at $T and production at $P
echo -e "export DEBUG=True\nexport T='--app={project}-test'\nexport P='--app={project}'\n" > .env
# Activate the environment variables
cd ..
cd {project}
# Essential Addons
for addon in heroku-postgresql logentries:tryit newrelic:wayne pgbackups:auto-week rediscloud; do heroku addons:add $addon $T; done
for addon in heroku-postgresql logentries:tryit newrelic:wayne pgbackups:auto-week rediscloud; do heroku addons:add $addon $P; done
```
1. Create our project and app
```
django-admin startproject {project}_project
django-admin startapp {project}
mv {project}_project {project}_project_parent
mv {project}_project_parent/*
rm -rf {project}_project_parent/
```
1. Awesome Heroku Settings Template
```
```
1. Set the secret key as an environment variable
```
heroku config:set SECRET_KEY='{YOUR_SECRET_KEY}' $P
# TODO: this should probably be a different secret key
heroku config:set SECRET_KEY='{YOUR_SECRET_KEY}' $T
echo -e "export SECRET_KEY='9)ex17e8tq96s38sw*dms_-_l%rwp34yfw&5e58g0ows__3x97'\n" >> .env
```
1. Database setup
```
createdb {project}
createdb {project}-test
chmod +x ./manage.py
./manage.py syncdb
```
1. Django Static Files
```
# {project}_project/wsgi.py
import os
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "{project}_project.settings")

from django.core.wsgi import get_wsgi_application
from dj_static import Cling
application = Cling(get_wsgi_application())

```
1. SMOKE TEST!
```
# server
./manage.py runserver
open http://127.0.0.1:8000/admin/

# tests
./manage.py test
```
# Prerequesites
1. http://brew.sh/
1. `brew install python`
1. https://toolbelt.heroku.com/
1. https://virtualenvwrapper.readthedocs.org/en/latest/
1. https://github.com/kennethreitz/autoenv