# Click Web App Development Essentials

## Tools
These are the tools that you absolutely must have and why

|  Tool   |     What it does     |            Why you need it               | Included in Anaconda? |
|---------|----------------------|------------------------------------------|-----------------------|
| Django  | Makes backend web development easy | Whaaaat? You don't know why? Just use it and find out... | Yes |
| [dj-database-url](https://pypi.python.org/pypi/dj-database-url) | URL-encodes database connections | Small Django extension which allows you to set database connections in an application & platform agnostic way. (Note, if you want to take the next step, consider [django-environ](https://django-environ.readthedocs.org/en/latest/) ) | No |
| [static](https://github.com/lukearno/static) and [dj-static](http://www.kennethreitz.org/essays/introducing-dj-static) | Serves static media better than Django | A Django extension for serving static files simply and effectively. _Note: Possible upgrade to [whitenoise](https://warehouse.python.org/project/whitenoise/) | No |
| [django-debug-toolbar](https://github.com/django-debug-toolbar/django-debug-toolbar) | Debugging for Django | Because debugging. | No |
| [nose](http://nose.readthedocs.org/en/latest/) and [django-nose](https://github.com/django-nose/django-nose) | A better testing framework for Python and Django | Because testing. | Yes |
| redis and django-redis | Fast caching of your site | Redis is an advanced key-value-pair database which can be used as your [Django Cache storage](http://michal.karzynski.pl/blog/2013/07/14/using-redis-as-django-session-store-and-cache-backend/) to speed up your web application | Yes |
| [gunicorn](http://gunicorn.org/) | Light-weight web server for Python | Much more light-weight than something like Apache, and integrates with Django & WSGI out of the box. Used for the Heroku platform as you need to install your own Web Server | Yes |
| [ipdb](http://www.djm.org.uk/enhance-pdb-debugging-ipdb-ipython/) | Python's 'pdb' debug tool with additional IPython functionality | If you are used to using pdb then you don't necessarily need this, but it's recommended as a better version if pdb | No. However Anaconda does come with IPython |
| [IPython](http://ipython.org/) | A powerful and versatile interactive Python interpreter | Just trust us. | Yes | [Mock](https://pypi.python.org/pypi/mock) | Allows you to 'mock' (stub) parts of your system to improve its testing capabilities | So that you can test your system more effectively with Unit Tests. (**Note** from Python 3.3 onwards, mock is included in the [standard Python library as unittest.mock](https://docs.python.org/3/library/unittest.mock.html#module-unittest.mock) | Yes |
| [psycopg2](http://initd.org/psycopg/) | Python DB interface module for Postgres | Click uses postgreSQL by default, and this is the most popular Python iterface to Postgres. | Yes |
| [pytz](http://pytz.sourceforge.net/) | Brings advanced timezone support to Python, allowing you to build apps using timezones without thinking too hard | Because timezones require thinking hard | Yes |
| [python-dateutil](https://dateutil.readthedocs.org/en/latest/) | Extensions to the standard python datetime module | Advanced date and time functions | Yes |
| [requests](http://docs.python-requests.org/en/latest/) | Advanced handling of HTTP requests | Because no-one likes urllib2. Or possibly ever did. (Unless of course you like httplib2...)  | Yes |
| [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) | Manages python dependencies on a per-project basis | Allows you to run multiple project on the same OS instance independently of each other | No, but VirtualEnv is |
| [AutoEnv](https://github.com/kennethreitz/autoenv) | Manipulate environment settings dependent on your folder location | Allows you to easily assign environment variables relevant only to your project | No |

## Platforms, Architectures and Philosophies

The following is a list of Platforms, Architecture and Philosophies that Click Engineering projects are built on.

### [Django](https://www.djangoproject.com/)

The web framework for perfectionists with deadlines. Probably the most extensive Python-Web-Framework out there. Does so many things out of the box.

### [Heroku](https://www.heroku.com/home)

Platform for deploying web applications. [Goes well with Django](https://devcenter.heroku.com/articles/getting-started-with-django)

### [12Factor App](http://12factor.net/)

A philosophy for making your web app simple, scalable, easy to deploy and develop and suited to modern cloud platforms.