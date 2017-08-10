This file, and the files for [models](models.html), [views](views.html), and [templates](templates.html), are a summary of the [django documentation](https://docs.djangoproject.com/) to allow quickly looking up common usage, which is spread over several pages in the official documentation.

These pages are written in english, as opposed to the rest of the wiki, because it's not site specific, and to make it more natural to use programming nomenclature.

- [What is django?](#what-is-django)
- [Getting started](#getting-started)
- [File structure](#file-structure)
- [URLs](#urls)
    - [Including other URL configs](#including-other-url-configs)
    - [Naming URLs](#naming-urls)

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
[Django docs](https://docs.djangoproject.com/en/1.11/topics/http/urls/)

To be able to access your webpage, you must first bind it to a URL, which you do in `<project>/urls.py`. Here is an example of such a file:

```python
from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'^articles/2003/$', views.special_case_2003),
    url(r'^articles/([0-9]{4})/$', views.year_archive),
    url(r'^articles/([0-9]{4})/([0-9]{2})/$', views.month_archive),
    url(r'^articles/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/(?P<day>[0-9]{2})/$', views.article_detail),
]
```

All URLs are created with the `url()` function, and collected in the `urlpatterns` list. This is still a regular python file, so you could do some fancy programming tricks to simplify things, but it's usually not necessary.

URLs are defined using [regular expressions](https://en.wikipedia.org/wiki/Regular_expression), which makes them very flexible but also difficult to get right. You can use [this site](http://regexr.com/) to learn and test them.

The first URL in the example is very simple; it just sends all requests with the URL `https://www.<domain>.com/articles/2003/` to the [view](views.html) `views.special_case_2003`. In the future we'll leave off the `<domain>` part of the URL. The `^` means beginning of string, and `$` means end. If we left these off it would match stuff like `lasjdflajslfjaarticles/2003/jalkjflkasjdlfka`, which we usually don't want.

The second URL is a little more complex. `[0-9]` means that it matches any number between 0 and 9, inclusive. The `{4}` means that it will match exactly 4 digits. The parenthesis around the expression means that it will be captured and sent to the view as a positional argument. This means that if we go to the URL `articles/1234/` it calls the function `views.year_archive(request, "1234")`. Note that the argument is always a string, even if it's guaranteed to be a number, so you must convert it before using it.

The last URL shows off named capture groups. When a opening parenthesis is followed by `?P<name>` the value captured by that group is passed as a named parameter to the view. So, if we go to the URL `articles/2017/08/10/` it calls the function `views.article_detail(request, year="2017", month="08", day="10")`.

## Including other URL configs
[Django docs](https://docs.djangoproject.com/en/1.11/topics/http/urls/#including-other-urlconfs)

When your project starts to grow and you get many apps, the URL config file can get pretty big. Then it's usually best to split it up and put a piece in each app. Take this example:

```python
from django.conf.urls import url

from community.views import forum, user_detail, user_list
from contact.views import contact_info, contact_form

urlpatterns = [
    url(r'^community/forum/$', forum),
    url(r'^community/user/([0-9]{4})/$', user_detail),
    url(r'^community/users/$', user_list),
    url(r'^contact/$', contact_info),
    url(r'^contact/form$', contact_form),
]
```

If we create a urls.py in each app (the file name doesn't really matter, but it's a nice convention), we can do this instead:

```python
# <project>/urls.py
from django.conf.urls import include, url

urlpatterns = [
    url(r'^community/', include('community.urls')),
    url(r'^contact/', include('contact.urls')),
]
```

```python
# community/urls.py
from django.conf.urls import url

from .views import forum, user_detail, user_list

urlpatterns = [
    url(r'^forum/$', forum),
    url(r'^user/([0-9]{4})/$', user_detail),
    url(r'^users/$', user_list),
]
```

```python
# contact/urls.py
from django.conf.urls import url

from .views import contact_info, contact_form

urlpatterns = [
    url(r'^$', contact_info),
    url(r'^form$', contact_form),
]
```

Notice that when a URL is sent to another URLconf, it removes the part that it already matched. Also, we leave of the `$` so that the included file can match the rest.

## Naming URLs
[Django docs](https://docs.djangoproject.com/en/1.11/topics/http/urls/#naming-url-patterns)

When we are linking to other parts of the website, we usually don't want to write the full URL. The way around this is with named URL patterns. Take a look at this:

```python
from django.conf.urls import url

from . import views

urlpatterns = [
    url(r'^articles/$', views.archive, name='archive'),
    url(r'^articles/([0-9]{4})/$', views.year_archive, name='year_archive'),
    url(r'^articles/(?<year>[0-9]{4})/(?<month>[0-9]{2})/$', views.month_archive, name='month_archive'),
]
```

When we want to link to these pages in the future, we just use these names. If we want to link to the first URL in a view we use `{% url 'archive' %}`. In a view we do this:

```python
from django.urls import reverse

reverse('archive')
```

If the URL name is set dynamically you might want `reverse_lazy` instead.

When the URL takes a parameter, we simply pass it like this:

```djhtml
# In template
{% url 'year_archive' 2017 %}
{% url 'month_archive' year=2017 month=07 %}
```

```python
# In python
from django.urls import reverse

reverse('year_archive', args=[2017])
reverse('month_archive', kwargs={'year': 2017, 'month': 7})
```