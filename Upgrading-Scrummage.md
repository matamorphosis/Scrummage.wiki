Scrummage is considered as rolling software, meaning regular updates and upgrades are made to front-end and back-end code. These updates/upgrades improve the security, functionality and design of the web application. Therefore, it is in a user's best interest to stay up to date on these updates.

This being said, directory naming conventions and plugin names remain consistent. Also changes to how the database is structured are rare, and in the event the database structure is changed. It will be part of a major version upgrade, and it will be clearly mentioned on the main README.md file with instructions on how to upgrade provided.

Therefore, rolling upgraded are pretty easy, you can either pull the latest code from github, which will only overwrite the necessary files or you can clone the repository to a new directory. Please do the following if going for the second option:

**DO NOT DELETE YOUR OLD COPY OF SCRUMMAGE UNTIL AFTER YOU HAVE FINISHED.**

1. Clone the latest repository to your machine.

2. Copy your "protected" folder from your old directory to your new one. This folder is located at "<YOUR SCRUMMAGE DIRECTORY>/lib/static/protected" and contains all output data from running the plugins, including screenshots and local copies of discovered data.

3. Navigate to the "installation" directory from your main Scrummage directory, and run the following command to generate a new config.json file (The database details can be found in your current config.json file, which can be found at <SCRUMMAGE DIRECTORY>/lib/plugins/common/config/config.json.):
```
user@linux:<SCRUMMAGE DIRECTORY>/installation$ python3 Generate_JSON_Config.py -d <DATABASE NAME> -u <DB USERNAME> -p <DB PASSWORD>
```

4. Open the new config.json file, and migrate all your API keys to your new config.json file.

5. Finally install all python requirements, incase any have been added in the latest upgrade:
```
user@linux:<SCRUMMAGE DIRECTORY>/installation$ pip3 install -r python_requirements.txt
```

6. You should be good to go...