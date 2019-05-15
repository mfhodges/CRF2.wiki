# Welcome to the CRF2 wiki!

The beta version of the app is hosted here: https://demo-crf.herokuapp.com/

Here I have provided documentation on the code for the new Course Request Form ( CRF2 )
If you are looking for user-documentation please see: < link tba >

## Intro
The CRF2 is a django application that utilizes the [Django REST framework](https://www.django-rest-framework.org/) to build a Web API. 
I have decided to use this toolkit since it supports ([source](https://www.django-rest-framework.org/)):
* The Web browsable API is a huge usability win for development 
  * I can easily access the data and see how it it stored.
* Authentication policies including packages for OAuth1a and OAuth2.
  * Allows rights based on user type easily
* Serialization that supports both ORM and non-ORM data sources.
* Extensive documentation, and great community support.

## :bulb: List of Feature Improvements 

See google spreadsheet [here](https://docs.google.com/spreadsheets/d/1GKGDEY_XoXXvXSSBjOwYJLOUBVhT5HKTTgfQusxitlM/edit?usp=sharing)

## Outline
I have attempted to break down the documentation into these categories. For a full understanding of the application please read the following linearly  

* [Architecture Outline](https://github.com/Mfhodges/CRF2/wiki/Architecture_Outline) 
  * Explains: data flow, user types, and ...?
* [API_documentation](https://github.com/Mfhodges/CRF2/wiki/API_documentation)
  * In-depth of URL structure/API methods and authentications
* [Communicating with Canvas](https://github.com/Mfhodges/CRF2/wiki/Communicating-with-Canvas)
* [Automated Tasks with Celery](https://github.com/Mfhodges/CRF2/wiki/Celery)
* [Logs and Archiving](https://github.com/Mfhodges/CRF2/wiki/Logs_and_Archiving)
* [Email Services](https://github.com/Mfhodges/CRF2/wiki/Email_Services)
* [Admin Portal documentation](https://github.com/Mfhodges/CRF2/wiki/Admin_Portal) ( also contains UI-documentaion )
