### GE04 Django Portfolio MVT 

**Contributors**

(Scrum Lead)

* Damon Domke  (Scrum Coach)  - Sections 6,9
* Camilla Lucero              - Sections 1,2,3
* David Klunk (Tech Lead)     - Section 7,8
* Andrew Stokey               - Section 4,5

# Table of Contents

1. Setup Bootstrap - Camilla

2. Style - Camilla

3. Home Page - Camilla

4. Portfolio Details - Andrew

5. Create/Update Project Form - Andrew

6. Delete Form - Damon

7. Student List - David

8. Student Detail Page - David

9. Portfolio Form Update - Damon

# 1. Setup Bootstrap - Camilla
1. Begin by activating your Django Environment using the following command: `djvenv\Scripts\activate.bat`
2. Now, enter the following command to start the download of Bootstrap5 (not v5, they are different and may not work): `pip install django-bootstrap5`
3. Once installed, now implement the following text into your settings.py file within your portfolio_app:
      * ‘django_bootstrap5’ - Into your installed_apps body.

         <img width="387" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/8065ae8e-1084-47d8-8611-81aed0caf7c9">
4. Now, implement the following text into your base_template.html file
     * `{% load django_bootstrap5 %}` - Into the top of this file.

        <img width="179" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/2cf006e6-5324-4f0b-a8a0-760897dffea0">
     * `{% bootstrap_css %} {% bootstrap_javascript %} {% bootstrap_messages %}` - Into the `<head>` html tags
        
       
        <img width="296" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/91ec697f-6d37-4fad-b8ac-59e1b1824f71">
5. You may want to go back into your djvenv terminal and do `pip freeze > 'requirements.txt'` In order to update your requirements. This is not necessary, but I did so since we downloaded a new tool. 

# 2. Style - Camilla

Style incorporates the following list of attributes. We can go through each one by one:
* Navigation menu for the home page and the students page
* Incorporate at least two colors other than black or white
* Buttons for creating, viewing, updating and deleting
* A way to layout projects in a portfolio such as Card & Containers
* Be responsive 
* Include 4 design practices in your user interface to be accessible for a wide range of abilities.

