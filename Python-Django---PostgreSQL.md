# Python Django + PostgreSQL

You could use this example app as a base for your new project or as a guide to Dockerize your existing Django app.

The example app is minimal but it wires up a number of things you might use in a real world Django app, but at the same time it's not loaded up with a million personal opinions.

**This app is using Django 5.1.6 and Python 3.13.2**. The screenshot doesn't get updated every time I bump the versions:

## What Django Docker Guides Wrong

Most guides get dockerising your Django project wrong in three ways:

### 1. Using `runserver` Command in Production

This command is not intended to be used in production. You lose out on a lot of performance. To solve this use [Gunicorn](https://gunicorn.org/).

### 2. Guides Completely Ignore Serving Static Files

Many guides leave you with a broken product, where the CSS isn't loading in.

### 3. Django-admin Breaks

Django admin doesn't work most of the time with CSS and other static assets not loading.

## Notable opinions and extensions

Django is an opinionated framework and I've added a few extra opinions. Here's a few (but not all) note worthy additions and changes.

- Packages and extensions:
  * [gunicorn](https://gunicorn.org/) for an app server in both development and production.
  * [whitenoise](https://github.com/evansd/whitenoise) for serving static files.
  * [django-debug-toolbar](https://github.com/django-commons/django-debug-toolbar) for displaying info about a request.

Install the packages.

```
pipenv install gunicorn whitenoise
```

Install development dependencies.

```
pipenv install django-debug-toolbar --dev
```

> [!NOTE]
> Gunicorn and White Noise configuration isn't written up in detail here yet — see [White Noise's own docs](https://whitenoise.readthedocs.io/en/stable/django.html) for the Django-specific setup in the meantime.

## Run `pip freeze`

```
pipenv pip freeze > requirements.txt
```

## Acknowledgements

A list of resources that I found helpful.

- [Docker + Django: Containerize the Right Way with Nginx, Postgresql & Gunicorn - Better Stack on YouTube](https://youtu.be/1v3lqIITRJA?si=p2H9IJg_eZNsaJ9j)
- [Docker Django Example - Nick Janetakis on GitHub](https://github.com/nickjj/docker-django-example)
