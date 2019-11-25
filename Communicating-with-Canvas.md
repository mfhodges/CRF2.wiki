 :wrench: ***DRAFT*** :pencil:

Site creation is handled in the `course/tasks.py` and other syncing/reading from Canvas is done in `course/utils.py`


## Canvas Guides
[What is the hierarchical structure for Canvas accounts?](https://guides.instructure.com/m/4214/l/55343)



## Creating a Course Site 
##### _this breaks down the fields of the form and how they function. Basic course site creation [api doc](https://canvas.instructure.com/doc/api/courses.html#method.courses.create)_


#### Cross-listed Courses
If a course is cross-listed, it will be specified in the Course Info. These courses will be associated with one request and be created in one Canvas Site. There is not the ability to request them separately since they will ultimately have the same enrollments. 

##### Specifics of API
...Content Coming Soon...

#### Title Override
By default, the course site will take the course title provided by the Registrar however, if specified an alternate can be provided.

##### Specifics of API
...Content Coming Soon...

#### Multi-Section Course Sites
Users have the ability to specify if they would like to group sections of a course into the same site or create a site for an individual section. You can only group in the sections in which you are listed as an instructor. 

##### Specifics of API
...Content Coming Soon...

#### Copying over Content
Users have the ability to copy content over from any course that they are listed as an Instructor, TA, Designer, or Librarian. Users also have the ability to specify what content they want to be copied over. The content types are: 
- course_settings,
- assignments,
- external_tools,
- files,
- topics,
- calendar_events,
- quizzes,
- wiki_pages,
- modules,
- outcomes  

##### Specifics of API
[api doc](https://canvas.instructure.com/doc/api/courses.html#method.content_imports.copy_course_content)
...Content Coming Soon...


#### Library Services
to add library reserves to your course

##### Specifics of API
- add an external tool to tabs
...Content Coming Soon...

#### Additional Instructions
Mostly for Courseware team to make the necessary configurations to your course.

## Checking if a Course Site already exists in Canvas
Sometimes a course will be associated with a canvas site not through the CRF. Because of this situation, there must be a process to check if a course already has a course site ( therefore cannot be requested in the CRF ).

This "check" will happen:
As a course is being created in the CRF ( the course is then marked as requested == True )  
After a request has been made with the associated course. ( the request is then locked and Courseware Support is notified )  
Possibly in a nightly process but Maddy does not like the idea of doing that much extra work ...


## API wrappers & other fun bits
https://github.com/ucfopen/canvasapi   
https://github.com/unsupported/canvas/tree/master/api  

[set tabs](https://github.com/unsupported/canvas/tree/master/api/bulk_set_course_tabs/python)  
[course_copy](https://github.com/unsupported/canvas/blob/master/api/do_course_copy/python_simple/do_course_copy.py)  


[reset courses](https://github.com/unsupported/canvas/tree/master/api/bulk_reset_courses/python)   
[bulk assign avatars](https://github.com/unsupported/canvas/tree/master/api/bulk_assign_avatars/python)  