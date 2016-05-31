I highly recommend that you follow [this tutorial](https://cloud.google.com/python/getting-started/using-cloud-sql), which gives steps on initial project and installation setup with Google Cloud Platform and how to deploy a Flask application that uses CloudSQL. In addition, the [sample code](https://github.com/GoogleCloudPlatform/getting-started-python/tree/master/2-structured-data) provides an introduction to Flask and Flask-SQLAlchemy.

That being said, here's an outline that is more specific to this application:

### Initial Setup
1. [Start the free trial](https://cloud.google.com/) with Google Cloud Platform. You will have to provide payment information, but you will be given $300 credit in the 60-day free trial, which should be sufficient for this class.

    [[images/gcp_setup_1.png]]

2. Follow the [Before you begin](https://cloud.google.com/python/getting-started/using-cloud-sql#before-you-begin) steps.

### Application Structure

├── app.yaml  
├── config.py  
├── main.py  
└── tests.py  
├── requirements.txt  
├── makefile  
├── .travis.yml  
├── .gitignore  
├── politicianhub/  
│   ├── __init__.py  
│   ├── api.py  
│   ├── data_loader.py  
│   ├── database.py  
│   ├── generate_sitemap.py  
│   ├── marvel.py  
│   ├── models.py  
│   ├── static/  
│   └── templates/  
├── data/  
├── class_requirements/  

### Deployment

### Debugging