## Database Models
The UML diagram for our database models is:

![](http://yuml.me/d25b29e1)

The associations are:
- Each bill has one and only one sponsor, which is a legislator.
- Each legislator has 0 or more votes on bills.
- Each committee has one and only one committee chair, which is a legislator.
- Each legislator is in 0 or more committees.
- Each bill is proposed by 0 or more committees.

### Legislators
This model tracks members of both the House and Senate including media and contact information.  

    class legislator(Base):
        __tablename__ = 'legislators'
        id = Column(Integer, primary_key=True)
        first_name = Column(String(80))
        last_name = Column(String(80))
        chamber = Column(String(80))
        gender = Column(String(80))
        birthday = Column(String(80))
        party = Column(String(80))
        state = Column(String(80))
        twitter = Column(String(80))
        website = Column(String(80))
        bio_guide = Column(String(80))
        contact_form = Column(String(2048))
        image = Column(String(2048))

The id for the legislator is the primary key in our database. The bio_guide is used across API's, in particular GovTrack and Sunlight API's and allowed us to cross-reference data when establishing the many to many relationships between legislators and committees and between legislators and bills.

### Committees
This model stores data for all committees including subcommittees.   

    class committee(Base):
        __tablename__ = 'committees'
        id = Column(Integer, primary_key=True)
        name = Column(String(256))
        chamber = Column(String(80))
        website = Column(String(80))
        jurisdiction = Column(Text)
        is_subcommittee = Column(Boolean)
        committee_id = Column(String(80))
        fk_chair = Column(Integer, nullable=True)

We construct these directly from an API call to Sunlight Labs.  The committee chair links back to one legislator which we are able to determine in our database according to the legislator's id.  There is a variable field, jurisdiction, which acts as a general description of the committee.  This field is often empty in subcommittees.

### Bills
The bills model contains the general status of a bill.

    class bill(Base):
        __tablename__ = 'bills'
        id = Column(Integer, primary_key=True)
        name = Column(Text)
        bill_id = Column(String(80))
        bill_type = Column(String(80))
        date_intro = Column(String(80))
        house_status = Column(String(80))
        senate_status = Column(String(80))
        link = Column(String(2048))
        current_status_label = Column(Text)
        current_status_description = Column(Text)
        current_status = Column(String(80))
        fk_sponsor = Column(Integer, nullable=True)

We base the bill scraping off committees in order to create a diverse relationship between the bill models and committee models.  The result is a subset of bills which are linked back to the various committees which they passed through and committees which are linked to multiple bill models.  Considering the amount of bills stored by the API's, we are currently only grabbing five bills from each committee. In addition, we are getting twenty recent bills per legislator.

## Associations
We also have three tables dedicated to describing many-to-many associations between the models.

### Committee Members
This is an association between legislators and committees.

    class committee_member(Base):
        __tablename__ = 'committee_members'
        legislator_id = Column(Integer, primary_key=True)
        committee_id = Column(Integer, primary_key=True)

### Bill Committees
This is an association between bills and committees.

    class bill_committee(Base):
        __tablename__ = 'bill_committees'
        bill_id = Column(Integer, primary_key=True)
        committee_id = Column(Integer, primary_key=True)

### Votes
This is an association between legislators and bills.

    class vote(Base):
        __tablename__ = 'votes'
        legislator_id = Column(Integer, primary_key=True)
        bill_id = Column(Integer, primary_key=True)
        result = Column(String(80))