# Django Project

My first Django project: one page, one view, one template. It is what I built while
learning Django, and it is kept as it is.

## What is in it

| Path | What it is |
| :--- | :--- |
| `manage.py` | the Django command line |
| `samy_gamal_el_shaeir1/` | the project: settings, root URLs, WSGI and ASGI entry points |
| `core/` | one app with a single view, `core/views.py`, which renders `templates/index.html` |
| `templates/index.html` | the page itself, a placeholder heading |

Two routes: `/` goes to `core.views.home`, and `/admin/` goes to the Django admin.

## Run it

```
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install "Django>=6.0,<6.1"
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/. For the admin at `/admin/`, run
`python manage.py createsuperuser` first.

## Notes

- `db.sqlite3` is not in the repository; `migrate` creates it. It is in `.gitignore`.
- `settings.py` is the file `django-admin startproject` generates, unedited: `DEBUG = True`,
  an empty `ALLOWED_HOSTS` and the generated development secret key. That is fine for
  running on your own machine and it is not ready to deploy.
- Written against Django 6.0.4 on Python 3.14.
