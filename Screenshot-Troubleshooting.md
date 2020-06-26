Usually there are two main reasons why the screenshot functionality can fail to work.

1. An issue with google chrome:
  a. Google Chrome is not installed.
  b. The ChromeDriver does not match the version of chrome installed.

To resolve this, ensure Google Chrome is installed and up-to-date. Additionally get the version of ChromeDriver that matches your Chrome version [here](https://chromedriver.chromium.org/downloads). (To retrieve your version of Chrome go to Help > About Google Chrome from the menu in the top-right hand corner of the Google Chrome window.

Usually in this case, the terminal will show something similar to the following:
```
WARNING:flask.app:Screenshot requested for result number 1457 by admin.
Scrummage:Error: This version of ChromeDriver only supports Chrome version 76
```

2. Main.py has been executed as sudo. This python program is intended to only be executed as a non-super user account.