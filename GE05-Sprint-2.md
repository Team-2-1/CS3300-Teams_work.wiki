# GE05 User Auth. & Testing

**Contributors**

* Damon Domke  
* Camilla Lucero (Tech Lead)         
* David Klunk     
* Andrew Stokey (Scrum Coach)              

# Table of Contents

1. Role-Based - David
2. Object-Based - Damon
3. Unit Testing - Camilla
4. Integration Testing - Andrew
5. Sources

# 1. Role-Based - David
## Why use role-based permissions?
Role-based permissions offer a simple implementation of access management that is less error prone than assigning permissions on a user-by-user basis

## Steps
1. File Setup
2. Create roles
3. Associate models with roles
4. Registration
5. Restrict Access

## File Setup
1. In settings.py: Add 'import os' to your imports
2. In settings.py: Within the brackets of TEMPLATES.DIRS add 'os.path.join(BASE_DIR, 'templates')
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/74f9293e-9562-493d-a47f-0b710d92bd8f)

3. In urls.py: Add include to the import from django.urls
4. In urls.py: Add 'path('accounts/', include('django.contrib.auth.urls'))'
### This creates the following URLS
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/4de94c74-b2cc-4741-beb9-f93720c8600c)

5. Unzip registration templates into your template folder - Zip provided in sharedrive
6. Within the registration templates, modify the extends statement to reference your base_template from portfolio_app
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/e354f728-a2ac-45c0-8232-e1581a2d8b2b)

## Create Roles
1. Launch your server and access the admin panel: Default 127.0.0.1:8000/admin
2. Select 'Add' on the Groups panel
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/c7ca9961-b054-4518-bed8-2a16d5e9221d)

3. Name your group and Save
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/85b79857-01ad-48e2-ac17-86db8c696dda)

## Associate Models with Roles
1. Within models.py: Add 'from django.contrib.auth.models import User'
2. Within models.py: Add a OneToOneField to the models that will carry roles
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/9fd1d573-6146-4b5d-9421-da5b898cb4af)

# Registration
1. In forms.py: Add 'from django.contrib.auth.forms import UserCreationForm' and 'from django.contrib.auth.models import User'
2. In forms.py: Create a new class, CreateUserForm
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/70072d63-6bcf-4de9-99bc-cb62ee3e9429)

3. In urls.py: Add a new path for registration, "path('accounts/register/', views.registerPage, name = 'register_page')"
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/005b9f35-02f0-4349-8ce1-36a07e9be610)


4. In views.py: Add UserCreationForm to your import from .forms, or use 'from .forms import *'
5. In views.py: define a new function, registerPage(request)
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/5b269d5e-84a1-48f7-8c98-54840b0d111d)

###
The lines of this function return a blank form on first load by skipping the if statement for a POST request
Once the check of form validity succeeds: variables are initiated with data from the form, the created users user-group is populated along with required fields for the model and then saved into a new model. 

## Restrict Access
1. Within views.py: Add the following imports 'from django.contrib.auth.decorators import login_required' AND 'from .decorators import *'
2. Create a new file: decorators.py
3. Within decorators.py we can define custom decorators
4. The following custom decorator checks the users assigned roles and compares them against the required roles of a function
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/4b8ba64b-abf8-4183-acee-3f0c51c647e9)

5. Within views.py: Identify functionality that you want to restrict to specific roles
6. Adding the decorator "@login_required(login_url='login')" restricts access to a view to only those who are logged in. The optional argument, login_url, redirects the user automatically to your login page
7. Adding the decorator "@allowed_users(allowed_roles=[a,b])" restricts the function to those who have the roles specified in the passed array argument. 
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/77777373-f497-4b5b-a8c1-e4fb3ce746ba)

### When a user attempts to access the createStrat function, via button press, django checks if the user is logged-in redirecting to login if not. Then checks if the logged in user has access to the raid_leader role. If they do they are directed to the relevant page, otherwise they are directed to an error message. 



# 2. Object Based - Damon
## What is Object Oriented Testing?

This testing is configured with the user in mind. Therefore, imagine you are going through the user story and testing every combination of actions a user may take. The importance of creating all instances of testing helps insure the user won’t end up someplace they shouldn’t or corrupt the database by entering unusual information/pathways

## How?
To do this we will create methods within a test class that enact attempts of creating, editing or deleting information within an object. 

The below process will teach you how to write these tests. Other than class encasing all the tests, repeat as many times as needed for all possible instances your user will interact with the database and application:

## Setup:

Create a new file named test_models.py

## Steps:

1. Put the following code for in your test_models.py for the encasing test class and the first methods for testing a that objects can be created with a relationship correctly. Remember to change the variable and object names so that they fit your code.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/10d4cb47-7edd-4618-bc38-fd7c48da8e13)

