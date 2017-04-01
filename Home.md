# Welcome to the PSU-431-DB-Proj wiki!

Currently, the core content of the app can be found under the 'root' app directory. The code for the [django introductory tutorial](https://docs.djangoproject.com/en/1.10/intro/tutorial01/) can be found under the 'polls' app directory. 

---

## Runing the app 
- Ensure Django is properly [installed](https://www.djangoproject.com/download/). 
   - If you are unsure of your installation, open shell of choice and type the following lines:
      - `python `
      - `import django`
      - `django.VERSION`
- Navigate to the "mysite" directory of the project (the folder containing 'manage.py') in your shell of choice. 
- Execute `python manage.py runserver`
- Open your browser and navigate to "localhost:8000"

---

## Interacting with the database 

Take a look at [sqllitebrowser](http://sqlitebrowser.org/) to view the contents of the database. For adding tables and fields, or making changes of any way to the structure of the database, perform a [django migration](https://docs.djangoproject.com/en/1.10/intro/tutorial02/). 

--- 

## Developing on the project. 

So far, I (Rodney Wells) have been using PyCharm IDE to develop, but any IDE will do. 

Be sure to update your .gitignore file it ignore all files in the __pycache__ directories, as Python will create compiled python files (.pyc) that clutter the github. 