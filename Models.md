Models are a key part of django, as they are the basis for interactions with the database. Each model is a python class that django automatically translates into a table in the database, and the class attributes are translated into fields in the table. When you need to create, edit, or search for objects, you only need to call class methods and edit attributes. This makes models very easy to work with, and the same code can be used on several different types of databases with little to no changes.

In addition to being easy to work with, models are also very flexible and powerfull. If you need some special behaviour, you'll usally only need to overload a method. As you only overload the methods you need to change, the code is only as complex as it needs to be. A model can be 10 lines or 1000 lines, depending on how much you need to micromanage. Django handles the rest.

[Django docs on models](https://docs.djangoproject.com/en/1.11/topics/db/models/)

# Creating a model

Models live in the `<app>/models.py` file. A simple model can look like this:

```python
from django.db import models

class Person(models.Model):
    first_name = models.CharField("first name", max_length=30)
    last_name = models.CharField("last name", max_length=30)
```

As you see, all models are a subclass of [django.db.models.Model](https://docs.djangoproject.com/en/1.11/ref/models/instances/#django.db.models.Model). The class has to attributes, which are [CharFields](https://docs.djangoproject.com/en/1.11/ref/models/fields/#django.db.models.CharField). These will be turned into text fields in the database.

The first argument is a human-readable name for the field, that will be used in auto-generated forms. This is the first argument for all types of fields, except [ForeignKey](https://docs.djangoproject.com/en/1.11/ref/models/fields/#django.db.models.ForeignKey), [ManyToManyField](https://docs.djangoproject.com/en/1.11/ref/models/fields/#django.db.models.ManyToManyField), and [OneToOneField](https://docs.djangoproject.com/en/1.11/ref/models/fields/#django.db.models.OneToOneField).

A list of all fields and options can be found [here](https://docs.djangoproject.com/en/1.11/ref/models/fields/).

# Apply models to database
To make django transfer your models to the database you need to run these two commands:

```sh
python manage.py makemigrations
python manage.py migrate
```

The first command analyses the models, and creates a SQL file that can be applied to the database. This will detect the changes you have done, sometimes asking to confirm if you have renamed something. It will not overwrite your existing models, only apply the changes since the last time you ran a migration.

The next command executes the SQL files in the database.

# Overriding default functionality
If you need to do something special with a model, like checking if a text field is in the correct format, you need to override the default methods. Django has several methods that handles different aspects of the model, and you'll probably only need to override one or two of them.

## Validation
If you need some special validation for the model before it is saved to the database, you should override the `clean()` method, like this:

```python
from django.db import models

class Person(models.Model):
    first_name = models.CharField("first name", max_length=30)
    last_name = models.CharField("last name", max_length=30)

    def clean(self):
        
```