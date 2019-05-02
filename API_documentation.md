 :wrench: ***DRAFT*** :pencil:  

# APIs used
- OpenData ( registrar )
- CRF ( I created 😎 )
- Canvas ( doc [here](https://canvas.instructure.com/doc/api/) ) 
  
For each of these resources I should be builing a python library ( here's a checklist i found to try to make it pretty decent: https://devchecklists.com/python-api-checklist/ )


## OpenData
This is restricted information - therefore this section has purposefully been left blank  
Essentially this serves to collect SRS course information and then use the CRF API to load it into the site.

##### JUST FOUND OUT ABOUT THIS : https://github.com/pennlabs/penn-sdk-python


## CRF
There is an OpenAPI documented at /api_doc/ in the site. Using swagger OpenAPI like [here](https://github.com/axnsan12/drf-yasg/). This is not functional but shows all of the capabilities and parameters. 

### CRF API endpoints
The course/urls.py file also documents this pretty well, if not more accurately 

Here are the capabilities of the "UI" endpoint 

| Endpoint                 | HTTP Method | Response                        |
|--------------------------|-------------|---------------------------------|
| courses/                 | GET         | Get all course                  |
| courses/{course_code}/   | GET         | Get a single course             |
| requests/                | GET         | Get all request                 |
| requests/                | POST        | Create a Request                |
| requests/{course_code}/  | GET         | Get a single request            |
| requests/{course_code}/  | PUT         | Edit a single request           |
| schools/                 | GET         | Get all schools                 |
| schools/{abbreviation}/  | GET         | Get a single school             |
| schools/{abbreviation}/  | PUT         | Edit school ( only visibility ) |
| subjects/                | GET         | Get all subjects                |
| subjects/{abbreviation}/ | GET         | Get a single subject            |
| subjects/{abbreviation}/ | PUT         | Edit school ( only visibility ) |
| autoadds/                | GET         | Get all autoadd contacts        |
| autoadds/                | POST        | Create a new autoadd contact    |
| autoadds/                | DELETE      | Destroy an autoadd contact      |   

*NOTE:* `autoadds/` is only accessible to admins


The capabilities of the /api/ endpoint support every method but can only be used by admins ( Courseware Support )

### Pagination 
By default, each request is paginated by 30 and handled by the query param `page`

### Filtering
Many of the endpoints support filtering please consult the swagger api documentation (located at `/api_doc/` in the app ) for more information on these parameters

## Canvas
please see the wiki page [communicating with canvas](https://github.com/Mfhodges/CRF2/wiki/Communicating-with-Canvas)



<hr>
https://www.django-rest-framework.org/topics/api-clients/#session-authentication

- session 



