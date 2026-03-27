# Student Course Registration Portal

A Django-based web application to manage student course registrations.

## Features
- View list of students
- View list of courses
- Register a student to a course
- View enrolled students list

## Tech Stack
- Backend: Python, Django
- Database: SQLite
- Frontend: HTML, CSS (Django Templates)

## Setup Instructions

1. Clone the repository
   git clone https://github.com/JnanavRAJCP/student-course-registration-portfolio.git
   cd reg_project

2. Create a virtual environment
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # Mac/Linux

3. Install dependencies
   pip install -r requirements.txt

4. Run migrations
   python manage.py migrate

5. Start the server
   python manage.py runserver

6. Open in browser
   http://127.0.0.1:8000

## Developed by
Jnanav Raj C P