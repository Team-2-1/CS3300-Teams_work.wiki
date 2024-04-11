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


# 2. Object Based - Damon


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

# 4. Integration Testing - Andrew


# 5. Sources
1. Role-Based - David


2. Object-Based - Damon


3. Unit Testing - Camilla
* https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Testing
* https://docs.djangoproject.com/en/5.0/topics/testing/overview/
* https://canvas.uccs.edu/courses/152505/pages/l19-system-under-test?module_item_id=2446094




4. Integration Testing - Andrew

