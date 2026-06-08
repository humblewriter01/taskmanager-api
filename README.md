# TaskManager API - Django + DRF Project

A professional **Task Management REST API** built with **Django 6.0** and **Django REST Framework**.

## Features Demonstrated
- Custom User Model
- JWT Authentication (SimpleJWT)
- Full CRUD for Tasks with ownership enforcement
- Task Comments system
- Filtering & Search
- CORS support
- REST best practices (ViewSets, Serializers, Routers)
- Admin panel ready

## Tech Stack
- Django 6.0
- Django REST Framework
- Django REST Framework SimpleJWT
- SQLite (easy to switch to PostgreSQL)

## Setup Instructions

1. **Clone the repo**
   ```bash
git clone https://github.com/humblewriter01/taskmanager-api.git
   cd taskmanager-api
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

4. **Create superuser**
   ```bash
   python manage.py createsuperuser
   ```

5. **Run the server**
   ```bash
   python manage.py runserver
   ```

## API Endpoints

- `POST /api/auth/token/` - Login (get JWT)
- `POST /api/tasks/` - Create task
- `GET /api/tasks/` - List user's tasks
- etc.

Perfect for showcasing modern Django backend skills!