 :wrench: ***DRAFT*** :pencil:

basic rundown of how it works: https://medium.com/@yehandjoe/celery-4-periodic-task-in-django-9f6b5a8c21c7


## Periodic Tasks
1. Ingesting Courses from the registrar ( is this really what is happening? bc it uses the api...
2. Processing requests
3. Creating Course sites 


## Tasks that are NOT handled with Celery
- Emailing 
- Creating Request instances in the CRF
- Creating anything in the admin portal
- Creating Autoadd contacts
- Changing the visibility of School/Courses



#### Fun things 
##### Progress Bar
https://medium.freecodecamp.org/how-to-build-a-progress-bar-for-the-web-with-django-and-celery-12a405637440
https://github.com/czue/celery-progress