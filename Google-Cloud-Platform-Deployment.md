### Running Locally
NOTE: These steps have been tested on Mac OS X and Linux (on the CS lab machines). See [here](https://cloud.google.com/python/getting-started/using-cloud-sql#run_the_app_on_your_local_computer) for Windows.

1. Create a [Python virtual environment](http://docs.python-guide.org/en/latest/dev/virtualenvs/) and install dependencies.
    - Python 2: `$ virtualenv env`, Python 3: `$ virtualenv -p python3 env`
        - This creates the directory env/ in your current working directory, which contains Python executables and a copy of pip. You only need to run this command once.
    - `$ source env/bin/activate`
        - This activates the virtual environment.
    - `$ pip install -r requirements.txt`
        - This installs dependencies that you specify in [requirements.txt](https://github.com/pikachuchu/cs373-idb/blob/gcloud-platform/requirements.txt).

2. Run the application.
    - `$ python main.py`
        - Note that `python` now defaults to whichever version the virtual environment is. 

3. View the application at [localhost:8080](http://localhost:8080/) or whichever port you specified in [main.py](https://github.com/pikachuchu/cs373-idb/blob/gcloud-platform/main.py).

### Creating Database on CloudSQL
1. Follow the steps for [Create and configure a Cloud SQL instance and database](https://cloud.google.com/python/getting-started/using-cloud-sql#clone_the_sample_app). For [creating the CloudSQL instance](https://console.cloud.google.com/project/_/sql/create), the default options should be fine:

    [[images/cloudsql_1.png]]

2. Create tables and populate them with data.
    - `$ python politicianhub/models.py`
        - When you run [politicianhub/models.py](https://github.com/pikachuchu/cs373-idb/blob/gcloud-platform/politicianhub/models.py) directly, the `_create_database()` function is called, which uses the database configuration from [config.py](https://github.com/pikachuchu/cs373-idb/blob/gcloud-platform/config.py), creates the database tables with `db.create_all()` and calls `populate_db()` from [politicianhub/data_loader.py](https://github.com/pikachuchu/cs373-idb/blob/gcloud-platform/politicianhub/data_loader.py).

    [[images/cloudsql_2.png]]

3. To access the database directly, follow [these steps](https://cloud.google.com/sql/docs/mysql-client#mysqlclient).

### Deployment

Once you've tested that the application works locally, you can deploy it to Google Cloud Platform.

1. Make sure you have the [Google Cloud SDK installed](https://cloud.google.com/sdk/docs/).
2. Run `$ gcloud preview app deploy`.
    - This uses the configuration specified in [app.yaml](https://github.com/pikachuchu/cs373-idb/blob/gcloud-platform/app.yaml). The entire process may take up to 15 minutes and will be longer the first time you deploy.
3. View the application at [your-project-id].appspot.com.
4. See [here](https://github.com/pikachuchu/cs373-idb/wiki/Custom-Domain-with-Namecheap) for how to setup a custom domain with Namecheap.