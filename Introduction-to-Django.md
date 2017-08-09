
# What is django?
[Django](https://www.djangoproject.com/) is a python framework for making websites that offers many features that makes it fast and easy to use.

# Getting started
To get started and learning the fundamentals of django, I recommend going through the [django tutorial](https://www.djangoproject.com/start/). It guides you through installation, and setting up a simple app.

# File structure
When you create a new project using `django-admin startproject <project>`, the following file structure is created:

```
<project>/
    manage.py
    <project>/
        __init__.py
        settings.py
        urls.py
        wsgi.py
```

- **manage.py** is an executable which is used to run all commands for the django project.
- **\_\_init\_\_.py** is a, often empty, file that defines a python module. It means that you can do this: `import <project>.settings`
- **settings.py** is the main settings file.
- **urls.py** is the main file that defines which URL that leads to which page. More on this [here](#URLs).
- **wsgi.py** is a handle that a webserver like apache or nginx uses to serve the website. You won't have to use this until you deploy your site.

From now on all paths will be relative to the inner project folder, e.g. `<project>/settings.py`.

# URLs
To be able to access your webpage, you must first bind it to a URL, which you do in `<project>/urls.py`.