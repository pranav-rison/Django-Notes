# Django Notes

Quick links:

- [Basic Setup](basic.md)
- [Forms Notes](Form.md)

## Django commands and purpose

Common Django commands (including the ones from the notes), grouped by task.

### Typical workflow (new project)

```bash
python -m venv flaskvenv
flaskvenv\Scripts\activate
pip3 install django
django-admin startproject myproject
cd myproject
python manage.py startapp main
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Typical workflow (new project using virtualenv)

```bash
pip3 install virtualenv
virtualenv .name
name\Scripts\activate
pip3 install django
django-admin startproject myproject
cd myproject
python manage.py startapp main
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

### Admin login

After `createsuperuser` and `runserver`, open the admin site:

- http://127.0.0.1:8000/admin

### Production checklist (common)

| Command | Purpose |
| --- | --- |
| `python manage.py check --deploy` | Run deployment checks for production settings. |
| `python manage.py collectstatic` | Collect static files to `STATIC_ROOT`. |
| `python manage.py makemigrations` | Make migrations before deploying schema changes. |
| `python manage.py migrate` | Apply migrations in the production database. |

### Static files setup (quick note)

Add basic static file settings in `settings.py`:

```python
STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"
```

Create a `static` folder in your app(s) for local development, then run:

```bash
python manage.py collectstatic
```

### Media files (user uploads)

Add basic media settings in `settings.py`:

```python
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

During development, serve media files by adding to your project `urls.py`:

```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

### requirements.txt (dependencies)

Why: Share the exact packages used in your project.

```bash
pip freeze > requirements.txt
```

Why: Install dependencies from the file on another machine.

```bash
pip install -r requirements.txt
```

### REST API basics (Django REST Framework)

Why: Build JSON APIs for mobile/web clients.

```bash
pip install djangorestframework
```

Add to `INSTALLED_APPS`:

```python
"rest_framework",
```

Example API view:

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response

@api_view(["GET"])
def hello_api(request):
	return Response({"message": "Hello, API"})
```

### Class-based views (CBV) overview

Why: Reuse common patterns and reduce boilerplate.

```python
from django.views import View
from django.shortcuts import render

class HomeView(View):
	def get(self, request):
		return render(request, "home.html")
```

URL example:

```python
from .views import HomeView

path("", HomeView.as_view(), name="home")
```

### Authentication (login/logout/register)

Why: Use Django's built-in auth system for user accounts.

Login and logout URLs:

```python
from django.contrib.auth import views as auth_views

path("login/", auth_views.LoginView.as_view(), name="login"),
path("logout/", auth_views.LogoutView.as_view(), name="logout"),
```

Basic register view (function-based):

```python
from django.contrib.auth.forms import UserCreationForm
from django.shortcuts import render, redirect

def register(request):
	if request.method == "POST":
		form = UserCreationForm(request.POST)
		if form.is_valid():
			form.save()
			return redirect("login")
	else:
		form = UserCreationForm()
	return render(request, "register.html", {"form": form})
```

### Settings overview (common)

Why: These settings control how your app runs in development vs production.

```python
DEBUG = True
ALLOWED_HOSTS = []
SECRET_KEY = "your-secret-key"
```

### Django vs Flask vs FastAPI

High-level differences to help you choose the right framework.

| Feature | Django | Flask | FastAPI |
| --- | --- | --- | --- |
| Style | Full-stack framework | Microframework | Modern API framework |
| Built-in ORM | Yes | No (use extensions) | No (use SQLAlchemy, etc.) |
| Admin panel | Yes (built-in) | No | No |
| Default templating | Django templates | Jinja2 | Jinja2 (optional) |
| API focus | General web apps | General web apps | APIs first |
| Async support | Partial (ASGI) | Partial (with extensions) | Strong native async |
| Validation | Forms, models | Extensions | Pydantic models |
| Best for | Full web apps, admin-heavy apps | Small apps, flexible setups | Fast APIs, microservices |
| Learning curve | Medium | Easy | Medium |

When to choose which:
- Choose Django for full web apps where you want admin, ORM, auth, and a lot built in.
- Choose Flask for small or custom apps where you want full control and minimal structure.
- Choose FastAPI for high-performance APIs, strong validation, and async-first services.

Decision flowchart:

```mermaid
flowchart TD
	A[What are you building?]
	A --> B{API-first service?}
	B -->|Yes| C[FastAPI]
	B -->|No| D{Need admin, ORM, auth built-in?}
	D -->|Yes| E[Django]
	D -->|No| F[Flask]
```

Detailed decision flowchart:

```mermaid
flowchart TD
	A[Start] --> B{Team size / project scale?}
	B -->|Small team, small app| C{Need built-in admin/ORM/auth?}
	B -->|Medium or large project| D{Want a full-stack framework?}
	C -->|Yes| E[Django]
	C -->|No| F{API-first or async-heavy?}
	D -->|Yes| E
	D -->|No| F
	F -->|Yes| G[FastAPI]
	F -->|No| H{Prefer minimal setup?}
	H -->|Yes| I[Flask]
	H -->|No| J{Prefer built-in ORM?}
	J -->|Yes| E
	J -->|No| I
	G --> K{Need strongest type validation?}
	K -->|Yes| G
	K -->|No| I
```

### Environment setup

| Command | Purpose |
| --- | --- |
| `python -m venv flaskvenv` | Create a virtual environment. |
| `flaskvenv\Scripts\activate` | Activate the virtual environment on Windows. |
| `pip3 install virtualenv` | Install `virtualenv` (alternative to built-in `venv`). |
| `virtualenv .name` | Create a virtual environment using `virtualenv`. |
| `name\Scripts\activate` | Activate the `virtualenv` environment on Windows. |
| `pip3 install django` | Install Django in the active environment. |
| `django-admin --version` | Verify Django installation and version. |

### Project and app

| Command | Purpose |
| --- | --- |
| `django-admin startproject myproject` | Create a new Django project. |
| `cd myproject` | Enter the project folder to access `manage.py`. |
| `python manage.py startapp main` | Create a Django app inside the project. |

### Development

| Command | Purpose |
| --- | --- |
| `python manage.py runserver` | Run the local development server. |
| `python manage.py shell` | Open the Django shell with ORM access. |
| `python manage.py check` | Run system checks for common issues. |
| `python manage.py test` | Run tests for installed apps. |

### Database and migrations

| Command | Purpose |
| --- | --- |
| `python manage.py makemigrations` | Generate migration files from models. |
| `python manage.py migrate` | Apply migrations to the database. |
| `python manage.py showmigrations` | List migrations and their applied status. |
| `python manage.py sqlmigrate app_name 0001` | Show the SQL for a specific migration. |
| `python manage.py dbshell` | Open a database shell using Django settings. |
| `python manage.py flush` | Remove all data from the database (keeps tables). |

### Data import and export

| Command | Purpose |
| --- | --- |
| `python manage.py dumpdata app_name.ModelName > data.json` | Export data to JSON fixtures. |
| `python manage.py loaddata data.json` | Load data from JSON fixtures. |

### Admin and auth

| Command | Purpose |
| --- | --- |
| `python manage.py createsuperuser` | Create an admin user for `/admin`. |
| `python manage.py changepassword username` | Change a user's password. |

### Static files and deployment

| Command | Purpose |
| --- | --- |
| `python manage.py collectstatic` | Gather static files into `STATIC_ROOT` for deployment. |

### Internationalization (i18n)

| Command | Purpose |
| --- | --- |
| `python manage.py makemessages -l en` | Create translation files for i18n. |
| `python manage.py compilemessages` | Compile translation files for i18n. |
