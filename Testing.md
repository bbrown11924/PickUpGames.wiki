# Django Testing

Tests can be run using the command: `python manage.py test` from the root PickUpGames directory.

Tests should be specified in the file `PickUpGames/pickup/test.py` or in another file that is included imported into that file.

Tests should be organized into classes, with each class containing similar tests. These class should be derived from the `django.test.TestCase` class. Each individual test should be a member function of that class, each containing no arguments other than `self`. Tests must be named starting with the word `test`. For consistency, function names for tests should use underscores between words, not camel case.

All properly defined tests will be run as a part of the `python manage.py test` command. Running this command will create a separate test database that is created when the tests are run and destroyed afterwards. This behavior can be overridden using the `--keepdb` flag.