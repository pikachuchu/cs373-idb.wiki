## Database Models
### Representatives
This model tracks members of both the House and Senate including media and contact information.  

    class rep(Base):
    __tablename__ = 'rep'
    id = Column(Integer, primary_key=True)
    first_name = Column(String)
    last_name = Column(String)
    chamber = Column(String)
    gender = Column(String)
    birthday = Column(String)
    party = Column(String)
    state = Column(String)
    twitter = Column(String)
    youtube = Column(String)
    website = Column(String)
    contact_form = Column(String)
    image = Column(String)
    committees = relationship("committee", secondary=rep_committee_table)

    search_vector = Column(TSVectorType('first_name', 'last_name', 'chamber', 'party', 'state'))
    )

The id for the representative is a unique identification used across API's, in particular GovTrack and Sunlight API's.  This allows us to cross reference data when establishing the many to many relationships between representatives and committees.  

### Committees
This model stores data for all committees including subcommittees.   

    class committee(Base):
    __tablename__ = 'committee'
    id = Column(String, primary_key=True)
    name = Column(String)
    chamber = Column(String)
    website = Column(String)
    jurisdiction = Column(Text)
    fk_chair = Column(Integer, ForeignKey("rep.id"))

    search_vector = Column(TSVectorType('name', 'chamber', 'chair'))
    )

We construct these directly from an API call Sunlight.  The committee chair links back to one representative which we are able to determine in our database according to the uniform id.  There is a variable field, jurisdiction, which acts as a general description of the committee.  This field is often empty in subcommittees.

### Bills
The bills model contains the general status of a bill.

    class bill(Base):
    __tablename__ = 'bill'
    id = Column(String, primary_key=True)
    name = Column(String)
    date_intro = Column(String)
    house_status = Column(String)
    senate_status = Column(String)
    fk_sponsor = Column(Integer, ForeignKey("rep.id"))
    committees = relationship("committee", secondary=bill_committee_table)

    search_vector = Column(TSVectorType('name', 'year', 'result'))
    )

We base the bill scraping off committees in order to create a diverse relationship between the bill models and committee models.  The result is a subset of bills which are linked back to the various committees which they passed through and committees which are linked to multiple bill models.  Considering the amount of bills stored by the API's, we are currently only grabbing five bills from each committee. 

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
