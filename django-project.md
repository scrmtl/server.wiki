## Install Django Project (Windows)
```
1. create a project folder and install virtual environment
->python3 -m venv env

2. install django project and app
->pip install django
->django-admin startproject <NAME>
->python manage.py startapp <NAME>

```

## Start django app
```
move to folder via console 
->python3 manage.py runserver

```

## DB migration (default sqlite3)
```
1. create objects in models.py
->python3 manage.py migrate
->python3 manage.py makemigration

```

## initialize admin console
```
python manage.py createsuperuser
>enter unsername
>enter password
http://127.0.0.1:8000/admin/

```

