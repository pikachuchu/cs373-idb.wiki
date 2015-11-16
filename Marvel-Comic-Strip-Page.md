In the last phase of the project, we had to utilize [another groups API](http://docs.marvel.apiary.io/#introduction/resources) to create our own page. The group we were assigned exposed data on Marvel characters and their comics.

In order to make the page relevant to our website, we decided to combine our own data with the data we got from the Marvel API. Since we had information on when legislators were born and comics had information on when they were published, it made sense to associate the dates. We ended up allowing the user to select a legislator and displaying a list of comics the legislator may have read when growing up.

### Difficulties using the Marvel API
One of the difficulties we encountered was that we were unable to programmatically get data from the API since cross-origin headers were not allowed. This getting the other group to place a @cross_origin decorator for each of the endpoints that can be exposed to the public.

Another difficulty was that we were only allowed to get back 20 comics at a time, which meant we had to make multiple requests to the API in order to get all the comics.