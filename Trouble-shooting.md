 :wrench: ***DRAFT*** :pencil:

--

If the server is down check these:
1. Datawarhouse connection - see `config/config.ini` for credentials 
2. Canvas Connection - see `config/config.ini` for credentials 
3. General server set up - https://github.com/upenn-libraries/crf2_config

## Datawarehouse
User information is pulled from the (DW employee general table)[https://provider.www.upenn.edu/computing/da/dw/salmgt/employee_general.e.html]

#### Updating the DW connection
Every six months the DW password MUST be reset. After you reset the password you can sign into the server, start a shell and run the following to test that everything is okay.

```
$ python3 manage.py shell
>>> from course.utils import *
>>> datawarehouse_lookup(PPENN_KEY='mfhodges')
```
If you get an error message that means something is wrong with the username/password. The next step is to test this locally on your machine

```
$ sqlplus whse.upenn.edu # OR sqlplus <username>/<password>@whse.upenn.edu
```


## Canvas
The Canvas API is used in a few places in the CRF. This is primarily in `tasks.py` ( to create canvas sites ), `canvas/` (helper functions), and `utils.py` (to sync user canvas info).

The (Canvas API Wrapper)[https://github.com/ucfopen/canvasapi] is relied on all interactions with Canvas.


## Log in
pennkey sso. 

