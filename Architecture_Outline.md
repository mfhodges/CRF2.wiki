 :wrench: ***DRAFT*** :pencil:


# Data Flow 
![Data Flow and abstract processes](https://raw.githubusercontent.com/Mfhodges/CRF2/master/wiki/architecture.jpeg)

I am handling each "process" ( arrow with ⚙️ ) except for the process from Batch Enrollment to Canvas - though if I do not create the course site properly the enrollment will fail. 

The arrows between the resources ( Opendata → CRF and CRF → Canvas ) are both handled with scheduled scripts which many API calls on both resources. More info on this is in the API doc page

# Django Models

@Maddy :raising_hand: - please add the diagram here when its finished

This will have a summary of all of the Models...

One-to-One Relationships   
One-to-one relationships exist when elements in two tables are related, but the relationship is exclusive between one element in the first table and one element in the second table.


# Logging in 
please see: https://github.com/Mfhodges/CRF2/wiki/Shibboleth

# Request Objects
Requests objects have a one to one relationship with course objects. That means for every course there can only be one request.

## Status
There can be 6 statuses for a Request object
1. `Submitted` - Form has been submitted. Can still be edited by User
2. `Approved` - No Canvas Site has already been created (batch update from Submitted ). Request object can no longer be updated by User.
3. `In Process` - Canvas Site is being created ( batch update from Approved )
4. `Completed` - Canvas Site has been created for the Course
5. `Canceled` - Removes the Request -> Course relationship and Archives the request.
6. `Locked` - Only Admins can lock requests. Locked requests are not considered in any batch updates 


## Request Diagram
<img src="https://raw.githubusercontent.com/Mfhodges/CRF2/master/wiki/request_process.png">

[link to image](https://raw.githubusercontent.com/Mfhodges/CRF2/master/wiki/request_process.png) 
***
sources   
https://github.com/pshrmn/notes/blob/master/django/models.md