### GE05 User Auth. & Testing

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

* Create a class to handle form testing. Additonally, create two functions, one successful and one unsuccessful.
* Create a data variable to hold a fake form's attributes and format the rest of the function like so.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/002d4d50-759b-4964-b25c-188ca24b9f81)




# 4. Integration Testing - Andrew


# 5. Sources
1. Role-Based - David


2. Object-Based - Damon


3. Unit Testing - Camilla
* https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Testing
* https://docs.djangoproject.com/en/5.0/topics/testing/overview/
* https://canvas.uccs.edu/courses/152505/pages/l19-system-under-test?module_item_id=2446094




4. Integration Testing - Andrew

