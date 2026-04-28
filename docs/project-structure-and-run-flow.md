# Project Structure and Run Flow

This document describes the current structure of this Django project and the flow to run it locally.

## 1) Current Project Structure

```text
architecture/
├─ docs/
│  ├─ django-project-step-by-step.md
│  └─ project-structure-and-run-flow.md
└─ src/
   ├─ .venv/                    # local Python virtual environment
   ├─ .gitignore                # ignore local/runtime artifacts
   ├─ db.sqlite3                # SQLite database file
   ├─ manage.py                 # Django management entry point
   ├─ config/                   # Django project config package
   │  ├─ __init__.py
   │  ├─ asgi.py                # ASGI application
   │  ├─ settings.py            # global settings (DB, middleware, apps, etc.)
   │  ├─ urls.py                # root URL routes
   │  └─ wsgi.py                # WSGI application
   └─ core/                     # Django app (feature module)
      ├─ __init__.py
      ├─ admin.py               # admin registrations
      ├─ apps.py                # app config
      ├─ models.py              # database models
      ├─ tests.py               # unit/integration tests
      ├─ views.py               # request handlers
      └─ migrations/            # migration files
```

## 2) How This Project Runs (High-Level Flow)

1. Run a command through `manage.py`.
2. Django reads configuration from `config/settings.py`.
3. URL routing starts at `config/urls.py`.
4. Requests are processed through middleware configured in `settings.py`.
5. Views (for app routes) return responses.
6. Data access goes through models and the configured database (`db.sqlite3` by default).

## 3) Step-by-Step Run Flow (Local Development)

From project root `architecture/`:

### Step 1: Go to source folder

```bash
cd src
```

### Step 2: Activate virtual environment

- Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

- macOS/Linux:

```bash
source .venv/bin/activate
```

### Step 3: Install dependencies (if needed)

If Django is not installed yet:

```bash
python -m pip install Django
```

### Step 4: Apply migrations

```bash
python manage.py migrate
```

### Step 5: (Optional) Create admin account

```bash
python manage.py createsuperuser
```

### Step 6: Run development server

```bash
python manage.py runserver
```

Open:
- App: <http://127.0.0.1:8000/>
- Admin: <http://127.0.0.1:8000/admin/>

## 4) Common Development Commands

Run from `src/`:

```bash
# Create a new app
python manage.py startapp <app_name>

# Create migrations for model changes
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Run tests
python manage.py test
```

## 5) Notes for This Repository

- Database is currently SQLite (`src/db.sqlite3`).
- `.venv/` and `db.sqlite3` are ignored in `src/.gitignore`.
- If you want to use the `core` app actively, add `'core'` in `INSTALLED_APPS` in `src/config/settings.py`.
