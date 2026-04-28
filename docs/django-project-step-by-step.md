# Django 6.0 Project Setup (Step by Step)

This guide is based on the official Django installation documentation:
[How to install Django (Django 6.0)](https://docs.djangoproject.com/en/6.0/topics/install/#installing-distribution-package)

## 1) Install Python

1. Download and install the latest Python from:
   [python.org/downloads](https://www.python.org/downloads/)
2. Verify installation:

```bash
python --version
```

> On Windows, if `python` does not work, use:
>
> ```bash
> py --version
> ```

## 2) Create a project folder

```bash
mkdir my_django_app
cd my_django_app
```

## 3) Create and activate virtual environment (recommended)

Create virtual environment:

```bash
python -m venv .venv
```

Activate virtual environment:

- Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

- macOS/Linux:

```bash
source .venv/bin/activate
```

## 4) Install Django

Official recommended installation:

```bash
python -m pip install Django
```

Verify Django:

```bash
python -m django --version
```

## 5) Create a new Django project

Run this inside your project folder:

```bash
django-admin startproject config .
```

This creates:
- `manage.py`
- `config/` (settings, urls, wsgi/asgi files)

## 6) Run initial database migration

```bash
python manage.py migrate
```

## 7) Create admin user (optional but recommended)

```bash
python manage.py createsuperuser
```

Follow prompts for username/email/password.

## 8) Start development server

```bash
python manage.py runserver
```

Open in browser:
- App: <http://127.0.0.1:8000/>
- Admin: <http://127.0.0.1:8000/admin/>

## 9) Create your first app

```bash
python manage.py startapp core
```

Then add `core` to `INSTALLED_APPS` in `config/settings.py`.

## 10) Freeze dependencies

```bash
pip freeze > requirements.txt
```

---

## Alternative: Install distribution package

The official docs note that some OS distributions provide Django packages.  
This may simplify dependency management but often provides an older Django version.

See official section:
[Installing a distribution-specific package](https://docs.djangoproject.com/en/6.0/topics/install/#installing-distribution-package)

---

## Notes from official docs

- Use SQLite for quick local development by default.
- For production, prefer the same DB in development and production (for example PostgreSQL).
- If deploying with Apache, use `mod_wsgi` when needed.
