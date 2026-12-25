# Tax Payment Tracking System

A Django web application for recording and tracking company tax payments, built as a database project.

## What it does

- Add a tax payment record (company, amount, status, due date, tax rate, and optional payment date)
- View all records in a table
- Update an existing record
- Delete a record
- Filter records by due date, with the filtered results also available as JSON

## Tech stack

- Python
- Django (project generated with Django 3.0)
- SQLite (default database in `settings.py`)
- HTML template (`index.html`) for the form and records table

## How it works

- `models.py` defines the `TaxPayments` model: `company`, `amount`, `payment_date`, `status` (`Paid` / `Unpaid`), `due_date`, and `tax_rate`.
- `views.py` handles creating records from the form (with basic required-field validation), updating, deleting, and returning records for a given due date as JSON.
- `urls.py` routes:
  - `/` — payment form and list of records
  - `/delete/<record_id>/` — delete a record
  - `/update_tax_payment/` — update a record
  - `/get_records_by_due_date/?due_date=<date>` — records for a due date (JSON)

## Running locally

> **TODO (Mohd):** The repository currently contains the project files flattened at the top level (plus `Tax_Payement_Tracking_System.zip`), and there is no `requirements.txt` or `manage.py` in the repo root, so the steps below will not work as-is from a fresh clone. Before publishing this README, either restore the standard Django project layout (`manage.py`, app package, `templates/`) and add a `requirements.txt`, or replace this section with the exact steps that work with the files as committed.

```bash
git clone https://github.com/afroz1101/DataBase-Project.git
cd DataBase-Project
python -m venv env
source env/bin/activate        # Windows: env\Scripts\activate
pip install django             # TODO: replace with requirements.txt once added
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/ in your browser.

## What this project demonstrates

- Building a small full-stack CRUD application with Django models, views, URL routing, and templates
- Working with a relational database (SQLite) through Django's ORM
- Handling form input, validation, and a JSON endpoint

## Author

Afroz Mohd
