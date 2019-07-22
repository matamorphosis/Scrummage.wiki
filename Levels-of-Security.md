Currently Scrummage supports 2 simple levels of security using boolean values which can be set to True or False. In the backend database this value is called "is_admin". Users where this value is set to False, or in other words does not have admin rights can only read and browse the web application; therefore, they cannot write anything to the database or execute any plugins. Ultimately they can do everything an admin can do except:
* Create a result or task.
* Make changes to a result or task.
    * Duplicate a task
    * Delete a result or task
* Execute ("Run" Function) a task.
* Verify that the output options are configured correctly.

Creating an admin user versus a non-admin user:

*Admin:*
```
user@linux:~$ python3 Create_User.py --username/-u Username --password/-p Password --admin/-a True --blocked/-b False
```
*Non-Admin:*
```
user@linux:~$ python3 Create_User.py --username/-u Username --password/-p Password --admin/-a False --blocked/-b False
```
This functionality may or may not be upgraded in future depending on demand. Such as a user who can read and write but not execute, and a user who can read and execute but not write.

Additionally, considerations for allowing admin users to make changes to other, non-administrative user accounts is underway. But again is subject to demand.