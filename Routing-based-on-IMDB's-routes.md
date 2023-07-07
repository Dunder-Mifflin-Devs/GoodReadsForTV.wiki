# Continuation of ADR3

However, it seemed appropriate to combine this information with proposed routes for displaying the results of fetches from our own database that interleave ratings and reviews and charts atop the properties as pulled from the third-party. This could suggest the need to build a table/collection in our own database that builds or cross-references the show/episode IDs with the third-party API. Once we have concluded which shows API we will be using, we will need to examine this additional question. 

Moreover, the routes proposed in this ADR do not treat the topic of the routes required to retrieve the data itself from the API. That matter must be treated as a separate topic, and can only be answered once we have concluded our decision for which third-party API we are using, because those routes must be built upon the architecture thereof. See [GRFTBE-3](https://dundermifflindevs.atlassian.net/browse/GRFTBE-3) for that decision.

It should be stressed that the routes for managing user-generated data are also not discussed in this ADR. For the proposed routing for managing data created by users, see [GRFTBE-9](https://dundermifflindevs.atlassian.net/browse/GRFTBE-9). As other team members may find it useful to review my own research, I have provided it below.

Results of ChatGPT Research:

## API routing for GoodReads:

Search:    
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




