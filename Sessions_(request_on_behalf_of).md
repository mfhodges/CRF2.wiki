 :wrench: ***DRAFT*** :pencil:

To manage a course request on behalf of another user, the pennkey of the user that is being masqueraded as is stored as a session variable. This session variable/cookie is set to expire when the user's Web browser is closed.  

### How is the pennkey validated?
Great question Maddy! It would be silly to check if they are already a user in the application because users are created on their first log-in. Hence, if they haven't logged in they wouldn't be in the system but still may have a valid pennkey that someone could masquerade as. 






https://docs.djangoproject.com/en/2.1/topics/http/sessions/