2. Make sure you add this import to the top of your models.py

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/bd550cc0-0a71-4f57-b137-8919bf9c65f2)

3. Run manage.py test (model you want to test here) and you should receive a message that runs some tests for you.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/6b447163-3925-42e8-adb1-78913a753b57)

This form of testing will create a test database for you and then destroy it upon completion of the tests to ensure your database remains uncorrupted.

4. If you create a method for each one of your relationships within a model and then run the test. You'll be able to ensure creation of an object works correctly. This includes the relationships between 2 models.

## Model to Method

1. Decide a method you would like to test.

2. Create a method within your testing class of your test_models.py that looks similar to the one below. (Notes on how to modify after the picture)

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/0afd2e5f-c1b7-4ee0-909e-1ec9975cb1f5)

Each of the objects you see here are objects that interact due to your method. Therefore, in the case we have 3 but you could have as many as needed to interact for one method.

Note: This step needs to be taken after the initial creation of models testing to ensure higher level errors are not occurring

3. Place the test line at the end of the method for the intended result of the test.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/a2e4543f-6dd4-4403-86be-89e946c5b1dc)

4. Run your manage.py test (insert previous testline here) and the same test as before will run with the additional method being tested.

5. If you made it this far with no errors, you have ensured one method will work correctly given the arguments in your resulting test case.

6. Repeat the Model to Method testing for each Method in the model you are working on

7. Go back to the beginning and test a new class/model and then its methods.


# 3 Unit Testing - Camilla
## Why do we unit test?
Unit testing is used to make testing faster as manual testing of hundreds of different reactions and interactions is time consuming. Unit tests test specific chunks of a program or webapp in order to ensure general functionality. We will be testing our models, forms, and views. 

## Steps
1. Within your webapp, set up your file system like so. Create a folder within your project folder (calendar_app in my case) named tests and create the file `__init__.py` (Two underscores on either side) within it. This file ensure Django recognizes it as a python module. **DO NOT PUT ANYTHING IN THIS FILE OR CREATE A PYCACHE**, These will be created/edited as you code, but the initialization folder will not create itself. Do not forget to delete the pre-generated `tests.py` file within your project folder.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/7ea6debe-0588-4b38-ad65-b6d513edd376)

## Model Testing
2. Starting with models, we test models by checking if information is put in correctly compared to a pre-generated model. 
* Within your tests folder, create a new file that will run tests for your models. This file **MUST** begin with test and end with .py, otherwise any naming other schemes do not matter. 
* Import the following modules:

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/afafde50-6dc9-41b3-aaea-c5cb30786ba3)

* Create a class that will contain any needed setup and tests. Make sure it passes `TestCase` from Django. Create a `setUp(self)` method (Take care of capitalization) that will create a test model with your attributes. In the case you also need a user to access this model, You can implement that as well, like so. 

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/f632a6d2-b2fc-4f05-bd35-b862e8482ee1)

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/f611b1a4-7b4c-4c17-b50f-f13de7cbe1b5)

* Implement a test to test any needed models by comparing values with this new pre-generated models using `self.assertEqual()` or related methods for non-string fields

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/3c7a5e96-d1c1-497b-8535-192486716f31)

* To test an unsuccessful model, just change one of your required fields so that when you assert, the test fails, like so.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/cc8e47f6-e807-41c1-88b8-f48deb8ef2bf)

## Form Testing
3. Be aware that form testing does not test behavior, just that the form works. Unit testing should not be used for testing behavior for forms.
* Create another file within your test folder to test forms. Naming conventions still apply (Check Model Testing)
* Import the following modules:

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/bf2ac345-c98d-47ad-a787-e430522fce11)

* Create a class to handle form testing. Additionally, create two functions, one successful and one unsuccessful.
* Create a data variable to hold a fake form's attributes and format the rest of the function like so. Since the assert True is equal to True returned from `form.is_valid()`, the test succeeds. 

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/002d4d50-759b-4964-b25c-188ca24b9f81)

* For unsuccessful, implement a function similar to the successful test, just with a few alterations. By asserting True against a false statement, we are creating a failure within our form as that field is required. 

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/560773ce-6f92-423a-82be-90ab98633712)

## View Testing
4. View testing is very similar to model testing, however it uses the function `Client()` to generate a fake client that "passes" through your views. 

* Create a new file within your test folder to handle testing views and setup. Naming conventions still apply (see Model Testing).
* Import the following modules

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/d5f4cd7d-7eb0-4345-a475-90be5346025a)

* Create a class(es) to handle form testing. Like the Model Test, create a function `setUp(self)` to create a test model.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/f0ebd35f-beba-459c-8f68-f16c7c8b30e9)

* View testing can be carried out in many ways. I used 3 different tests. 
1. Index Test - test of my homepage

