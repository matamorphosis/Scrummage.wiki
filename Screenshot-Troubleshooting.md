Usually there are two main reasons why the screenshot functionality can fail to work.

1. An issue with google chrome:
  a. Google Chrome is not installed.
  b. The ChromeDriver does not match the version of chrome installed.

To resolve this, ensure Google Chrome is installed and up-to-date. Additionally get the version of ChromeDriver that matches your Chrome version [here](https://chromedriver.chromium.org/downloads). (To retrieve your version of Chrome go to Help > About Google Chrome from the menu in the top-right hand corner of the Google Chrome window.

Usually in this case, the terminal will show something similar to the following:
```
WARNING:flask.app:Screenshot requested for result number 1457 by admin.
Exception in thread Thread-53:
Traceback (most recent call last):
  File "main.py", line 425, in grab_screenshot
    options=chrome_options
  File "/home/matt/.local/lib/python3.7/site-packages/selenium/webdriver/chrome/webdriver.py", line 81, in __init__
    desired_capabilities=desired_capabilities)
  File "/home/matt/.local/lib/python3.7/site-packages/selenium/webdriver/remote/webdriver.py", line 157, in __init__
    self.start_session(capabilities, browser_profile)
  File "/home/matt/.local/lib/python3.7/site-packages/selenium/webdriver/remote/webdriver.py", line 252, in start_session
    response = self.execute(Command.NEW_SESSION, parameters)
  File "/home/matt/.local/lib/python3.7/site-packages/selenium/webdriver/remote/webdriver.py", line 321, in execute
    self.error_handler.check_response(response)
  File "/home/matt/.local/lib/python3.7/site-packages/selenium/webdriver/remote/errorhandler.py", line 242, in check_response
    raise exception_class(message, screen, stacktrace)
selenium.common.exceptions.SessionNotCreatedException: Message: session not created: This version of ChromeDriver only supports Chrome version 76
```

2. Main.py has been executed as sudo. This python program is intended to only be executed as a non-super user account.