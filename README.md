# SOME INFORMATION ON THE DJANGO PROJECTS
## DJANGO PROJECT
1.  **Framework**: Framework provides blues print
2.  **It Creates Folder STRUCTURE**: all necessary files and folder structure
3.  **Django Framework**: Its a framework for python applications

## DJANGO APP FOLDER STRUCTURE
Root Directory & Core File:
ROot Folder is created using 
```bash
django-admin-startproject <django-todo-cicd>
```
Then our app(todos) folde is created using:
```bash
django-admin-startapp <todos>
```
These commands will create all hierarchy

1. **manage.py:** A command-line utility that lets you interact with your project. You will use it constantly to run the development server (python manage.py runserver), make database migrations, and create superusers.
2.  **db.sqlite3:** The default lightweight file-based database configured right out of the box
		
3. **Project Configuration Package (todos/)**:This inner folder contains the control center for your overall project:

4.  **settings.py:** 
Contains all vital configurations for your project, including registered apps, middleware definitions, database connections, and static file paths.

5.  **urls.py:**
The "table of contents" of your website. It maps URL patterns to the correct views.

6.  **asgi.py & wsgi.py:**
Deployment targets used by web servers to run your application in production. wsgi is standard for synchronous setups, while asgi handles asynchronous features. [1]

7.  **Django App Directory (todos/)**:

Django projects are modular and split into multiple "apps"—each handling a isolated piece of functionality (like a user authentication system or a blog). 

8.  **models.py:**
Where you define your database tables as Python classes.

9.  **views.py:**
Contains the logic that handles incoming web requests, talks to the database via models, and hands over data to templates or returns JSON.

10.  **migrations/:**
Automatically tracks adjustments made to models.py so Django can safely sync your actual datab

Basically All folders and files will be created by django
We will have to create below files only to make our  app
1.  **urls.py**: (Inside the todos folder):
Django does not create a urls.py inside your app folder by default. You must create this file manually to route specific URL web addresses to your app's views.py.
2.  **templates/ folder:**
You create a folder named templates inside your app directory to hold your raw HTML files (e.g., todo_list.html).
3.  **static/ folder:**
You create a folder named static to store frontend assets like your CSS stylesheets, JavaScript files, and images.
Also define the view in view.py file


# INITIAL SETUP   (BUILD THE READY PROJECT FROM GITHUB)

1. **CODE CHECKOUT**:To get this repository, run the following command inside your git enabled terminal
```bash
git clone https://github.com/Jack-shah/django-todo-cicd.git
```
2. **go to project directory**:
```bash
cd django-todo-cicd.git
```
3.  **Create virtual environment(venv)**:
```bash
python -m venv venv
```
3.  **Activate venv**:
```bash
source venv/bin/activate
```

# START LOCAL BUILD
From root  of project folder
1. **Install Dependencies**:
```bash
pip install requirements.txt # this file contains the depndencies similar to pom.xml
```
2  **MakeMigrations**: This creates database blueprint
```bash
python manage.py makemigrations
```
3. **CREATE PHYSICAL DATABASE**: Physically build the database structure (db.sqlite3)
```bash
python manage.py migrate
```
4. **MAKE SERVER LIVE**:  this will give us a url to access the app on browser
```bash
$ python manage.py runserver
```
5. **Access the app**: Access it on http://127.0.0.1:8000/todos
