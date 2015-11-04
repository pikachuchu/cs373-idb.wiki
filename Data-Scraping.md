In order to get all the data necessary for the website, we used the [Congress API](https://sunlightlabs.github.io/congress/) from Sunlight Labs and the [GovTrack API](https://www.govtrack.us/developers/api). Read below for our methodology on collecting [representative](https://github.com/pikachuchu/cs373-idb/wiki/Data-Scraping#collecting-representative-data), [committee](https://github.com/pikachuchu/cs373-idb/wiki/Data-Scraping#collecting-committee-data), and [bill](https://github.com/pikachuchu/cs373-idb/wiki/Data-Scraping#collecting-bill-data) data.

## Collecting Legislator Data

Most of the data on representatives was collected by iterating through all the results of a GET request on https://www.govtrack.us/api/v2/role?current=true&limit=543. These results, however, did not have any data on the committees the representatives were in. In order to get these committees, we queried http://congress.api.sunlightfoundation.com/legislators. At first, we filtered the data by the last name of the representative, but there were several representatives that shared last names. In order to circumvent this problem, we ended up using the bioguide_id. According to the [Sunlight Labs API Documentation on Legislators](https://sunlightlabs.github.io/congress/legislators.html), 

`the bioguide_id will be present and unique for all members of Congress. It is an official ID, assigned by Congress, and is the most suitable for use as a unique ID.`

Another issue was that the neither API had any information on the representative's picture, which was necessary for us to display that image on the website. Luckily, all but two of the images were found in the [unitedstates/images Github repo](https://github.com/unitedstates/images) with the filename corresponding to the bioguide_id. For the remaining two images, it was easy to search for an image from other sources.

## Collecting Committee Data

In order to collect data on the committees, we first did a GET request on https://www.govtrack.us/api/v2/committee?limit=228&obsolete=false and limited the searches to non-obsolete committees. Both parent and subcommittees were included in this search. Because we wanted to link the committees to the representatives, we also had to do a GET request on http://congress.api.sunlightfoundation.com/committees for the specific committee_id in order to get the chairperson for that committee. As was the case for the bioguide_id, the committee_id is, according to [Sunlight Labs API Documentation on Committees](https://sunlightlabs.github.io/congress/committees.html), the

`official ID of the committee, as it appears in various official sources (Senate, House, and Library of Congress).`

One difficulty we encountered in the data returned from GovTrack was that some of the committee data was nested as the value for the "committee" key while others were at the top level object. At first, this was simply solved by checking if the the value of "committee" was null and handling the cases accordingly, but it turned out that we needed data from both the top level and inner objects. After we discovered this, we got the committee_id and name from the top level object and the rest of the data from the inner object if it existed.

## Collecting Bill Data

The last piece of data was the bills that had been introduced to Congress. Since there are over 12,000 active bills, we ended up limiting our data to a subset. At first, we wanted to only sort by the most recent bills and gather information on the first few hundred, but we decided that this might not give us the best subset to use if we wanted to include all the Congressional committees. Fortunately, the Sunlight Labs API gave us the option to filter bills by committee_id. This allowed us to go through all the committees and get at most 5 bills that corresponded with each committee. Due to the overlap, we ended up with just 138 bills.

The full list of filters used for collecting bill data from http://congress.api.sunlightfoundation.com/bills is below:

- history.active=true (the bill is active)
- order=last_action_at (sort by most recent)
- history.house_passage_result__exists=true (the House of Representatives has taken action on the bill)
- history.senate_passage_result__exists=true (the Senate has taken action on the bill)
- committee_ids={current committee id}

In order to tie bills into representatives, we also added information on the bill's sponsor, who is the first Congress member out of potentially many others to introduce the bill (source: [Wikipedia](https://en.wikipedia.org/wiki/Sponsor_(legislative))).

Since we wanted to have more bills, we decided to also include the most recent bills that legislators voted on. This was done by getting the bill_id from the votes of each legislator and then getting the information from the APIs.

One of the difficulties with doing this is that some of the bills overlapped, so we could not initially generate our own unique id for each bill. First, we used the bill_id as the key to the dictionary we were building so duplicate bills would not show up. Once we built the initial dictionary, we created a new dictionary using our own unique id for each of the bills.

## Creating Association between Bills and Committees
In order for each bill to reference the committees involved in creating the bill, we created a Python script that iterated through all the bills and created pairs of `(bill_id, committee_id)` that would be added to the `bill_committees` table in the database.

## Creating Association between Legislators and Committees
In order for each legislator to reference the committees he/she is involved in, we created a Python script that iterated through all the legislators and created pairs of `(legislator_id, committee_id)` that would be added to the `committee_members` table in the database.

## Creating Association between Legislators and Bills
In order for each legislator to reference the recent bills he/she voted on, we created a Python script that iterated through all the legislators and created pairs of `(legislator_id, bill_id)` that would be added to the `votes` table in the database.
