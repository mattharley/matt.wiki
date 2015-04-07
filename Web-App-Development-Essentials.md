# Click Web App Development Essentials

## Tools
These are the tools that you absolutely must have and why

|  Tool   |     What it does     |            Why you need it               | Included in Anaconda? |
|---------|----------------------|------------------------------------------|-----------------------|
| Django  | Makes backend web development easy | Whaaaat? You don't know why? Just use it and find out... | Yes |
| [dj-database-url](https://pypi.python.org/pypi/dj-database-url) | URL-encodes database connections | Small Django extension which allows you to set database connections in an application & platform agnostic way. (Note, if you want to take the next step, consider [django-environ](https://django-environ.readthedocs.org/en/latest/) ) | No |
| [dj-static](http://www.kennethreitz.org/essays/introducing-dj-static) | Serves static media better than Django | A Django extension for serving static files simply and effectively | No |
| [django-debug-toolbar](https://github.com/django-debug-toolbar/django-debug-toolbar) | Debugging for Django | Because debugging. | No |
| [nose](http://nose.readthedocs.org/en/latest/) and [django-nose](https://github.com/django-nose/django-nose) | A better testing framework for Python and Django | Because testing. | Yes |
| redis and django-redis | Fast caching of your site | Redis is an advanced key-value-pair database which can be used as your [Django Cache storage](http://michal.karzynski.pl/blog/2013/07/14/using-redis-as-django-session-store-and-cache-backend/) to speed up your web application | Yes |


## Platforms, Architectures and Philosophies

The following is a list of Platforms, Architecture and Philosophies that Click Engineering projects are built on.

### [Django](https://www.djangoproject.com/)

The web framework for perfectionists with deadlines. Probably the most extensive Python-Web-Framework out there. Does so many things out of the box.

### [Heroku](https://www.heroku.com/home)

Platform for deploying web applications. [Goes well with Django](https://devcenter.heroku.com/articles/getting-started-with-django)

### [12Factor App](http://12factor.net/)

A philosophy for making your web app simple, scalable, easy to deploy and develop and suited to modern cloud platforms.