* I don't really know how to explain how to do this one other than a picture. This takes a fake user and tests if the user gets a response from the webapp, that response code being 200.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/9cf62a82-4308-4058-b409-1a166e14737a)

2. Create Event

* Like above, create a client, get a response from the server, and check the status code

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/b36d1629-0bf5-467f-88a4-12bfda9ba5d6)

* Create a data variable that contains inputs that the client will post to the server and check that status code once posted. If your object is an instance of another object and requires a pk, you can give the server one via kwargs, like so 

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/ecc569eb-33c0-4db9-8c4d-421f78ca59bf)

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/201a2de3-6d9f-4a95-aab3-74bfc7ec11e2)


* Do a check to see if the post was successful by checking if an event object was added to the test database

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/a1379de1-881e-45c5-aed1-d684e554fc1e)

* This works because if the count was increase by one, the database received a valid post. We check for 2 since our database already has our test event from `setUp(self)`

3. Failed Create Event

* Again, I don't know how to set this up without just giving a picture. This works by creating a client, posting an empty form, which is obviously invalid, and checking if it is true. 

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/3069bcaa-210a-4743-b294-38a9776a8957)

## How To Execute Tests
4. Within your Django environment, use the command `python manage.py test` and all tests will be executed. If you wish to change the amount of information you recieve, you can change the verbosity on a level from 0 to 3, like so: `python manage.py test --verbosity 2`. Additionally, you can test individual functions. See more [here](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Testing).

# 4. Integration Testing (Using Selenium) - Andrew

**Why do we use Integration Testing?**
Integration testing is essential for uncovering issues that may not be readily apparent through the examination of individual units or the entire application. By focusing on the interaction between various components of the application, it aids in the detection of defects that may arise from the interplay of these parts, which can be difficult to identify or replicate otherwise.

* Step 1: Selenium install

First step is to install Selenium on your local machine. You can either navigate to your working environment, or install it at a base level by running the command: (Note, you can run a -U command to update if already installed)

pip install Selenium

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/903ff84d-a14b-4556-9d11-8adc3cdb0b36)

* Step 2: Installing required modules

Install the webdriver you plan on using. (Note, you can run a -U command to update if already installed)

pip install webdriver 

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/16831566-4e4e-437f-a85b-535c92a960ae)

Also ensure you install GeckoDriver if using this manager specifically:

pip install geckodriver

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/f6d0a562-7287-4a67-aa2e-f2f04967189f)

Step 3: Creating Integration Suite

Next we want to create our integration_testing suite in our Django Environment. This will house all .py files being used to test varying things.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/0aae4c39-6669-4349-b6d2-a6af9ee320cc)


Step 4: Writing Integration Tests!

You will need to write some integration tests based upon your specific app. 

Examples: (Pulled from Lecture): (Showing Selenium opening a Firefox browser)

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/64e0888b-4449-4990-bd31-2808514873b3)


Step 5: Set up Testing Environment:

Add test DB to settings.py located in Django environment:

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/9c14f141-4bfb-4205-bdf0-265776d3d740)

This DB will be used for all Integration/Unit testing.

Step 6: Setup Test Runner:

Add a TEST_RUNNER constant to settings.py

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/478f24bf-c510-4dc3-bcda-53f88843fd94)

Step 7: Running Integration Testing

Execute your integration tests using Django's test runner. You can run all tests using the following command:

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/a466ad34-f478-4043-bb46-6eafe572529b)

Step 8: Analyze results



# 5. Sources
1. Role-Based - David


2. Object-Based - Damon

[Object Oriented Testing in Software Testing - GeeksforGeeks](https://www.geeksforgeeks.org/object-oriented-testing-in-software-testing/)
[Class10_OO_Testing.pdf (iit.edu)](http://www.cs.iit.edu/~oaldawud/Slides/Class10_OO_Testing.pdf)
[Difference between Object-Oriented Testing and Conventional Testing - javatpoint](https://www.javatpoint.com/difference-between-object-oriented-testing-and-conventional-testing)
https://www.youtube.com/watch?v=IKnp2ckuhzg

3. Unit Testing - Camilla
* https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Testing
* https://docs.djangoproject.com/en/5.0/topics/testing/overview/
* https://canvas.uccs.edu/courses/152505/pages/l19-system-under-test?module_item_id=2446094




4. Integration Testing - Andrew

* https://circleci.com/blog/unit-testing-vs-integration-testing/#:~:text=Integration%20testing%20helps%20find%20issues,challenging%20to%20track%20or%20reproduce. 

* https://atharvashah.netlify.app/posts/tech/django-testing-guide/#setting-up-selenium-webdriver-for-django-applications

* https://www.lambdatest.com/selenium

* ChatGPT
