Unit tests for the models can be found in [tests.py](https://github.com/pikachuchu/cs373-idb/blob/master/tests.py). These tests use Python's [unittest framework](https://docs.python.org/3/library/unittest.html), which provides tools for creating automated tests in an object-oriented way. Currently, the models are still being set-up, so the tests cannot be run.

Each of the models has four unit tests all of which operate off one instance of the database.  The following is a brief description of the tests we have:

### Test type 1: Writing
For the first type of test  we simply see if we can write a new row to the database and check to make sure the database is one row larger.  
### Test type 2: Reading
Next we check read access by creating a new row with an attribute and reading it back in.  
### Test type 3: Filtering
For test three we check our ability to filter on a specific field.  After creating a row we filter and read in attributes to determine we have found the correct row through the filter.  
### Test type 4: Deleting
Lastly we test the ability to delete rows out of the data base.

## Future Work
When the API is implemented, there will also be tests for each of the API calls to ensure that we get the data that we expect. In addition, there will be tests for the frontend portion of the website. Eventually, these tests will run on demand when a /tests endpoint is hit.