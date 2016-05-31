### Application Structure for [gcloud-platform Branch](https://github.com/pikachuchu/cs373-idb/tree/gcloud-platform)
NOTE: This is not "perfect" and there definitely can be refactoring done, especially for the separation of logic between the Python files in the politicianhub/ directory, for the frontend code, and for test configuration. I tried to model this as much as possible after the [sample application](https://github.com/GoogleCloudPlatform/getting-started-python/tree/master/2-structured-data) without spending too much time refactoring from the [application we made during class](https://github.com/pikachuchu/cs373-idb).

```
|-- app.yaml              # runtime config file for App Engine
|-- config.py             # config for Flask app, DON'T COMMIT THIS since it contains secrets and passwords
|-- main.py               # entrypoint to Flask app
|-- tests.py              # tests for politicianhub/models.py
|-- requirements.txt      # pip requirements
|-- makefile
|-- .travis.yml           # Travis CI config file
|-- .gitignore 
|-- politicianhub/        # contains all code for Flask app
|   |-- __init__.py       # Flask app creation and non-API routes
|   |-- api.py            # API routes
|   |-- data_loader.py    # script that populates database
|   |-- database.py       # code for accessing database
|   |-- marvel.py         # code for accessing Marvel group's API
|   |-- models.py         # SQLAlchemy database models
|   |-- static/           # contains static images, css files
|   |-- templates/        # contains html templates
|-- data/                 # contains scripts to scrape data from external APIs and JSON files for scraped data
|-- class_requirements/   # contains additional requirements for the class
```