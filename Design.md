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

