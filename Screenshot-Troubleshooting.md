There are two main reasons why the screenshot functionality can fail to work.

1. An issue with Google Chrome/Chrome Driver:  
  a. Google Chrome is not installed.  
  b. The ChromeDriver does not exist
  c. The ChromeDriver does not match the version of Google Chrome installed.  
  d. The ChromeDriver and Google Chrome paths are not referenced correctly in the config.json file.

2. Scrummage.py has been executed as sudo. This python program is intended to only be executed as a non-super user account.

To resolve the latter, it is simple, do not run Scrummage.py as the root user.

To resolve this, ensure Google Chrome is installed and up-to-date. Then obtain your version of Google Chrome which can be found one of two ways:
1. Opening up the Google Chrome browser > selecting the three dots on the top right of the screen > clicking Help > then clicking "About Google Chrome".
2. Opening up a terminal/bash and typing  
`user@linux:~/$ google-chrome --product version`