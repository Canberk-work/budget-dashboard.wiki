# Welcome to the budget-dashboard wiki!

## Overview


## Setup & Learning
This is my first Django project, so I've used here to record my steps. I wanted to teach to myself by repetition and also for others to use this as guide to set-up their own Django project. It will include steps unrelated to the project itself, so skip it if you don't need to learn this bit. <br>

For customized names, I use ALLCAPS, which you should replace for your own project names. For learning, I followed [this course](https://www.udemy.com/python-and-django-full-stack-web-developer-bootcamp/). <br>


### Step 1 - Environments
I've used anaconda and conda environments to create and manage environments. If you do not have anaconda installed, you can get it from [here](https://www.anaconda.com/distribution/).

Navigate to the folder you would like to create your project in and type <br>
`conda create --name NAME django` 

Then you can activate the environment with `activate NAME`. When you want to work on another project, you can deactivate by typing `deactivate NAME`. Click for more information on [conda environments](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).

When you are in your environment, to install django, type <br>
`conda install django`

If you would like to install packages from a requirements.txt file: <br>
`conda install --file requirements.txt`

### Step 2 - Creating a django project
After activating your environment, type <br>
`django-admin startproject YOURPROJECTNAME` <br>

This will create a folder structure like this: <br>
<img src="https://github.com/Canberk-work/budget-app/blob/set-up/documentation/images/create_project_output.PNG" width=220px height=220px align=left>


When I first attempted to start the project, I ran into the following error: <br>
`ModuleNotFoundError: No module named 'sqlparse'` <br>

The solution to the error is kinda self-explanatory in the name, and a Google search yielded a solution fast. I solved it by typing: <br>
`conda install -c anaconda sqlparse`

And then you type again: <br>
`django-admin startproject YOURPROJECTNAME` <br>
<br>
#### Explanation of the files
* **__init__.py:** blank Python script that due to its special name lets Python know that this directory can be treated as a package.
* **settings.py:** where you store all your project settings.
* **urls.py:** where you store all your URL patterns (pages of your web-app) - includes RegEx, so learn about them
* **wsgi.py:** acts as the webserver gateway interface. Helps to deploy the web-app to production.
* **manage.py:** what you'll use a lot. Associates with many commands as you build the app. 

#### Run your first app!
Simply type: <br>
`python manage.py runserver` <br> <br>
When successful, you'll see the following: `Starting development server at http://127.0.0.1:8000/`. Go to that link and you should see something like this: <br>
<img src="https://github.com/Canberk-work/budget-app/blob/set-up/documentation/images/successful_start_first_project.PNG" align=left>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


### Interlude - Django Project vs Django App
* **Project:** a collection of applications and configurations that when combined together will make up the full web application.
* **App:** created to perform a particular functionality for your entire web application, e.g. registration app, polling app, comments app, etc. You can then re-use them, or more importantly use the apps of other people.

To create a simple application, type: <br>
`python manage.py startapp YOURAPPNAME` <br>

This will create the following default folder and files: <br>

<img src="https://github.com/Canberk-work/budget-app/blob/set-up/documentation/images/new_app_default_creation.PNG" align=left>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

#### Explanation of the files
* **__init__.py:** blank Python script that due to its special name lets Python know that this directory can be treated as a package.
* **admin.py:** you can register your models here which Django will then use them with Django's admin interface.
* **apps.py:** you can place application specific configurations here.
* **models.py:** where you will store the application's data models.
* **tests.py:** where you can store test functions to test your code.
* **views.py** where you have functions that handle requests and return responses.
* **migrations:** this directory stores database specific information as it relates to the models





