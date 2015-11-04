
## RESTful API

The full documentation of the RESTful API can be found [here](http://docs.politicianhub1.apiary.io/#). This API supports GET requests for legislator, committee, and bill data. The data returned from each request is the subset of data that we decided would be most useful to the user.

Here are the API calls that we support:

### Legislator Data
GET /legislators
- returns a status code of 200 and a JSON array of all legislators
- optional arguments to filter by:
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
- sample usage: `GET /api/v1/legislators?chamber=house&state=IL`

GET /legislators/{legislator_id}
- returns a status code of 200 and the JSON object for a single representative if `rep_id` exists, and a status code of 404 otherwise
- use `verbose=true` to get data for foreign keys "committees" and "bill_id" and replaces with corresponding JSON objects
- sample usage: `GET /api/v1/legislators/{legislator_id}?verbose=true`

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
    - "votes": [{ "bill_id": 6, "result": "Yea" }]
    - "website": "https://lahood.house.gov/"

### Committee Data
GET /committees
- returns a status code of 200 and a JSON array of all committees
- optional arguments to filter by:
    - chair
    - chamber
    - committee_id
    - id
    - is_subcommittee
    - name
- sample usage: `GET /api/v1/committees?chamber=senate`

GET /committee/{committee_id}
- returns a status code of 200 and the JSON object for a single committee if `committee_id` exists, and a status code of 404 otherwise
- use `verbose=true` to get data for foreign key "chair" replace with corresponding JSON object
- sample usage: `GET /api/v1/committees/{committee_id}?verbose=true`

Fields of Sample Committee JSON Object:

    - "chair": 57
    - "chamber": "senate"
    - "committee_id": "SSFI"
    - "id": 180
    - "is_subcommittee": false
    - "jurisdiction": "The Federal Spending Oversight and Emergency Management is responsible for...",
    - "name": "Federal Spending Oversight and Emergency Management"
    - "website": "http://hsgac.senate.gov/"

### Bill Data
GET /bills
- returns a status code of 200 and a JSON array of all bills
- optional arguments to filter by:
    - bill_id
    - bill_type
    - current_status
    - date_intro
    - house_status
    - id
    - senate_status
    - sponsor
- sample usage: `GET /api/v1/bills?senate_status=pass`

GET /bill/{bill_id}
- returns a status code of 200 and the JSON object for a single bill if `bill_id` exists, and a status code of 404 otherwise
- use `verbose=true` to get data for foreign keys "sponsor" and "committees" and replaces with corresponding JSON objects
- sample usage: `GET /api/v1/bills/{bill_id}?verbose=true`

Fields of Sample Bill JSON Object:
    
    - "bill_id": "s1482-114"
    - "bill_type": "house_bill"
    - "committees": [ 104, 188 ]
    - "current_status": "enacted_signed"
    - "current_status_description": "This bill was enacted after being signed by the President on December 19, 2014"
    - "current_status_label": "Enacted — Signed by the President"
    - "date_intro": "2015-02-04"
    - "house_status": "pass"
    - "id": 18
    - "link": "https://www.govtrack.us/congress/bills/114/s1482"
    - "name": "To adapt to changing crude oil market conditions."
    - "senate_status": "pass"
    - "sponsor": 126

## Future Work
In addition to GET requests, it would also be useful to add PUT requests to update data through the API. These requests would need to be authenticated in order to prevent everyone from updating the data. Since new representatives are elected to Congress every few years, it would also be useful to have DELETE requests to delete records and POST requests to add new records in. An additional consideration is to have the API organized by the Congress number in order to keep a history of data as the years go by.