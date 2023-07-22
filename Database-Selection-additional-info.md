In consulting with a subject matter expert, he suggested I find the answers to the questions below to answer the question of what database(s) we should use for GRFT application:

1. In what circumstances is a document db better than a relational db?
   - Data is stored as documents. They offer a flexible schema and high performance
1. In what circumstances is a relational db better than a document db?
   - Data is stored in tables with rows and columns, allowing for creation of complex queries and data relationships. This eliminates data redundancy and improves data integrity. Robust querying mechanism and data validation, however they have a steeper learning curve and require more expertise to use effectively.
1. What time commitment is required to setup each of these dbs? 
   - Relational databases take more time as you have to set up rigid tables with predefined relationships, while document databases can have more flexible structures
1. Is that time commitment going to out-weight the benefit received from using that db type? 
   - With the current goal of pushing out a MVP, probably not
1. How easy is it to change the schema of the db once it is stood up? 
   - Document db is difficult, but relational is extremely challenging
1. Can you change the schema once the db is stood up (or will you have to migrate data, nuke the db, and rebuild the db with the new schema)? 
   - Relational you have to nuke, document you can change
1. What is normalization and why is it important to your db? 
   - The process of organizing data in a database. Creating tables, establishing relationships between those tables to eliminate redundancy and inconsistent dependency
1. (subjective) What database will be able to retrieve the data needed in the most efficient manner? Why do you think this? 
   - Document, because it typically only has to find one or a few documents, while relational has to go through a tree of relationships to get the info needed
1. Can a document db be used as a relational db? 
   - To some extent, you can still define schema and relationships, but relationships are not as performant as in relational, as well as typically not supporting complex joins across several collections. Many of the benefits of a relational database are extremely inefficient to use on a document, potentially even prohibitively so.

I’ve come to the conclusion that a document based database is most suited for our project. I know there’s been some talk of SQL and a relational database, but speaking with a subject matter expert who works with SQL daily makes me think that’s not a great idea for us. For one, document databases for our purposes will actually be faster, especially when pulling individual documents up to display on our website, like search results and movie information. Two, it’s actually more secure and less vulnerable to things like table injections (Bobby Tables anyone?). Three, they are much easier to set up, and more flexible with changing schema down the road if we have to. Relational databases have to have all the fields and relationships strictly defined when standing up the database - and if we have to change it down the road, we pretty much have to nuke the whole database and rebuild it again. And four, working with it is much slower and more difficult than working with something like MongoDB - you have to be much more explicit and less declarative, and what could be one or two lines in MongoDB turns into dozens of lines of code for SQL queries.

The above helps me conclude that a document based database is most appropriate for our application. Taking a look at the most popular databases, 4 of the top 5 are sql first applications, and the 5th is MongoDB. Being that that is the most familiar to our devs, and it is proven to be easy to work with, secure and scalable, I recommend mongoDB as the database we should use for our application. 

The other question is of using multiple databases for our application. I have searched for the benefit of using multiple databases, and haven’t found a convincing argument for using multiple. For our project, the scale (at time of writing) will be such that a single mongoDB database will be sufficient for our data types. Anecdotally I’ve heard that multiple databases can be more secure, but with the way MongoDB works, they actually do not recommend that as a security measure. We could do additional encryption for added security on a single database for user info, but David pointed out that’s expensive, and probably not needed over the built-in security provided by MongoDB.
