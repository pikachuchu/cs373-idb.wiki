### Running Locally
NOTE: These steps have been tested on Mac OS X and the CS lab machines. See [here](https://cloud.google.com/python/getting-started/using-cloud-sql#run_the_app_on_your_local_computer) for Windows.

1. Create a Python virtual environment and install dependencies.
    - `$ virtualenv env` for Python 2 and `$ virtualenv -p python3 env` for Python 3
        - This creates a directory env/ in your current working directory that contains Python executables and a copy of pip. You only need to run this command once.
    - `$ source env/bin/activate`
        - This activates the virtual environment.
    - `$ pip install -r requirements.txt`
        - This installs dependencies that you specify in [requirements.txt](https://github.com/pikachuchu/cs373-idb/blob/gcloud-platform/requirements.txt).

2. Run the application.
    - `$ python main.py`

3. View the application at [localhost:8080](http://localhost:8080/) or whichever port you specified in [main.py](https://github.com/pikachuchu/cs373-idb/blob/gcloud-platform/main.py).

### Creating Database on CloudSQL

### Deployment