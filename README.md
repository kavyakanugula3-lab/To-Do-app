# To-Do List Web Application
## Project Overview
This is a To-Do List Web application that allows users to manage their daily tasks efficiently.
The application includes user authentication,so each user can register ,log in and manage their own tasks securely.
# Features
* User Registration
* User Login & Logout
* Add new tasks
* Mark tasks as Completed ot In progress
* Delete tasks
* User-specific task management
# Tchnologies Used
* Frontend: HTML,CSS,,Bootstrap
* Backend:Python(Django)
* Databases:SQLite
* Authentication:Django build-in authentication system
# Project Structure
```C:.
│   db.sqlite3
│   manage.py
│
├───todolistapp
│   │   admin.py
│   │   apps.py
│   │   models.py
│   │   tests.py
│   │   views.py
│   │   __init__.py
│   │
│   ├───migrations
│   │   │   0001_initial.py
│   │   │   __init__.py
│   │   │
│   │   └───__pycache__
│   │           0001_initial.cpython-313.pyc
│   │           __init__.cpython-313.pyc
│   │
│   ├───static
│   │   └───css
│   │           login.css
│   │           register.css
│   │
│   ├───templates
│   │   └───todolistapp
│   │           login.html
│   │           register.html
│   │           todo.html
│   │
│   └───__pycache__
│           admin.cpython-313.pyc
│           apps.cpython-313.pyc
│           models.cpython-313.pyc
│           views.cpython-313.pyc
│           __init__.cpython-313.pyc
│
└───todolistproject
    │   asgi.py
    │   settings.py
    │   urls.py
    │   wsgi.py
    │   __init__.py
```
   
# How to Run the project
1.clone the repository
```
git clone http://github.com/kavyakanugula3-lab/To-Do-app.git
```
2.Navigate to the Project folder
```
cd todolistproject
```
3. Install dependencies
```
pip install django
```
4.Run migratiions
```
py manage.py migrate
```
5.Start server
```
py manage.py runserver
```
6.Open browser and visit
```
http://127.0.0.1:8000/
```
# Learning Otcomes
* Understanding Django Authentication system
* CRUD operations in Django
* template rendering
* Form handling
* User session management
  


