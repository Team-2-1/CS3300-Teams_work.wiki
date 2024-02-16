### Welcome to the CS3300-Teams_work wiki!

**Team -**

* David Klunk (Scrum Lead)
* Andrew Stokey (Tech Lead)
* Damon Domke
* Camilla Lucero

# Table of Contents

1. Django Environment Setup

2. Create Local Git and Github Repository

3. Create Portfolio Application

4. Define URI path and view

5. Create HTML Template

6. Add Static Files

7. Works Cited/References













# Django Environment Setup (Andrew)
**1. Application Setup:**

_* For windows:_

Begin by opening up Command Prompt/Bash/Powershell (Whichever you prefer and know best)

Navigate to your C-drive and make a directory called CS3300 (Or whatever directory you plan on hosting your project)

Navigate into this directory and create a new directory called portfolio

(Damon) Tip: To navigate directly to a location use the Set-location command with your pathway as the argument

**2. Create and activate virtual environment:**

Run the following command(s): 
python3 -m venv [name of virtual environment]
source [name of virtual environment]/bin/active (bin is often Scripts)

(Damon) Ensure executables permitted by the "admin" of the computer, otherwise errors will occur. On windows this can be done by running in administrator mode and using the command Get-ExecutionPolicy to check. and Set-ExecutionPolicy to change.

**Note: (Camilla)** If these commands give any error pertaining to py or python3 not being a valid command,
check your system environment variables! 
1. Find and copy the path to your python executable (The thing you downloaded to allow python to run on your machine)
2. Go into your window search bar and search for "Edit the system environment variables".
3. Click 'Environment Variables' in the bottom right
4. Navigate to the tab called 'Path'
5. Click 'New' and paste your python exe path, and save. 

**(Damon) You can find this path by certifying the correct python command (i.e. py, python or python3) and using the command where with your python version as the argument (ex: where py)** 

6. Restart your system and attempt the above command again. 

(Damon) **The above fix will not work until the powershell is rebooted**

**3. Install Django(v4.2) in the virtual environment:**

Run the command:
pip install Django==4.2

**4. Ensure pip is upgraded:**

Run the command:
python3 -m pip install --upgrade pip

(Damon) If pip comes up as invalid, follow steps 2.1-2.6 above for an identical solution.

**5. Create Django project:**

Run the command:
django-admin startproject [project name]

** NOTE: ** (You can reorder directories)

