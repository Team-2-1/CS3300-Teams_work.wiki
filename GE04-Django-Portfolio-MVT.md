### GE04 Django Portfolio MVT 

**Contributors**

(Scrum Lead)

* Damon Domke  (Scrum Coach)  - 
* Camilla Lucero              - Sections 1,2,3
* David Klunk (Tech Lead)     -
* Andrew Stokey               -

# Table of Contents

1. Setup Bootstrap

2. Style

3. Home Page

4. Portfolio Details

5. Create/Update Project Form

6. Delete Form

7. Student List

8. Student Detail Page

9. Portfolio Form Update

# 1. Setup Bootstrap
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
# 2. Style

# 3. Home Page

# 4. Portfolio Details

# 5. Create/Update Project Form

# 6. Delete Form

# 7. Student List

# 8. Student Detail Page

# 9. Portfolio Form Update

# Merge Reminder
Once all the steps above have been verified for accuracy, ensure to merge your sprint branch into the main branch

When in the main branch run:
merge your_sprint_branch_here

# Resources
1. Setting Up Bootstrap 
    * https://ngangasn.com/how-to-use-bootstrap-5-with-django-the-right-way/?expand_article=1#google_vignette 