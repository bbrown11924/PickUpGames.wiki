# Running Tests

Automated tests can be run using the command: `python manage.py test` from the root PickUpGames directory. To test the app manually, the command `python manage.py runserver` should be used instead. This will provide a localhost url for where the site can be accessed.

All tests (manual or automated) must be run in a virtual environment with the necessary dependencies installed. To create the virtual environment, use the following commands:

1. `pip install virtualenv` (or `python3 -m pip install --user virtualenv`)
2. `python -m virtualenv venv`

To activate the virtual environment (either during setup or for regular use), use one of the following commands:

Windows: `.\venv\Scripts\activate`

Linux: `source venv/bin/activate`

To install the necessary dependencies, run:

`pip install -r ./requirements.txt`


# Writing Tests

Tests should be specified in the file `PickUpGames/pickup/test.py` or in another file that is included imported into that file.

Tests should be organized into classes, with each class containing similar tests. These class should be derived from the `django.test.TestCase` class. Each individual test should be a member function of that class, each containing no arguments other than `self`. Tests must be named starting with the word `test`. For consistency, function names for tests should use underscores between words, not camel case.

All properly defined tests will be run as a part of the `python manage.py test` command. Running this command will create a separate test database that is created when the tests are run and destroyed afterwards. This behavior can be overridden using the `--keepdb` flag.


# CI Testing

In to automated testing that is manually triggered (see above), automated testing is also performed through GitHub using GitHub actions. There is a script to perform continuous integeration (CI) testing located at `.github/workflows/django.yml`. This script specifies when and how CI testing should be performed.

CI testing is currently configured to occur whenever a push or pull request are performed. Upon either, the automated tests will be run through GitHub, and the result of the tests will be saved. For a push, a green checkmark will appear on the screen for the commit pushed. The results of all triggered tests are displayed under the "Actions" tab on the GitHub website. Through this interface, the more detailed test results can be viewed by clicking on the appropriate run then selecting one of the jobs and expanding the "Run Tests" step. This will display the same output that would have been displayed had the automated test suite been triggered from the terminal. For pull requests, the results of the automated CI tests will be displayed under the "Checks" tab.