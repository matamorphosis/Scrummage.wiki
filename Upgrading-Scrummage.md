Scrummage is considered as rolling software, meaning regular updates and upgrades are made to front-end and back-end code. These updates/upgrades improve the security, functionality and design of the web application. Therefore, it is in a user's best interest to stay up to date on these updates.

This being said, directory naming conventions and plugin names remain consistent. Also changes to how the database is structured are rare, and in the event the database structure is changed. It will be part of a major version upgrade, and it will be clearly mentioned on the main README.md file with instructions on how to upgrade provided.

Therefore, rolling upgrades are pretty easy, you can either pull the latest code from github, which will only overwrite the necessary files or you can clone the repository to a new directory. Please do the following if going for the second option:

**DO NOT DELETE YOUR OLD COPY OF SCRUMMAGE UNTIL AFTER YOU HAVE FINISHED.**

1. Clone the latest repository to your machine.

2. Copy your "protected" folder from your old directory to your new one. This folder is located at "<YOUR SCRUMMAGE DIRECTORY>/lib/static/protected" and contains all output data from running the plugins, including screenshots and local copies of discovered data.

3. Navigate to the "installation" directory from your main Scrummage directory, and run the following command to generate a new config.json file (Please take a copy of your current config details, such as the database details. These be found in your current config.json file, which can be found at <SCRUMMAGE DIRECTORY>/lib/plugins/common/config/config.json.) The Generate_JSON_Config.py script resets everything to default, but will add any new configuration not added by the previous release:
```
user@linux:<SCRUMMAGE DIRECTORY>/installation$ python3 Generate_JSON_Config.py -d <DATABASE NAME> -u <DB USERNAME> -p <DB PASSWORD>
```

4. Open the new config.json file, and migrate all your API keys to your new config.json file.

5. Finally rerun the below command to install **all python requirements**. This is to ensure any new libraries added in the latest upgrade will be installed on your system:
```
user@linux:<SCRUMMAGE DIRECTORY>/installation$ pip3 install -r python_requirements.txt
```

6. You should be good to go...

# Version 2+ Upgrade from any version before Version 2:  
For version 2+, additional to the normal upgrade procedure listed above, database table updates are required for the API. In order to do this the following must be performed (This assumes you have used default naming conventions for the user and database username:
1. Log into the PostgreSQL user account with sudo:
```
user@linux:~$ sudo -i -u postgres
```
2. As the PostgreSQL user execute psql:
```
postgres@linux:~$ psql
```
3. Using psql connect to the Scrummage database:
```
postgres=# \c scrummage
```
4. Now execute the following two commands to add the missing columns in the table:
```
scrummage=# ALTER TABLE users
scrummage-# ADD COLUMN api_key TEXT;
scrummage=# ALTER TABLE users
scrummage-# ADD COLUMN api_generated_time TEXT;
```
5. Lastly, exit psql and the PostgreSQL user:
```
scrummage=# \q
postgres@linux:~$ exit
```