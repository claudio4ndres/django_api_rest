# Django REST API

A simple REST API built with Django and Django REST Framework.

## Features

- RESTful API with Django REST Framework
- Task management with CRUD operations
- SQLite database for development

## Setup

1. Clone the repository
```
git clone https://github.com/claudio4ndres/django_api_rest.git
cd django_api_rest
```

2. Create and activate virtual environment
```
python3 -m venv venv
source venv/bin/activate
```

3. Install dependencies
```
pip install django djangorestframework
```

4. Run migrations
```
python manage.py migrate
```

5. Start the development server
```
python manage.py runserver
```

## API Endpoints

- `GET /api/tasks/` - List all tasks
- `POST /api/tasks/` - Create a new task
- `GET /api/tasks/{id}/` - Retrieve a specific task
- `PUT /api/tasks/{id}/` - Update a specific task
- `DELETE /api/tasks/{id}/` - Delete a specific task

## Technologies Used

- Django
- Django REST Framework
- SQLite