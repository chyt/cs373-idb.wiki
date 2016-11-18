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

When you select the year it will bring you to a info page about the specific year. You will see two panels which one titled year and the other papers. The information below the Year title will be the Top Subject,Top Country,Top Journal, Number of papers for that journal and Total Papers. The top journal will be a hyperlink which will link you to that journal information page. The papers panel below is a scrollable table that shows the titles of numerous papers that was published for that year. All of those papers are also click-able and will take you to their specified info page.
When a paper is selected from the paper's table it will take you to the info page for that paper. This page also has two panels of information as well. The top panel titled the name of the paper will have the information Authors,
Journal, and Year Published. The Journal and Year Published field will both lead to their respective information page. The bottom panel contains the abstract since some of the abstracts for papers can be very long though no every paper has them. This is also scrollable if it is required.
When a journal link is clicked it will take you to a journal info page. To keep the formats the same this page also has two panels of information. The information told in the journal panels is Top Subject, Most Active Year and Total Number of Papers,Latest Year and Total Papers and Total Papers for the journal. Just like the previous pages the years are click-able and will take you to the info page for it. The papers panel just below contains papers for the journal and are linkable as usual.
The Title page was updated to contain a background image of some papers since our previous design was to simplistic and white even though we are using a them called yeti. The about page was also updated to make it less white and more pleasant to the eye by changing the color scheme a bit, adding icons from font awesome and altering some of the fonts. Our photos in about page were also moved around to increase symmetry and made smaller since they were much larger compared to the other objects on the page and we wanted them to fit in a bit more. 

##Creating the API

In order to connect our front-end to our database, it was necessary to, in essence, turn a postgresql query into a python function. By pushing any interaction with the database into python, the only additional dependency the front-end website needs is a python interpreter. In planning, the task required the following things. First, a python module that is capable of connecting to and sending commands to our database. Second, we neded some sort of look-up to see what specific postgresql requests would look like. With this we could get an idea of what command to send to get what information. Third, we needed to determine what calls to the api our front-end would actually make. In other words, we needed design specifications. In practice, things actually became simpler.

As far as finding our python module goes, we thankfully had a good candidate already specified! We looked at requests, as included in Flask, and at a module called psygcog2, which had a very convenient implementation. However, neither were particularily great and we were glad to be making the change to sqlalchemy. sqlalchemy handles dealing with a database in a very, very convenient way. It makes the whole process object oriented. Executing commands are simplified method calls on a connection. Getting data is very literally getting objects, as understood by python. Having this module at our fingers made things much, much easier. The bulk of the work and complication in creating an API was with connecting to, sending commands to, and retreiving from a postgresql database dynamically and from within python.

On to the second, a look-up to get the correct commands to get the data that we want from our database. Once again this turned out simpler in practice than theory. With sqlalchmey giving us an easier python interface with our database, a 'correct command' is one as interpreted by sqlalchemy, and not postgresql. Since sqlalchemy takes such an object oriented approach, commands turned into method calls, and complicated rules turned into simple documentation.

Finally, we needed to establish what calls our front-end would want to be available. Really, those were obvious, and we needed to decide how to factor the code. The calls that needed to be available were: getPaper, getJournal, getYear, and a getTable variant on all of those. To begin, we were arrogant, and tried to stick it all into a single method call. We called it 'pull.' You specified the category, an optional key, and an optional (default 1) number of entries to return. However, as we began to learn about sqlalchemy, this solution seemed less and less appealing. To start, different calls are needed to get one, multiple, or all items from a table. Then, with sqlalchemy a result is returned as an object of the type specified in the database. This means getPaper needs to expect and handle a paper object, and getJournal needs to handle a journal. Different calls required much more different code than we initially expected, and squishing it all into one method turned from clever factoring to poor design.

An interesting, additional challenge came about working with sqlalchemy. As it turns out, unlike most other modules, sqlalchemy returns queries in a way that cannot be easily interpreted as a JSON. Our front-end needed a JSON. What's more, already present json-creating methods would not function with these custom created objects. We needed to write our own. To make things even more complicated, these Objects, as defined in python script, had no fields. (But they definitely do!) The trick, then was to figure out where those fields were located, rip the data from the returned object, and stick that data into a dictionary, which we could then jsonify. 
As it turns out, we needed to map our database's concept of an object onto our python code's concept. The python code may have made it appear there were no fields in our Paper, Journal, and Year objects, but that's because the fields were established elsewhere. After mapping, converting one of these objects into a json became as simple as sequentially typing each field.
For example: {"title":<title>,"year":<year>)
Now, this wasn't so simple for tables, as we needed to get more than a dictionary of one entry, but a dictionary of a single element whos value was a list of dictionaries of entries. What's more, sqlalchemy has its own concept of tables, and we would have to navigate that to get individual elements out. So the steps for a table became, rip the data from the table, convert every object, put dictionarified objects into a list, and then finally stick that list into a dictionary, with the key being the name of the table. Then, we could jsonify that. All in all what we ended up passing to jsonify was
{"tablename":[{<element one fields},{<element two fields>}]}
It doesn't look all THAT bad all written out, but reaching that point was non-trivial.

##Search API

###Introduction

We needed to implement the search API using SQLAlchemy, and have it be able to search our pillars and return relevant results. Furthermore, the requirements stated that if multiple search parameters were given, then we had to return the AND of those results first, followed by the OR. Doing this was a significant challenge for the third part of the project.

First of all, we decided to only search 2 out of our 3 pillars: Journals and Papers. We excluded years because it doesn't make sense to search for a year (you can just navigate to it directly). 

###Backend

The implementation was done in the backend using SQLAlchemy, where we used the `ilike` method in order to filter results and find partial matches for each of the search queries. Note that there is another method, `like`, which we could have used, but we decided to use `ilike` instead because it is case insensitive (we don't think it's good design to require that the users match case for the search). We first ran AND queries on our postgreSQL database, then OR queries. Additionally, it is important to note that when running OR queries, we explicitly exclude results that we already found using our AND queries, so that we can ensure that we are delivering unique search results.

Furthermore, we decided to restrict the number of results for each query to 15, to prevent potentially outputting our entire database on specific search queries.

###Frontend

On the frontend, we added a search box on the home page in order to connect to the search route in Flask. We used a similar design as the pillar table pages, except that we specified whether each result was a AND or OR result for papers and journals. As specified in the requirements, we also properly ordered the search results so that AND preceded OR.