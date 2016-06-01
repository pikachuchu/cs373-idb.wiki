The version of this application on the [gcloud-platform branch](https://github.com/pikachuchu/cs373-idb/tree/gcloud-platform) is hosted on Google Cloud Platform. The following are the specific technologies used. See [Additional Resources](https://github.com/pikachuchu/cs373-idb/wiki/Google-Cloud-Platform-Additional-Resources) for a non-comprehensive list of other technologies that may be useful or fun to try.

### Google App Engine

[Google App Engine](https://cloud.google.com/appengine/) is a platform for building web and mobile applications. Although it is unlikely you'll encounter it for your website in this class, App Engine provides features for automatically scaling your application as you get more users.

The [Python Flexible Environment](https://cloud.google.com/appengine/docs/flexible/python/) on App Engine is built using Docker and allows for both Python 2.7 and 3.4. The default is Python 2.7. In order to use Python 3.4, the `python_version` must be specified in the [app.yaml](https://github.com/pikachuchu/cs373-idb/blob/gcloud-platform/app.yaml).

[[images/gcp_app_yaml.png]]

For a more in-depth overview of the Python Flexible Environment, see [here](https://cloud.google.com/appengine/docs/flexible/python/runtime#overview).

### Gunicorn

[Gunicorn](http://gunicorn.org/) is a Web Server Gateway Interface (WSGI) server for running Python web applications. There is more information on WSGI [here](http://www.fullstackpython.com/wsgi-servers.html), but it essentially specifies a standard interface between web servers and Python web applications.

### CloudSQL
[CloudSQL](https://cloud.google.com/sql/docs/) is a managed MySQL database service. This application is currently using the First Generation, which supports both MySQL 5.5 and 5.6. The Second Generation, which is currently in Beta, supports MySQL 5.6 and 5.7.

### Flask/Flask-SQLAlchemy/Flask-Testing

[Flask](http://flask.pocoo.org/) is a Python web framework. [Flask-SQLAlchemy](http://flask-sqlalchemy.pocoo.org/2.1/) is a Flask extension that provides support for [SQLAlchemy](http://www.sqlalchemy.org/). [Flask-Testing](http://pythonhosted.org/Flask-Testing/) is a Flask extension for unit testing Flask applications.