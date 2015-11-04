Unit tests for the models can be found in [tests.py](https://github.com/pikachuchu/cs373-idb/blob/master/tests.py). These tests use Python's [unittest framework](https://docs.python.org/3/library/unittest.html), which provides tools for creating automated tests in an object-oriented way.

To run the tests, simply run `make test`. The prerequisites for running the tests include a mysql database with a user named `travis` and a database named `test`.

### Tests for Models
Each of the models has four unit tests all of which operate off one instance of the database.  The following is a brief description of the tests we have:

#### Test type 1: Writing
For the first type of test, we simply see if we can write a new row to the database and check to make sure the database is one row larger.
#### Test type 2: Reading
Next, we check read access by creating a new row with an attribute and reading it back in.  
#### Test type 3: Filtering
For test three, we check our ability to filter on a specific field.  After creating a row we filter and read in attributes to determine we have found the correct row through the filter.  
#### Test type 4: Deleting
Lastly, we test the ability to delete rows out of the data base.

### Tests for Associations
In addition, each of the tables for associations (bill_committees, votes, committee_members) has three unit tests. The following is a brief description of those tests:

#### Test type 1: Writing
For the first type of test, we check if we can write a new row to the database and verify the table is one row larger.
#### Test type 2: Reading
Next, we check that we can read from the table.
#### Test type 3: Deleting
Finally, we check that we can delete a row in the table.