## Selecting our subjects
When choosing pillars, we ended up making several changes along the way. These changes were driven by three main criteria. First, that our pillar be reachable by a direct database query. Second, that our pillar's characteristics be reachable from a direct database query without requiring a prohibitive amount of work. Third, that our pillars contain characteristics capable of connecting them.

When going in (and posting our topics on piazza) we were planning on using "Authors" as a pillar. However, we quickly discovered that individual authors were not directly reachable as a query. Instead, each piece of information describing a paper contained a string that could have one or more authors, delineated by inconsistent delimiters! What this would mean, is that to build a database of Authors from the source we had chosen, we would have had to get the information for every single paper, and parsed the author string (in an only arguably valid way) millions of times. So many calls are simply prohibitive, and we instead migrated the pillar to "Countries."

However, countries also did a poor job of meeting our new-found criteria. Many, if not most, papers contained multiple authoring countries, in no guaranteed order. Attempting to match an authoring (or most-authoring) country to a paper, as it would appear in our table, is simply unreliable at best. Furthermore, we considered organizing years by highest contributing country as providing inadequate information. Most years saw the same top contributor. (U.S.A! U.S.A!) With countries bringing less than satisfactory information, we finally settled on "Journals". 

Journals contain conveniently accessed and extremely relevant information when grouped with the other two pillars. Journals vary their rate of publication over time and the "publications by year" list, as pulled from the database, comes sorted by popularity. This means that our connection: Journal->Year is both cheap and relevant. Journals also tend to prefer certain subjects over others and, once again, this list of subjects is sorted by popularity. As such our Journal->Subject connection is also both cheap and relevant.

## Selecting our characteristics
When choosing what characteristics to attach to each pillar, we once again had specific criteria. First, our characteristics must be conveniently reachable from our database. This one is not as bad as it seems, as we are building the database, and can structure it according to the characteristics we choose. Second, for each pillar, for other pillar, at least one characteristic of the former must connect to each of the latter. Third, the information cannot be worthless. (irrelevant in any context).

The characteristics had to be updated in the second portion of the project when we went to scrape the data and implement the database. Certain fields had to be removed because they were not actually in the return data from the Springer metadata API and others had to be changed to make it easier to display information accurately on certain models from the database such as adding the count for the top years and journals so that more can be displayed then just the name of the journal or the year. After that, we then scraped all of the years of data from the API and began getting individual papers from each of those years.

Paper's Characteristics:
 - id > used as a unique identifier to differentiate papers
 - Name > Relevant, useful, exactly one per paper.
 - Journal > Relevant, connects to another pillar, only one string per paper using the unique id of the journal
 - Journal Name > Readable version of the journal it's contained in
 - Authors > Relevant, useful. Only one string per paper
 - Date > Relevant, connects to another pillar. One field.
 - Date id > the id of the year that it connects too
 - Abstract > Extremely relevant, single string.

Journal's Characteristics:
 - id > used as a unique identifier to differentiate journals
 - Name > Relevant, identifier, only one
 - Number of Publications > Relevant, gives an indication of size
 - Most Popular Subject > Relevant, gives an indication of what the Journal is all about
 - Most Popular Year > Connects to another pillar, changes w/ time. gives an indication of when a journal is/was active
 - Most Popular Year count > Shows how active the journal was in that year
 - Latest Year > Connects to another pillar. gives indication of when the journal was last active
 - Latest Year count > Shows how active the journal was in its later year

Year's Characteristics:
 - id > used as a unique identifier to differentiate years
 - Year > The actual year
 - Number of Publications > Relevant, shows overall activity over time
 - Most Popular Subject > Shows trends over time.
 - Most Popular Country > Shows the trends of publishing countries over time
 - Top Journal > Connects to another pillar
 - Top Journal Count > Shows how much that journal published within this year

## Web Design
For front end design, we first decided on the general theme of our website which we agreed that we wanted to keep simplistic and clean. Browsing through Bootstrap, we looked at a theme called Yeti which looked very aesthetically pleasing to the user. First we decided to make a header file which was separated from all other pages in order to minimize the number of changes that would be required. If a change is needed in the header, instead of changing all the other pages, we could only change the one file which would be placed into all the other files. We decided to have the standard header which contained a home page link in the far left and other options to take you to the pillar pages. The pillars are ordered from papers, journals, year which seems to be the most logical order that a site like this would use to browse these options from a broad range to a narrow range. The splash page was created using the jumbo-tron code from yeti theme of bootstrap, attempting to summarize the purpose of the site in minimum amount of words. It offers the goal of the site and the different tools that the papers can be sorted in; by paper, journal published, or year published. Giving the user an overview of the site as well as how each pillar is organized. Besides the header giving the quick links at all times, the main splash page will also give a more detailed listing of what you can expect by browsing through each of the pillars. The single word descriptions in the header will be far more comprehensive with these descriptions that will be first seen on opening the front page, allowing for the user to peruse the site with ease. Each individual pillar was decided to have an ID number displayed and relatable information that the user would find interesting regarding every entry. We attempted to maximize the important information while still keeping the design aspect clean with minimal number of columns to make sure that the page doesn’t seem crowded with information. It was difficult to give numerous facets of information about each pillar without creating a separate column or field for each one, we decided to combine information such as the name of a journal with the number of publications that it has produced to efficiently merge pertinent information together. This middle ground has allow for us to give the user multiple aspects of each pillar while not overloading them with selections and crowded webspace.
