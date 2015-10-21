In order to get all the data necessary for the website, we used the [Congress API](https://sunlightlabs.github.io/congress/) from Sunlight Labs and the [GovTrack API](https://www.govtrack.us/developers/api). Read below for our methodology on collecting representative, committee, and bill data.

## Collecting Representative Data

Most of the data on representatives was collected by iterating through all the results of a GET request on https://www.govtrack.us/api/v2/role?current=true&limit=543. These results, however, did not have any data on the committees the representatives were in. In order to get these committees, we queried http://congress.api.sunlightfoundation.com/legislators. At first, we filtered the data by the last name of the representative, but there were several representatives that shared last names. In order to circumvent this problem, we ended up using the bioguide_id. According to the [Sunlight Labs API Documentation on Legislators](https://sunlightlabs.github.io/congress/legislators.html), 

`the bioguide_id will be present and unique for all members of Congress. It is an official ID, assigned by Congress, and is the most suitable for use as a unique ID.`

Another issue was that the neither API had any information on the representative's picture, which was necessary for us to display that image on the website. Luckily, all but two of the images were found in the [unitedstates/images Github repo](https://github.com/unitedstates/images) with the filename corresponding to the bioguide_id. For the remaining two images, it was easy to search for an image from other sources.

## Collecting Committee Data

In order to collect data on the committees, we first did a GET request on https://www.govtrack.us/api/v2/committee?limit=228&obsolete=false and limited the searches to non-obsolete committees. Both parent and subcommittees were included in this search. Because we wanted to link the committees to the representatives, we also had to do a GET request on http://congress.api.sunlightfoundation.com/committees for the specific committee_id in order to get the chairperson for that committee. As was the case for the bioguide_id, the committee_id is, according to [Sunlight Labs API Documentation on Committees](https://sunlightlabs.github.io/congress/committees.html), the

`official ID of the committee, as it appears in various official sources (Senate, House, and Library of Congress).`

One difficulty we encountered in the data returned from GovTrack was that some of the committee data was nested as the value for the "committee" key while others were at the top level object. This was simply solved by checking if the the value of "committee" was null and handling the cases accordingly.

## Collecting Bill Data