1. A Navigation bar is made within our base template, as it will be following us from page to page. By creating a base template with our nav bar inside, we can directly inherit that navbar within our separate HTML documents. A simple nave bar within our base template can look like the following. A navbar like this works by taking a static image from our static.py, implementing that into the top left, then creating a set of buttons within a container (we'll discuss later), then assigning links to those buttons. The links within this nav bar links to the homepage, called index, and the student list page, called student. An example of how a navigation bar can be inherited is also shown. 
<img width="647" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/4a206a81-848e-4ad3-a677-35f6fe351f16">

<img width="284" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/35f20bc6-cbd0-41d5-b5c4-997b79105004">

2. Colors can be incorporated anywhere within our base-template or html documents. We achieve use of color through hex color codes that can be found on a website like [HTML Color Codes](https://htmlcolorcodes.com/color-picker/). We implement these via bootstrap using the following type of commands. For example, within our navbar we could implement a `style=` within our container to change its color.
<img width="357" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/cb10fc34-12f9-4a1a-b4c9-5f727867a7af">

3. Buttons are used by bootstrap to accept input and handle redirects. A Button within code can look like the following. They were used in this GE04 to handle redirections to forms and to our various detail pages. They can be put virtually anywhere. You can also define classes for button groups and change the color of buttons. Learn more [here](https://www.w3schools.com/bootstrap5/bootstrap_buttons.php).
<img width="506" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/78a5c7c3-40fc-4605-8411-58843a86677d">

4. Containers and Cards work to keep like information together. A Container may look like the following as it works to bunch ideas together within a class. Cards also work to bunch like ideas together, but are more stylish in their implementation. They are slightly more complicated, but use the same ideas as containers. 
 
<img width="224" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/d11af2ff-76e2-431d-8a13-5332992ba24e">

<img width="533" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/04624da8-045b-4e6c-a2ed-404acb1f91a2">

 * When used, containers bundle information to prevent it from touching any additional information, like so:

   <img width="415" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/e9c50f76-bd7d-4134-bf35-976edb413f56">

 * Contrastingly, Cards appear like so:

   <img width="233" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/0ad73479-5db0-4f0b-aa48-cc6243756a43">

5. Responsiveness is utilized within containers and cards, as they allow data to move and still work across any aspect ratio. Another thing that helps responsiveness is grids. Grids allow for sections and pieces of an HTML document to be utilized for white space or data. 

<img width="526" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/6f8239bd-8fe8-4410-a02f-a59c3fda94f2">

6. Design practices that allow for accessible interactions for those with certain disabilities. These practices can be as simple as the use of certain colors or wording, to as difficult as audio subtitles. These posters from [Gov.UK](https://accessibility.blog.gov.uk/2016/09/02/dos-and-donts-on-designing-for-accessibility/) go through a list of practices that help or determent those with certain disabilities. 

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/a29015d6-ebc8-47b8-a41e-49d7533976d2)

# 3. Home Page - Camilla
1. For our homepage, we utilize the html file called index. First, we define our home page within `views.py` This utilizes a Function Based view unlike a Class Based View shown later. This view takes in a request. It grabs all active student portfolios from our database using the Django Framework and renders that request and all active portfolios to our index.html file. 
<img width="677" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/6678aa7c-3505-4c3d-b07b-6109f69e7784">

2. We also need a path. Since this is our home page, we won't need any indexes or id's from our database. A home page path can look like the following. We initialize index within views.py as our function we wish to utilize and then name it.
<img width="213" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/eff8df38-b73e-42d8-a0ad-98533a1154ed">

3. Moving to the HTML file itself,we define index.html and we inherit from our base template in order to get our navbar and header. Our index.html only replaces the content within our base_template.html, so we declare that block. 
  * We define a header, and a second header as titles.
  * Then, using our active student portfolios that were passed from our view, we iterate for some portfolio within our variable and display the student who owns it and its title using database queries.
  * We then end our for and block 
<img width="352" alt="image" src="https://github.com/Team-2-1/CS3300-Teams_work/assets/114192145/4b45de73-76e5-4474-a08d-39bbf091d0fc">

# 4. Portfolio Details - Andrew

**- Step 1:**

* Templates are HTML files with embedded Django template language.
* In your templates directory within your app, you'll create HTML templates for rendering portfolio information.
* You can use Django template tags and filters to dynamically display data passed from views.
* Example template for displaying portfolio details (portfolio/detail.html):

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/e88fc36b-9d53-4438-b0c5-36bad1cbcb42)

**- Step 2: **

* Views are Python functions or classes that handle HTTP requests and return HTTP responses.
* In your views.py file within your portfolio app directory, you'll define functions or classes to handle portfolio-related functionality.
***For example, you might have views for listing portfolio items, displaying details of a specific portfolio item, adding/editing portfolio items, etc.
* Views interact with models to fetch data from the database and render templates with that data.
* You will be creating a portfolio_detail(s).html template. This template will be how you design your HTML webpage using different styles (buttons) to
implement CRUD operations.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/e03f3be5-5610-4aec-a545-832defeb9f6a)

- Step 3: 

* URL patterns map URLs to views.
* In your urls.py file within your portfolio app directory, you'll define URL patterns for different portfolio-related views.
* You might also include URL patterns for listing portfolio items, adding/editing portfolio items, etc.
* Example URL pattern for displaying portfolio details:

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/ad7cef3a-1990-4db4-a3ab-10dae72b8ca4)

# 5. Create/Update Project Form - Andrew

**Step 1:**

* First, define a model in your Django app's models.py file to represent the project details. This will define the fields that your form will have.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/f360667d-6e89-47d6-9670-2df132e6d90d)

**Step 2:**

* Next, create a form class in a forms.py file within your app directory. This form class will be used to generate HTML forms based on your model.
* You can use Django's ModelForm to create a form automatically from a model.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/867f66bf-a994-493b-8540-c48613c76bc3)

**Step 3:**

* Create views to handle form rendering, form submission, and form updating.
* Use form_class attribute to specify the form class you created.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/7c765a42-63ca-4897-9931-b09dd5c333d6)

**Step 4:**

* Create HTML templates for your create and update views. These templates will render your form.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/cd1026be-93cf-433f-a5e1-7c3b65a56c2f)

**Step 5:**

* Finally, set up URL patterns in your urls.py file to map URLs to your views.

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/122561645/2e0db239-c11d-4c41-9863-bad844544a29)

# 6. Delete Form - Damon

Here a Popup Page with a confirmation on deleting an project will be made

Step 1: Add the following code to your urls.py under url_patterns

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/6af3b324-7c51-4877-8699-7cc1516b2ec6)

Step 2: Add a new HTML page for the delete Project Page with the following code

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/21caee09-6052-4d6a-9a69-b670e888f74c)

Step 3: Update your views.py with the following code to ensure the page has the correct resources to pull from for the project deletion page

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/4a2010c8-81fe-4d13-b38d-b79d001d7e52)

