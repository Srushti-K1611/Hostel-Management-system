# Hostel Management System

A web application built with Django and MySQL to manage hostel operations for admins, wardens, and students. It covers room allocation, student records, fee tracking, complaints, and notices across six Django apps.

## Features

**Admin**
- Login/logout and dashboard
- Add, view, and delete wardens (with photo upload)
- Add, view, and delete students (with photo and ID proof uploads)
- Add, view, and delete rooms (floor, type, total/available beds, rent, room photo)
- Assign students to rooms, view room members, check unassigned students, and vacate rooms
- Add fee records, view all fees, and mark payments as paid
- View and resolve student complaints
- Post, view, and delete hostel notices

**Warden**
- Login/logout and dedicated dashboard
- Access hostel management views for students, rooms, fees, complaints, and notices

**Student**
- Self-registration and login/logout
- Student dashboard
- View assigned room details
- View and pay monthly fees
- Submit complaints
- Read hostel notices

## Tech Stack

- **Backend:** Python, Django 5.2
- **Database:** MySQL (`hostel_db`)
- **Frontend:** Django HTML templates
- **Media Handling:** Django `ImageField` / `FileField` (stores student photos, ID proofs, warden photos, and room images under `media/`)

## Project Structure

```
Hostel-Management-system/
├── manage.py
├── hostel_management/   # Project settings, root URLs, WSGI/ASGI
├── accounts/            # Home page, admin & warden login, warden CRUD
├── students/            # Student registration, login, dashboard, profiles
├── rooms/               # Room CRUD, assignment, room members, vacate room
├── fees/                # Fee records, payment status, student fee view
├── complaints/          # Submit, view, and resolve complaints
├── notice/              # Add, view, and delete notices
├── templates/           # HTML templates for all dashboards and forms
└── media/               # Uploaded images and ID proofs
```

## Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Srushti-K1611/Hostel-Management-system.git
   cd Hostel-Management-system
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   venv\Scripts\activate      # Windows
   # source venv/bin/activate  # macOS/Linux
   ```

3. **Install dependencies**
   ```bash
   pip install django mysqlclient pillow
   ```

4. **Configure MySQL**
   - Create a MySQL database named `hostel_db`:
     ```sql
     CREATE DATABASE hostel_db;
     ```
   - Update the `DATABASES` credentials in `hostel_management/settings.py` to match your local MySQL username and password.

5. **Run migrations**
   ```bash
   python manage.py migrate
   ```

6. **Create a Django admin superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Start the development server**
   ```bash
   python manage.py runserver
   ```
   Open `http://127.0.0.1:8000` in your browser.

## Main Routes

- `/` - Home page
- `/admin-login/`, `/dashboard/` - Admin login and dashboard
- `/warden-login/`, `/warden-dashboard/` - Warden login and dashboard
- `/students/register/`, `/students/login/`, `/students/dashboard/` - Student portal
- `/rooms/view-rooms/`, `/rooms/assign-room/` - Room management
- `/fees/view-fees/`, `/fees/student-fees/` - Fee management
- `/complaints/add/`, `/complaints/view/` - Complaints
- `/notice/add-notice/`, `/notice/view-notices/` - Notices
- `/admin/` - Django admin panel

## Notes

- Before deploying anywhere public, move `SECRET_KEY` and MySQL credentials out of `hostel_management/settings.py` into environment variables, set `DEBUG = False`, and configure `ALLOWED_HOSTS`.
- Consider using Django's built-in password hashing (`make_password` / `check_password`) for student and warden passwords instead of plain `CharField` values.
