
## RESTful API

The full documentation of the RESTful API can be found [here](http://docs.politicianhub1.apiary.io/#). This API supports GET requests for legislator, committee, and bill data. The data returned from each request is the subset of data that we decided would be most useful to the user.

Here are the API calls that we support:

### Legislator Data
GET /legislators
- returns a status code of 200 and a JSON array of all legislators
- optional arguments to filter by (i.e. GET /api/v1/legislators?chamber=house&state=IL):
    - bio_guide
    - birthday
    - chamber
    - first_name
    - gender
    - id
    - last_name
    - party
    - state
    - twitter

GET /legislators/{legislator_id}
- returns a status code of 200 and the JSON object for a single representative if `rep_id` exists, and a status code of 404 otherwise

Fields of Sample JSON Object:
    - "bio_guide": "B001236"
    - "birthday": "1966-10-04"
    - "chamber": "house"
    - "committees": [19, 21]
    - "contact_form": "http://contact-me.gov"
    - "first_name": "Darin"
    - "gender": "M"
    - "id": 1
    - "image": "https://raw.githubusercontent.com/unitedstates/images/gh-pages/congress/450x550/A000014.jpg"
    - "last_name": "LaHood"
    - "party": "Republican"
    - "state": "IL"
    - "twitter": null
    - "votes": [
           {
                "bill_id": 6,
                "result": "Yea"
           }
       ]
    - "website": "https://lahood.house.gov/"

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