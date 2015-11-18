For the search capability in our website, we used [Swiftype](https://swiftype.com/). Swiftype allowed us to enter our website's URL and indexed the pages for us using a webcrawler to go through all the links accessible from our homepage. The search engine could then be queried through the API Swiftype provided.

### Creating a Sitemap
Even though Swiftype is able to crawl through our website for the links, we ran into an issue with the dynamic content that we had for all the legislator, committee, and bill pages. The first time we tried creating the search engine, only 7 pages were indexed. This was because the table was dynamically loaded, so the web crawler was unable to reach all the links to the legislators, committees, and bills when visiting those pages. To get around this issue, we specified the urls to include in sitemap.xml.

### Problems with React Pages
Even with the sitemap, the Swiftype was still unable to index all the pages. This was because the pages used React to generate the HTML. By the time the HTML was rendered, the crawler would have moved on to the next page. With further research, we found that React can be search friendly, but the content of pages would have to be rendered on the server side instead of client side (Source [here](https://builtvisible.com/react-js-seo/)). This required using a server that would be able to run JavaScript, such as Node.js. Given the constraints of the project to use Flask for the server, we had to work around this problem by rewriting the pages with JSON data that was passed to the client from the server. After this rewrite, Swiftype was able to index the content of the pages.

### Using the API
Swiftype provides ready-to-use code for basic search functionality, but this did not meet the requirement that multiword searches must display AND results followed by OR results. Forutnately, Swiftype also has an API that would allow us to query for search results in order to build our own custom search page.

The API call used for single word searches was:

`https://api.swiftype.com/api/v1/public/engines/search.json?q={word}&engine_key={engine_key}`

For multiword searches, two separate API calls were made:

1. `https://api.swiftype.com/api/v1/public/engines/search.json?q={word1+AND+word2}&engine_key={engine_key}`
2. `https://api.swiftype.com/api/v1/public/engines/search.json?q={word1+OR+word2}&engine_key={engine_key}`

In order to contextualize the word, we used the `highlight` field of the result, which provided the HTML to bold the words.