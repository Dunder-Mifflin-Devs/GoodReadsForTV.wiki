# Architectural Decision Records

* This is where you will store your Architectural Decision Records. 
* This (these?) is a living document that will be changed frequently. 
* Decisions are never removed, but rather overwritten by later decisions that are also documented. 
* If you have come here to find information, you will find the latest version of the information you seek. 
* Eventually there will likely be multiple pages linking to the actual decisions with titles and everything, so we are not dealing with just a singular document.

## ADR1- Documenting ADRs properly:

* Context- Define the need for the decision
* Decision- Express what decision was made
* Consequences- Justify the reasoning behind why the decision that was made. Generally this will be the longest section as it will explain the benefits of THIS particular decision over other options. 
---
By not deleting previous decisions, we can reflect on overwritten decisions to figure out why those decisions were ill-advised, so we do not make the same mistake twice. Just understand that mistakes will be made, and that is perfectly fine.


## ADR2- Documenting ADRs properly CURRENT:

### Context: 

*Documentation needs to be written in a way that will allow for easy searching and finding the CURRENT decision and managing our changes in a way that is scalable.

### Decision:

* Context- Define the need for the decision
* Decision- Express what decision was made
* Consequences- Justify the reasoning behind why the decision that was made. Generally this will be the longest section as it will explain the benefits of THIS particular decision over other options. 
* The naming convention for ADRs shall be `ADR[number sequential to previous number ADR]- Topic for ADR [current for this topic ? 'CURRENT' : '']`
* example: `ADR2- Documenting ADRs properly CURRENT`

### Consequence: 
* By not deleting previous decisions, we can reflect on overwritten decisions to figure out why those decisions were ill-advised, so we do not make the same mistake twice. Just understand that mistakes will be made, and that is perfectly fine.

# Architectural Decision Records

* This is where you will store your Architectural Decision Records. 
* This (these?) is a living document that will be changed frequently. 
* Decisions are never removed, but rather overwritten by later decisions that are also documented. 
* If you have come here to find information, you will find the latest version of the information you seek. 
* Eventually there will likely be multiple pages linking to the actual decisions with titles and everything, so we are not dealing with just a singular document.

## ADR3 - Shows Routing CURRENT:

### Context

In order to interface with a third-party API to display information about shows, including title, episode, and images, I have researched how both GoodReads and IMDB have provided their routing. ChatGPT was a shortcut to finding the information for these very early choices. The intention was to propose the routing for displaying the data retrieved from our third-party API, which has yet to be determined. 

However, there are elements of this proposed routing structure that correspond to data that must be fetched from our own servers, namely, ratings and reviews, and consequently, trending. As a result, this ADR strays into the user-data-routing story [GRFTBE-9](https://dundermifflindevs.atlassian.net/browse/GRFTBE-9)

The story prompting the research into show routing: [GRFTBE-5](https://dundermifflindevs.atlassian.net/browse/GRFTBE-5)

### Decision

#### Search:
**/search/index** --> Search for TV shows and episodes by title, keyword, genre, etc.    
**/title/{show_id}** --> Get informational page for a show by show ID.    
**/title/{show_id}/{episode_id}** --> Get page for an episode by episode ID.    

##### Get Ratings and Reviews:
**/title/{show_id}/ratings** --> Get show ratings by show ID.    
**/title/{show_id}/{episode_id}/ratings** --> Get episode ratings by episode ID.   
**/title/{show_id}/reviews** --> Get collected user reviews by show ID.    
**/title/{show_id}/{episode_id}/reviews** --> Get episode reviews by episode ID.   

##### Get Property Imagery:
**/title/{show_id}/images** --> Get still imagery by show ID.    
**/title/{show_id}/{episode_id}/images** --> Get still imagery by episode ID.    

##### Get Trending:
**/trending/{trending_name}** --> Get the top-rated shows based on different types of charts, such as Top TV Horror or Emmy-Winning Dramas, etc.     
**/trending/{show_id}/{trending_name}** --> Get the hottest episodes of a specific show by show ID.   

---
### Consequences
By emulating IMDB's routing structure, I feel as if our product will most likely mirror the schema of the API we choose to incorporate for internally retrieving show information. Most of these routes are specific to displaying the data that we fetch from the third-party API. As such, these currently are considered client-facing routes, and the routes are semantically appropriate for displaying the data regarding titles.

However, it seemed appropriate to combine this information with proposed routes for displaying the results of fetches from our own database that interleave ratings and reviews and charts atop the properties as pulled from the third-party. This could suggest the need to build a table/collection in our own database that builds or cross-references the show/episode IDs with the third-party API. Once we have concluded which shows API we will be using, we will need to examine this additional question. 

Moreover, the routes proposed in this ADR do not treat the topic of the routes required to retrieve the data itself from the API. That matter must be treated as a separate topic, and can only be answered once we have concluded our decision for which third-party API we are using, because those routes must be built upon the architecture thereof. See [GRFTBE-3](https://dundermifflindevs.atlassian.net/browse/GRFTBE-3) for that decision.

It should be stressed that the routes for managing user-generated data are also not discussed in this ADR. For the proposed routing for managing data created by users, see [GRFTBE-9](https://dundermifflindevs.atlassian.net/browse/GRFTBE-9). As other team members may find it useful to review my own research, I have provided it below.

#### Results of ChatGPT Research:

##### API routing for GoodReads:

###### Search:    
/search/index.xml - Search for books based on various parameters such as title, author, ISBN, etc.
/book/show/{book_id}.xml - Retrieve detailed information about a specific book by its Goodreads book ID.
User-related:

/user/show/{user_id}.xml - Get information about a user by their Goodreads user ID.
/user/show/{user_id}.xml?key={api_key} - Get information about a user by their Goodreads user ID, including their shelves, reviews, etc.   

###### Reviews and Ratings:
/review/show_by_user_and_book.xml - Retrieve a user's review of a specific book.
/review/show/{review_id}.xml - Retrieve a specific review by its ID.
/review_counts.json - Get the review statistics (average rating, number of ratings) for a specific book or a list of books.

###### Shelves:
/shelf/list.xml - Get a list of shelves for a user.
/review/list.xml - Get a user's reviews, optionally filtered by shelves.   

###### Series Information:
/series/{series_id}.xml - Retrieve information about a book series using its Goodreads series ID.    

###### Author Information:
/author/show/{author_id}.xml - Get information about an author using their Goodreads author ID.

_______

##### API routing for IMDB:
###### Search:
/find - Search for movies, TV shows, episodes, and more based on various parameters such as title, keywords, genres, etc.   
/title/{movie_id} - Retrieve detailed information about a specific movie by its IMDb ID.   
/find - Search for people (actors, directors, etc.) based on various parameters such as name, profession, etc.   
/name/{person_id} - Retrieve detailed information about a specific person by their IMDb ID.   

###### Ratings and Reviews:    

/title/{movie_id}/ratings - Get the ratings distribution for a specific movie by its IMDb ID.    
/title/{movie_id}/reviews - Retrieve user reviews for a specific movie by its IMDb ID.   

###### Filmography:   

/name/{person_id}/filmography - Get the filmography of a person by their IMDb ID, including movies, TV shows, and episodes they were involved in.    

###### Charts and Rankings:   

/chart/{chart_name} - Get the current top-rated movies or TV shows based on different charts (e.g., Top Rated Movies, Top Rated TV Shows).
Images and Posters:    

/title/{movie_id}/images - Retrieve images (posters, stills, etc.) associated with a specific movie by its IMDb ID.




