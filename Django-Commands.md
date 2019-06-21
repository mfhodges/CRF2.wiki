These are quick and dirty commands to recover from a wiped database


#### Add Users
##### Add Courseware Team
Usernames and Passwords are stored in the main config.ini file. If the user already exists then they are 
`$ python3 manage.py create_users 1 -c`


##### Add Cached Users
TBA

#### Add Schools/Sub Accounts
TBA
NOTE: Each Subject needs a School so Schools must be created before the Subjects are
  
#### Add Subjects
TBA


#### Pull Registrar Data from OpenData
TBA


<hr>
sources     
https://simpleisbetterthancomplex.com/tutorial/2018/08/27/how-to-create-custom-django-management-commands.html