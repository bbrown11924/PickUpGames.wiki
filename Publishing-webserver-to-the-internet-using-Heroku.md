[Heroku wiki](https://devcenter.heroku.com/articles/deploying-python)

The dependencies in `requirements.txt` are what Heroku will install for your project. In pickupgames this file exists and will be maintained to contain all of the packages.  If a package is added, update this file using `pip freeze > requirements.txt`

To deploy the app use the heroku CLI to create a heroku app with `heroku create`.  Following this, simply push your django project to the project using `git push heroku main`.  This will deploy the project.

Heroku has limited resources for free users, so use `heroku ps` to verify the amount of free usage remaining for the month.