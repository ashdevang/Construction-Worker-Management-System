# Construction Worker Management System

A professional full-stack Flask and MongoDB web application for construction worker operations.

## Features

- Public homepage with construction-themed banner, company logo, responsive sidebar, enquiry form, about, and contact pages
- Admin authentication with dashboard cards, Chart.js analytics, worker CRUD, attendance, QR attendance, payments, projects, enquiries, reports, PDF salary slips, and Excel exports
- Worker authentication with profile, attendance history, salary details, payment history, salary slip download, and profile update
- MongoDB collections: `admins`, `workers`, `attendance`, `payments`, `enquiries`, and `projects`
- Bootstrap 5, Font Awesome, custom construction color theme, responsive tables, dark mode, and mobile-friendly navigation

## Setup

1. Create a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Start MongoDB locally and copy environment settings:

```powershell
Copy-Item .env.example .env
```

Update `MONGO_URI` in `.env` if your MongoDB server uses a different host or database.

4. Seed demo data:

```powershell
python database\seed.py
```

5. Run the app:

```powershell
python app.py
```

Open `http://127.0.0.1:5000`.

## Default Logins

- Admin: `admin` / `admin123`
- Worker: `W001` / `worker123`

## Deployment Notes

- Set a strong `SECRET_KEY`.
- Use a managed MongoDB connection string in `MONGO_URI`.
- Configure SMTP variables in `.env` for enquiry email notifications.
- Store uploaded worker photos on persistent storage in production.
- Run behind a production WSGI server such as Waitress or Gunicorn.

Example Waitress command:

```powershell
pip install waitress
waitress-serve --host 0.0.0.0 --port 8000 app:app
```
