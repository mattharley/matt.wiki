# Contributing to a Django Project
Please configure all the prerequisites as listed on:
https://github.com/mattharley/matt/wiki/Django-Python-Heroku-Platform-Requirements

# Assumptions
`${PROJECT}` is the name of your project for all of the steps below

# Joining an existing project
* New Virtual Environment: 
```
mkvirtualenv ${PROJECT}
cdvirtualenv
git clone git@github.com:mattharley/acs.git  //SSH
cd ${PROJECT}
```
**Warning**: If you clone with https it is _very difficult_ to then switch over to an SSH connection!! If you intend to use SSH then clone with SSH...

Install the project dependancies
`pip install -r requirements.txt`

Add a remote for your local repository
`git remote add heroku-test https://git.heroku.com/{PROJECT}-test.git`

