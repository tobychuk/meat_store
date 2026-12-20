# Meat Store

A Django web app for a meat shop to keep track of customers who buy on credit. It stores client details, records debts (money owed and amount of meat taken), shows which debts are due on which day, flags overdue debts, and keeps a log of every change.

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/279eb124-d3f0-410d-aa37-d2f47a2a221b" />


<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/63c46880-38c5-4cfc-a94e-17c3ffc7f5a6" />

## Features

- **Client management**: add clients with name, phone numbers, address and photos of both passport sides; search and browse the client list
- **Debt tracking**: record the debt amount, quantity of meat, issue date and return date, and mark a debt as paid or not paid
- **Overdue detection**: debts are automatically flagged as expired when the return date has passed
- **Calendar view**: see debts due on each date
- **Archive**: browse closed (paid) debts
- **Audit log**: every update to a debt is logged with the user who made it
- **Authentication**: login required for all pages
- **Admin panel**: full data management through Django admin

## Tech stack

- Python 3.8 to 3.10
- Django 3.2
- PostgreSQL
- django-filter
- pandas
- Pillow
- Tabler (UI) and TinyMCE, bundled in `backend/static`

## Project structure

```
meat_store/
├── manage.py
└── backend/
    ├── apps/crm/        # models, views, forms, filters, templates
    ├── config/          # settings, urls, wsgi/asgi
    └── static/          # CSS, JS, images
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/tobychuk/meat_store
cd meat_store
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

```bash
# Linux / macOS
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install "Django>=3.2,<4.0" psycopg2-binary django-filter pandas Pillow
```

If pandas fails to install because of a Python version conflict, try `pip install "pandas<2"`.

### 4. Set up PostgreSQL

Open `psql` (on Windows, use **SQL Shell (psql)** from the Start menu, or run `psql -U postgres`) and run:

```sql
CREATE USER meat_user WITH PASSWORD 'admin';
CREATE DATABASE meat_store OWNER meat_user;
```

On PostgreSQL 15 or newer, also grant schema access:

```sql
\c meat_store
GRANT ALL ON SCHEMA public TO meat_user;
```

These credentials match the defaults in `backend/config/settings.py`:

| Setting  | Value        |
|----------|--------------|
| Database | `meat_store` |
| User     | `meat_user`  |
| Password | `admin`      |
| Host     | `127.0.0.1`  |
| Port     | `5432`       |

Change them in `settings.py` if you use different values.

### 5. Run migrations and create an admin user

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 6. Start the server

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000 and sign in with the superuser you created.

## Main pages

| URL                       | Description                    |
|---------------------------|--------------------------------|
| `/`                       | Home page                      |
| `/authenticate/`          | Login                          |
| `/clients/list`           | Client list                    |
| `/clients/`               | Client search                  |
| `/client/add`             | Add a new client               |
| `/client/detail/<id>`     | Client details and their debts |
| `/debts_calendar/`        | Debt calendar                  |
| `/debts_list/<date>/`     | Debts due on a given date      |
| `/archive/debts_list/`    | Archive of closed debts        |
| `/admin/`                 | Django admin panel             |

## Configuration notes

- Language is set to `ky-Ky` and time zone to `Asia/Bishkek` in `settings.py`.
- Uploaded passport photos are saved to `media/documents/`.
- Static files are collected into `staticfiles/` with `python manage.py collectstatic`.

## Security notice

The settings file currently contains a hardcoded database password and a development `SECRET_KEY`. Before deploying to production:

- Move secrets to environment variables
- Set `DEBUG = False`
- Restrict `ALLOWED_HOSTS`
- Change the database password

## License

No license specified.
