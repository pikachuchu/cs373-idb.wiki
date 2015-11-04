
## RESTful API

The full documentation of the RESTful API can be found [here](http://docs.politicianhub1.apiary.io/#). This API has not yet been implemented but will eventually support GET requests for representative, committee, and bill data. The data returned from each request is the subset of data that we decided would be most useful to the user.

Here are the API calls that we will support:

### Representative Data
GET /reps
- returns a status code of 200 and a JSON array of all representatives

GET /rep/{rep_id}
- returns a status code of 200 and the JSON object for a single representative if `rep_id` exists, and a status code of 404 otherwise

Fields of Sample JSON Object:

    - "id": 2,
    - "first_name": "Trent",
    - "last_name": "Kelly",
    - "chamber": "house",
    - "gender": "M",
    - "birthday": "1973-02-08",
    - "party": "Republican",
    - "state": "MS",
    - "twitter": "reptrentkelly",
    - "youtube": null,
    - "website": "http://franks.house.gov",
    - "contact_form": "http://contact-reptrentkelly.gov",
    - "committees": [ {"id": "HSIF", "name": "Committee Name" }]
    - "image_url": "https://raw.githubusercontent.com/unitedstates/images/gh-pages/congress/450x550/A000012.jpg"

### Committee Data
GET /committees
- returns a status code of 200 and a JSON array of all committees

GET /committee/{committee_id}
- returns a status code of 200 and the JSON object for a single committee if `committee_id` exists, and a status code of 404 otherwise

Fields of Sample Committee JSON Object:

    - "id": "SSGA18",
    - "name": "Federal Spending Oversight and Emergency Management",
    - "chamber": "senate",
    - "website": "http://hsgac.senate.gov/",
    - "jurisdiction": "The Federal Spending Oversight and Emergency Management is responsible for...",
    - "chair": { "name": "Rand Paul", "id": 3  }

### Bill Data
GET /bills
- returns a status code of 200 and a JSON array of all bills

GET /bill/{bill_id}
- returns a status code of 200 and the JSON object for a single bill if `bill_id` exists, and a status code of 404 otherwise

Fields of Sample Bill JSON Object:
    
    - "id": "s994-114",
    - "name": "Native American Energy Act",
    - "date_introduced": "2015-01-26",
    - "committees": [ "HSII", "HSII06", "HSII24", "SLIA"],
    - "sponsor": { "name": "Don Young", "id": 15 },
    - "house_status": "pass",
    - "senate_status": "fail"

## Future Work
In addition to GET requests, it would also be useful to add PUT requests to update data through the API. These requests would need to be authenticated in order to prevent everyone from updating the data. Since new representatives are elected to Congress every few years, it would also be useful to have DELETE requests to delete records and POST requests to add new records in. An additional consideration is to have the API organized by the Congress number in order to keep a history of data as the years go by.