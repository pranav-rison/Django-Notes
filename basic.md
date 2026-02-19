DJANGO BASIC SETUP NOTES
========================

This file is a step-by-step guide. Each command is preceded by why it is used.

-----------------------------------
1. Create and activate a virtual environment
-----------------------------------

Why: Isolate project dependencies from the global Python installation.
python -m venv flaskvenv

Why: Activate the virtual environment (Windows).
flaskvenv\Scripts\activate

-----------------------------------
2. Alternative way to create venv (virtualenv)
-----------------------------------

Why: Install virtualenv if you prefer it over the built-in venv.
pip3 install virtualenv

Why: Create a virtual environment with a custom name.
virtualenv .name

Why: Activate the virtual environment (Windows).
name\Scripts\activate

-----------------------------------
3. Install Django and verify
-----------------------------------

Why: Install Django inside the active virtual environment.
pip3 install django

Why: Confirm Django is installed and check the version.
django-admin --version

-----------------------------------
4. Start a Django project and run it
-----------------------------------

Why: Create a new Django project folder.
django-admin startproject myproject

Why: Move into the project folder to access manage.py.
cd myproject

Why: Start the local development server.
python manage.py runserver

-----------------------------------
5. Create an app and wire it into the project
-----------------------------------

Why: Create a Django app to hold your main logic and templates.
python manage.py startapp main

Why: Let Django know this app exists.
Open settings.py and add "main" inside INSTALLED_APPS.

Why: Store HTML templates in the app.
Create a templates folder inside the main app folder.

-----------------------------------
6. URLs and views basics
-----------------------------------

Why: Map the home page route in Django.
Use path("", home) to point the root URL to the home view.

Note: In Django, "" is the root URL. In Flask, "/" is the root URL.

-----------------------------------
7. Template engines and syntax notes
-----------------------------------

Jinja is used in Flask. Django uses its own template language (DTL).
"is" and "==" are different: "is" checks identity, "==" checks equality.

-----------------------------------
8. Database and models
-----------------------------------

Note: Django provides an ORM and a database layer out of the box.
Relational databases store data in tables (like an Excel sheet).

Why: Define database columns using models in main/models.py.

```python
from django.db import models

# Create your models here.
class Student(models.Model):
	name = models.CharField(max_length=100)
	grade = models.CharField(max_length=1)
```

Why: Create migration files from your models.
python manage.py makemigrations

Why: Apply migrations to create/update database tables.
python manage.py migrate

-----------------------------------
9. Django admin setup
-----------------------------------

Why: Register models so they appear in the admin panel.
Open main/admin.py and add:

```python
from django.contrib import admin
from .models import Student

# Register your models here.
admin.site.register(Student)
```

Why: Create an admin user account.
python manage.py createsuperuser

Why: Log into the admin site to manage data.
Visit http://127.0.0.1:8000/admin and sign in.
