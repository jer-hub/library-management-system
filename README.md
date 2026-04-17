# Library Management System

A Django-based web application for managing a library catalog, departments, and user access.

## Features

- Public catalog view with:
  - Book listing
  - Title search
  - Department-based filtering
  - Pagination
- Authentication with a custom user model (email-based login)
- Role-based access for users in the **Administrators** group
- Admin management dashboard for:
  - Books (create, update, delete, search, paginate)
  - Departments (create, update, delete, paginate)
  - Users (create, update, delete, search, paginate, administrator assignment)
- HTMX-powered partial updates for management workflows

## Tech Stack

- Python 3
- Django 5
- SQLite (development default)
- HTMX + Bootstrap 5
- WhiteNoise (static file serving)

## Project Structure

```text
.
├── customuserauth/         # Custom user model, auth forms/views, auth URLs, admin group command
├── management/             # Book/Department/User models, forms, views, management templates
├── project/                # Project config, settings, root URLs, home view/forms
├── templates/              # Shared templates (base layout, navbar, home page)
├── static/                 # Source static assets
├── staticfiles/            # Collected static files
├── manage.py
└── requirements.txt
```

## Local Setup

1. Clone the repository and move into it.
2. Create and activate a virtual environment.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Apply database migrations:

```bash
python manage.py migrate
```

5. Create the `Administrators` group used for management authorization:

```bash
python manage.py create_administrator_group
```

6. (Optional) Create a Django superuser:

```bash
python manage.py createsuperuser
```

7. Start the development server:

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/`.

## URL Overview

- `/` - Public book catalog
- `/auth/login/` - Login
- `/auth/register/` - Register
- `/auth/logout/` - Logout
- `/management/books/` - Book management (administrators only)
- `/management/departments/` - Department management (administrators only)
- `/management/users/` - User management (administrators only)
- `/admin/` - Django admin

## Running Tests

```bash
python manage.py test
```

## Production Notes

`project.settings.production` expects:

- `SECRET_KEY`
- `ALLOWED_HOSTS`
- `DATABASE_URL`

Set `DJANGO_SETTINGS_MODULE=project.settings.production` for production deployments.