Step 4: After this refresh your page and go to your projects list page and select delete. It should bring you to this page

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/c8831dbe-a8c3-41c5-9fa7-7f9a6c591371)


# 7. Student List - David
## For this project I used Class Based Views
1. In views.py include the following files
   from django.views.generic import ListView
   from django.views.generic import DetailView(This is for the Detail Pages)
## This imports the generic class based views that Django has prepared for use.
2. In views.py define a new class
   class StudentListView(ListView):
      model = Student
## This creates a class that inherits from the Django ListView class
## We then inform the class that the model it is representing is the Student model defined in models.py
3. By default, Django is expecting an html document in the form of classname_list.html, in this case student_list.html
4. Create student_list.html 
5. Within student_list.html, within the block context headings, we need to create the form. 
6. There can be multiple students displayed here, so I start with a loop
   {% if student_list %}
7. Within this loop I populate an unordered list <ul> with
   {% for student in student_list %}
      <li>
           <a href="{{ student.get_absolute_url }}">{{ student.name }}</a>
      <li>
   {% endfor %}
## This creates a list of students and includes a link to that student's individual details page, calling the get_absolute_url method defined in the model. 
8. I set up a condition for if there are no students registerd 
   {% else %}
      <p>There are no students registered.</p>
   {% endif %}
9. And close the block content
   {% endblock %}
10. In urls.py, create a path for this html
   path("students/", StudentListView.as_view(), name='students'),
## This connects the link from index.html to the student detail page.


# 8. Student Detail Page - David
1. In views.py include the following files
   from django.views.generic import ListView
   from django.views.generic import DetailView(This is for the Detail Pages)
## This imports the generic class based views that Django has prepared for use.

2. Create a class for the DetailView using the generic classes provided by Django
   class StudentDetailView(DetailView):
      model = Student
## This creates a class that inherits from the Django DetailView class
## We then inform the class that the model it is representing is the Student model defined in models.py

3. By default, Django is expecting an html document in the form of classname_detail.html, in this case student_detail.html
4. Create student_detail.html 
5. Within student_detail.html, within the block context headings, we need to create the form. 
6. This view will only operate on a single student and display only a single portfolio
7. Within the block context we defined what we want to see in the details for the student
![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/98335929/8378c7d6-a3ab-4853-b725-d3d602bd14d4)
8. The paragraph, <p></p> fields display the text for the required attributes: Email, Major, Portfolio
9. In the Portfolio field we need to include a link to the students portfolio
   <a href="{{ student.portfolio.get_absolute_url }}/portfolio_form">
## This link creates the URL including the absolute url for the students portfolio, defined in the portfolio model, and appends /portfolio_form to this URL
10. In urls.py we create a path to this created url
   path("portfolio/<int:portfolio_id>/project_form", views.createProject, name='project_form),
## This links the button on the student details page to the form created in other steps to update the students portfolio

# 9. Portfolio Form Update

Step 1: Go to the model that represents the portfolio details. This will define the fields that your form will have.


Step 2: Next, use the form class in a forms.py file and edit the form to look similar to that of the update project form. 
]

Step 3: Add to your views to handle form simlilar to that of delteing or creating forms

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/6147113e-3260-48e4-9ddb-0ba63a4f46ec)

(Make sure you change these variables to support updating portfolio rather than deleting a project

Step 4: Create HTML templates update view. The template will bring your forum into visual for the user

Step 5: Update your urls.py to provide a path that will host your new updated forum

![image](https://github.com/Team-2-1/CS3300-Teams_work/assets/123004151/41b43f4b-1427-4a4f-a8d4-233ea26fcade)


# Merge Reminder
Once all the steps above have been verified for accuracy, ensure to merge your sprint branch into the main branch

When in the main branch run:
merge your_sprint_branch_here

# Resources
1. Setting Up Bootstrap 
    * https://ngangasn.com/how-to-use-bootstrap-5-with-django-the-right-way/?expand_article=1#google_vignette 
2. Style
    * https://www.w3schools.com/html/html_colors.asp
    * https://www.w3schools.com/bootstrap5/bootstrap_buttons.php
    * https://www.w3schools.com/bootstrap5/bootstrap_containers.php
    * https://getbootstrap.com/docs/4.0/layout/grid/
    * https://accessibility.blog.gov.uk/2016/09/02/dos-and-donts-on-designing-for-accessibility/
3. Student List and Student Detail Page
    * https://docs.djangoproject.com/en/5.0/ref/class-based-views/generic-display/
    * https://canvas.uccs.edu/courses/152505/pages/l13-django-model-view-template?module_item_id=2446089