* From terminal:
* mv [project_name]/manage.py ./ (./ moves the manage.py up one directory)
* mv [project_name]/[project_name]/* [project_name] (Moves all files within [project_name] to newly created [project_name] directory)
* rm -r [project_name]/[project_name] (removes extra excess directory once all files are relocated)

(Damon) Note: Failure to follow these directions precisely could result in Django project corruption and lead to repeating the process from step 2.  

**6. Run server (ignore migration warnings for now)**

Run command:
python manage.py runserver

(Damon) Note: If you receive an error that python cannot be found (on windows), search app execution aliases and turn app installer off for python.exe and python3.exe

**7. Open browser of choice and navigate to: http://localhost:8000/**

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/729a4f74-0784-4b0e-91a0-0eb976b6cb16)

(The following image should show when your run your Django server. Will need updated information/troubleshooting steps if this doesn't come up)

**8. Open another Bash/Command Prompt/Powershell window:** 

(Leave terminal open after running command in Line 6 or server will crash)
From new terminal window create a requirements.txt file

** Note ** 
Depending on terminal of choice, you may have to make the .txt file before the following command. 

Run the command:
pip freeze > requirements.txt

** Note **
The requirements.txt file is where we store the current software and package versions to maintain reproducibility and portability.

# Create Local Git and Github Repository (Camilla):

1. Create a folder where you plan to store your Django project file

2. Enter git bash/ terminal/ command prompt (whatever you wish to use for git and github commits) and navigate to the file in step 1

3. Initialize your github repository using the following command: 'git init'

4. Before you do your initial commit, you MUST create a '.gitignore' file in order to prevent github from committing files that are not
   inherently relevant to to your project, such as django framework changes, pycache changes, pip logs, etc.
      - This file is the one I used [Git Ignore File](https://github.com/github/gitignore/blob/main/Python.gitignore)
      - I added '/djvenv' and 'djvenv/' under the 'Django Stuff' header.
    
   Within gitbash, navigate to your github repository, and do the follow command: 'touch .gitignore'.
   Use a file editor, I used VIM via 'vim .gitignore', to enter the file. Copy your .gitignore information and press 'P' within vim to paste
   it. Type ':wq' to save.

5. Do your initial commit via the following command sequence: 'git add .', 'git commit -m [description]', 'git push'

# Create Portfolio Application: (David)

1. Activate your python virtual environment.

      - djvenv\Scripts\activate.bat (Windows)
      - source djvenv/bin/activate (Mac/Linux)

2. From the portfolio folder 

      - django-admin startapp portfolio_app

3. Open your settings.py file, portfolio/django_project/settings.py, and add your app to the INSTALLED_APPS list

      - Include single quotes around the app name and a comma after the closing quote: 'portfolio_app',

4. Add support for authentication

      - AUTHENTICATION_BACKENDS = [ 'django.contrib.auth.backends.ModelBackend', ]


 
# Define URI path and view: (David)

1. Open portfolio/django_project/urls.py

2. add include to the import from django.urls

      - from django.urls import path, include

3. Connect the django_project/urls to the portfolio_app/urls

      - path('', include('portfolio_app.urls')),

4. Open portfolio/portfolio_app/views.py

5. Update the views.py with the following

      - from django.shortcuts import render
      - from django.http import HttpResponse

6. Define the path to the index page for portfolio_app

      - in views.py add `def index(request):` with the following definition
      - return HttpResponse('home page')
      - This defines that when the index path is called, an http response is generated indicating that you are on the home page

7. Create a new file within portfolio_app titled urls.py

8. Create the imports that connect this to the views.py we just edited

      - from django.urls import path
      - from . import views

9. Create an array that will contain all of the url patterns the app will eventually include

      - urlpatterns = []

10. Within the array add a path for the index

      - path('', views.index, name='index'),

11. Use python.exe manage.py runserver to run the server and navigate to http://127.0.0.1:8000 should result in a message reading "home page" to display

      - python.exe manage.py runserver works on windows machines, may require slight modification for Mac/Linux

12. In portfolio_app/views.py modify the defined index(request) to the following: 

      - return render( request, 'portfolio_app/index.html')

13. If you navigate to http://127.0.0.1:8000 at this point you will receive an error

      - This is because index.html has not been created yet, generating an error for an unmatched resource
      - This will be resolved in the next step.


# Create HTML Template: (Damon)

1. Create folder called templates in portfolio_app

2. Create folder called portfolio_app in templates

3. Create a base_template.html file in the templates/portfolio_app folder that will contain the html for every page. 
Note: The blocktags {$ block content %} and {% endblock %} allow for inheritance

Tip: HTML files can be made directly by right clicking in the needed folder and typing the name of the fimle with the .html extension. VS code will automatically convert this

4. Add the following code to base_template.html

![Picture1](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/7705dbe0-2aad-440a-97f7-f467bc0022a8)

![Picture2](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/08782284-4ac5-416f-ab69-ee1884a8e383)

![Picture3](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/5043bb48-462a-4a2e-a67e-1a031c5f44ac)

Tip: Download the Django Template extension for easier formatting of code

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/f6356ad5-62bb-45f2-a4e8-ac8d091619b7)

5.Create an index.html file in the templates/portfolio_app folder to be the home page of the app

6. Add the following code

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/2e761bc5-d7e9-4049-9a14-3fbde11bf7b6)

7. Restart our server and open http://127.0.0.1:8000 and you should see your index.html using the base_template.html. For example:

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/49739b49-0e15-4241-b620-b309acb1bd2b)

6. Version on your sprint01 branch and update your remote repository



# Add Static Files: (David)

1. In the base portfolio folder create a new folder titled static

2. In the newly created static folder create a new folder titled images

      - The path to the images folder should be portfolio/static/images

3. Add a logo this folder

      - Previous steps in HTML referenced this file as uccs_logo.gif
      - If you choose a different name for the image, ensure HTML is updated with modification

4. In portfolio/django_project/settings.py add `import os` to the top of the file

5. Add variable for including the path to the static images to bottom of settings.py

      - STATIC_URL = 'static/'

6. Create an array that will build this path 

      - STATICFILES_DIRS = [ os.path.join(BASE_DIR, 'static') ]

7. Add variable for location of images

      - MEDIA_URL = '/images/'

8. In portfolio_app/templates/portfolio_app/base_template.html add access to static images at the top

      - {% load static %}

9. Replace navbar brand with uploaded static image

      - <a class="navbar-brand" href="#">Navbar</a>
      - replace with
      - <img src="{% static 'images/uccs_logo.gif' %}">

10. Save and reopen http://127.0.0.1:8000

11. You should now see the image you selected above the navigation links








# Resources/Works Cited

**Django Environment Setup Resources:**

* [Django Development Setup](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/development_environment)

* [Python Virtual Environment](https://python.land/virtual-environments/virtualenv)

* [Virtual Environment Wrapper](https://virtualenvwrapper.readthedocs.io/en/latest/index.html)

* [Pip Freeze (Requirements.txt generation)](https://note.nkmk.me/en/python-pip-list-freeze/)

**GitHub Local and Remote Repository Setup Resources:**

* [.gitignore File Format](https://github.com/github/gitignore/blob/main/Python.gitignore)

**URI path and view:**

* [Crash Course Tutorials - Video](https://www.youtube.com/watch?v=QvTyqta3OJo&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=3&t=1s)

* [Mozilla - Creating our Homepage](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Home_page)

**Create HRML Template:**

* [Navbar Bookstrat v5.3 (https://getbootstrap.com/docs/5.3/components/navbar/)

* {Stackoverflow help for Django Templates] (https://stackoverflow.com/questions/42170561/vscode-html-autoformat-on-django-template)

**Add Static Files:**

* [Static Files and Images - Video]

( https://www.youtube.com/watch?v=kqyfEz7TNI0&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=4 )

* [Common pathname manipulations]

( https://docs.python.org/3/library/os.path.html )



# Footnotes