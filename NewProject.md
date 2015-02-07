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
echo -e "export DEBUG=True\nexport T='--app={project}-test'\nexport P='--app={project}'" > .env
# Activate the environment variables
cd ..
cd {project}
# Essential Addons
for addon in heroku-postgresql logentries:tryit newrelic:wayne pgbackups:auto-week rediscloud; do heroku addons:add $addon $T; done
for addon in heroku-postgresql logentries:tryit newrelic:wayne pgbackups:auto-week rediscloud; do heroku addons:add $addon $P; done
```

# Prerequesites
1. http://brew.sh/
1. `brew install python`
1. https://toolbelt.heroku.com/
1. https://virtualenvwrapper.readthedocs.org/en/latest/
1. https://github.com/kennethreitz/autoenv