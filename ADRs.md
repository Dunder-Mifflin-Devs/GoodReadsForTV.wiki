# Architectural Decision Records

* This is where you will store your Architectural Decision Records. 
* This (these?) is a living document that will be changed frequently. 
* Decisions are never removed, but rather overwritten by later decisions that are also documented. 
* If you have come here to find information, you will find the latest version of the information you seek. 
* Eventually there will likely be multiple pages linking to the actual decisions with titles and everything, so we are not dealing with just a singular document.

## ~~ADR1- Documenting ADRs properly~~:

* **Context**- Define the need for the decision
* **Decision**- Express what decision was made
* **Consequences**- Justify the reasoning behind why the decision that was made. Generally this will be the longest section as it will explain the benefits of THIS particular decision over other options. 

By not deleting previous decisions, we can reflect on overwritten decisions to figure out why those decisions were ill-advised, so we do not make the same mistake twice. Just understand that mistakes will be made, and that is perfectly fine.


## ADR2- Documenting ADRs properly CURRENT:

**Context**: 

* Documentation needs to be written in a way that will allow for easy searching and finding the CURRENT decision and managing our changes in a way that is scalable.

**Decision**:

* Context- Define the need for the decision
* Decision- Express what decision was made
* Consequences- Justify the reasoning behind why the decision that was made. Generally this will be the longest section as it will explain the benefits of THIS particular decision over other options. 
* The naming convention for ADRs shall be `ADR[number sequential to previous number ADR]- Topic for ADR [current for this topic ? 'CURRENT' : '']`
* example: `ADR2- Documenting ADRs properly CURRENT`

**Consequence**: 

* By not deleting previous decisions, we can reflect on overwritten decisions to figure out why those decisions were ill-advised, so we do not make the same mistake twice. Just understand that mistakes will be made, and that is perfectly fine.

## ADR3- Shows Routing CURRENT:

**Context**

In order to interface with a third-party API to display information about shows, including title, episode, and images, I have researched how both GoodReads and IMDB have provided their routing. ChatGPT was a shortcut to finding the information for these very early choices. The intention was to propose the routing for displaying the data retrieved from our third-party API, which has yet to be determined. 

However, there are elements of this proposed routing structure that correspond to data that must be fetched from our own servers, namely, ratings and reviews, and consequently, trending. As a result, this ADR strays into the user-data-routing story [GRFTBE-9](https://dundermifflindevs.atlassian.net/browse/GRFTBE-9)

The story prompting the research into show routing: [GRFTBE-5](https://dundermifflindevs.atlassian.net/browse/GRFTBE-5)

**Decision**

Search:
**/search/index** --> Search for TV shows and episodes by title, keyword, genre, etc.    
**/title/{show_id}** --> Get informational page for a show by show ID.    
**/title/{show_id}/{episode_id}** --> Get page for an episode by episode ID.    

Get Ratings and Reviews:
**/title/{show_id}/ratings** --> Get show ratings by show ID.    
**/title/{show_id}/{episode_id}/ratings** --> Get episode ratings by episode ID.   
**/title/{show_id}/reviews** --> Get collected user reviews by show ID.    
**/title/{show_id}/{episode_id}/reviews** --> Get episode reviews by episode ID.   
Get Property Imagery:
**/title/{show_id}/images** --> Get still imagery by show ID.    
**/title/{show_id}/{episode_id}/images** --> Get still imagery by episode ID.    
Get Trending:
**/trending/{trending_name}** --> Get the top-rated shows based on different types of charts, such as Top TV Horror or Emmy-Winning Dramas, etc.     
**/trending/{show_id}/{trending_name}** --> Get the hottest episodes of a specific show by show ID.   

**Consequences**

By emulating IMDB's routing structure, I feel as if our product will most likely mirror the schema of the API we choose to incorporate for internally retrieving show information. Most of these routes are specific to displaying the data that we fetch from the third-party API. As such, these currently are considered client-facing routes, and the routes are semantically appropriate for displaying the data regarding titles.

[For further information](https://github.com/Dunder-Mifflin-Devs/GoodReadsForTV/wiki/Routing-based-on-IMDB's-routes)

## ADR4- Front End Wire frame CURRENT:
**Context**: 

Front end created Wire Frame for all pages for MVP in Figma.Located at https://www.figma.com/file/wHzw3jCss1HOq2kDurYruw/GoodReadsforTV-Wireframe?type=whiteboard&node-id=0-1

**Decision**:

-We collaborated and created all pages, modals, links etc. that are needed and put them in the wire frame.
-Decided on a colour scheme and kept consistent through wire frame
* Context- 
-We created similar look for home page, search results, move details etc. to keep a uniform continuity.
-Modals will be used so we have less pages to create and they are super duper cool.

* Consequences-
-Keeping with a simple design similar to good reads but not a direct copy will allow users to be able to navigate the site with known modern web conventions like the nav bar being in the same place etc.



## ADR5- User Routing CURRENT:

**Context**:

In order to organize our routes to facilitate clear user management, I have researched examples of routing for popular websites and found a boilerplate to use for our app. The intention is to provide an easy to use framework for our project moving forward. Also see Shows Routing ADR (ADR3 at time of writing)

**Decision**:

User registration and login:  
**GET /user/signup** --> Get new user account.  
**GET /user/login** --> Get login page.  
**POST /user/signup** --> Create a new user account.  
**POST /user/login** --> Authenticate user and log in  

Profile:  
**GET /user/** --> Get current user info.  
**GET /user/{user_id}** --> Get selected user info.  
**POST /user/logout** --> Authenticate user and log out  
**DELETE /user/delete** --> Delete current user.  

Settings:  
**POST /user/settings** --> Update user settings.  
**POST /user/password** --> Update user password.  

User advanced password management (resetting and forgotten):  
**GET /user/forgot** --> Get forgot password page  
**GET /user/reset** --> Get reset password page  
**POST /user/forgot** --> create random token, then send user an email with reset link  
**POST /user/reset** --> Get forgot password page  

User acc verification:  
**GET /user/verify** --> Get verify email page  
**GET /user/verify/{token}** --> Get verify email page  

**Consequences**:

Useing a popular boilerplate for user routes ensures a clear pattern that is self documenting and allows for easy expansion. 

research links:  
This boilerplate served as an example of many routes (in app.js): https://github.com/sahat/hackathon-starter/tree/master  
As well as our familiar binary upload boom (routes folder): https://github.com/100devs/binary-upload-boom/tree/main

## ADR6- Required Pages for MVP CURRENT:

**Context**: 

In the development of the GoodReadsForTV app, it is necessary to identify the required pages for the Minimum Viable Product (MVP). These pages will serve as the foundation for the app's functionality and user experience. By defining the required pages, we can proceed with creating wireframes and designing the layout for each page.

**Decision**:

After careful consideration, the following required pages have been identified for the MVP of the GoodReadsForTV app:

* Home Page: This page will serve as the landing page for the app, providing an overview of featured movies and categories. Users will be able to navigate to other sections of the app from here.

* Profile Page (Only Available after Log In): This page will allow users to view and manage their personal information, preferences, and past activities. It will only be accessible to users who have logged into their accounts.

* Movie Detail Page: This page will display detailed information about a specific movie, including its synopsis, ratings, cast and crew, and related recommendations.

* Category Page & Search Result Page (Combined): This page will serve as both the category page and the search result page. Users will be able to browse movies based on categories or perform searches to find specific movies. The page will display a list of movies matching the selected category or search query.

**Consequence**: 

* The decision to include these required pages for the MVP allows us to move forward with the development process. With a clear understanding of the pages we need, we can now proceed to create wireframes and design the layout for each page. By establishing these core pages, we can focus on implementing their functionality and creating an engaging user experience for the GoodReadsForTV app.

## ADR7- Horizontal vs Vertical Coding Pattern CURRENT:

**Context**: 

In order for the team to work efficiently and in an organized manner, we need to decide on a coding pattern that will be best for the team. I have researched the advantages and disadvantages of a horizontal coding pattern vs a vertical coding pattern, along with examples of each coding pattern to come to a decision.

**Decision**:

I have determined a vertical coding pattern would be the best fit for our project and team.

**Consequences**:

A horizontal coding pattern organizes code by features and functionalities, while a vertical pattern organizes code by layers or components such as a UI layer, business logic layer, and data layer. Since our two teams consist of a frontend team and a backend team, I believe a vertical coding pattern fits best. 

The vertical coding pattern encourages separation of concerns, allowing the frontend team to work separately on the UI layer (views), while the backend team can work separately on the business logic (controllers) and data layers (models). This allows for parallel development while each team can focus on their respective components resulting in better efficiency, unlike in a horizontal pattern where each developer may need to have a deeper understanding of both sides of a component, or teams would need to keep very close and tight communication with each other.

A vertical coding pattern also allows for code reusability. Backend features or APIs can be used by multiple frontend components, resulting in less repetition and redundancy in the codebase.

However, there are a few disadvantages to the vertical coding pattern. For larger projects, the codebase can be difficult to maintain and understand since all the code is in one place. Also, there would be less scalability, as adding new features can affect existing code. While these cons are a valid concern, I believe the pros to using a vertical coding pattern outweigh the cons, especially for a project and development team of our size.

## ADR8- Naming convention- github branches CURRENT:

**Context**: 
We need to use a naming convention for our Github branches

**Decision**:

Naming will be as follows: 
* Start with the full story number (e.g. GFRTFE-12, GFRTBE-12)
* Follow with a valid short description of what the branch is modifying (e.g. Adding-Tailwind-to-Project)
* End result should look something like- `GFRTFE-12-Adding-Tailwind-to-Project`

**Consequences**:
In order to ensure finding what branches are related to what stories, we need to name out branches in a way that utilizes a naming convention.

## ADR9- Monolith vs Micro Service development style CURRENT:

**Context**: 

It is important to decide on a development approach to ensure we have the best development characteristics we've agreed to be most important such as scalability, efficiency and modularity.

**Decision**:

After consideration, we should go for a microservice approach. Due the modular nature of the approach it will be easier to designate tasks. Plus, if my thoughts be correct, this application has potential to be a large user base and be feature rich in comparison to our MVP so scalability would be the optimal goal. Also modularity would match with the principal of abstraction, where we can work on individual things without being to detrimental to other parts of the project.

**Consequences**:

By using a micro service framework we will be building an application onto which we can bolt new feature without having to make massive changes to the primary code. This will make coding more efficient and allow us to scale the application quickly as needed.

[Further information](https://github.com/Dunder-Mifflin-Devs/GoodReadsForTV/wiki/Micro-service-Pros-&-Cons)

_____

## ADR10- Modal Usage 

* **Context**- 

We will be using modals for focusing users attention to crucial pieces of information and needed prompt inputs. We needed to choose using a new html tag Dialog vs traditional modal usage. Also looking for a react framework for modals.

* **Decision**- 

We will use traditional way of creating modals in react and tailwind. There will not be any react framework or component library used.

* **Consequences**- 

As there is a lot more documentation, examples and being  the standard for a long time, we will not be using dialog HTML element. No use in re-creating the wheel in this project.
As for a react component library this is not needed because we can create a react component with tailwind in a few easy setup steps to handle modals, forms, videos etc. We can style is ourselves with Tailwind and not need to worry about any issues with a third party component libraries.

## ADR11- Database selection 

**Context**:

We need to decide on a database structure to provide a place to store our application’s data. Which database we choose can influence ease of use, scalability and performance of our application.

**Decision**:

We will use a single instance of MongoDB for our database. 

**Consequences**:

Other formats add needless complexity for minimal gain, and would slow down our development process. MongoDB is most familiar to most of our devs, and remains one of the most popular database systems in the world. It is proven to be easy to work with, secure and scalable, and will make our application stronger for its inclusion.

[Further information](https://github.com/Dunder-Mifflin-Devs/GoodReadsForTV/wiki/Database-Selection-additional-info
)

## ADR12 -Front-End Testing Suite

**Context**: 

In building our app, testing is a critical aspect to ensure the reliability and stability of our React components. Without a proper testing suite, it becomes challenging to validate the correctness of our code and identify potential issues or bugs. Hence, we need a robust testing framework that seamlessly integrates with React and provides a wide range of features to streamline our testing process.

**Decision**:

After careful consideration and evaluation of various testing suites available for React, we have decided to use Jest in combination with React Testing Library as our preferred testing suite.

**Consequence**:

There are several reasons why Jest with React Testing Library is the best testing suite for React:

* Jest is a natural fit for testing React applications because it is well-maintained and actively updated by the React team, ensuring compatibility and optimal performance with React. React Testing Library is also designed specifically for testing React components, making the two libraries work seamlessly together.

* Jest's simple setup and configuration, combined with the intuitive nature of React Testing Library, make it beginner-friendly. Our team can quickly get started with testing without spending excessive time on setup.

* React Testing Library encourages testing from a user's perspective, focusing on how the components are used and interacted with by users. This approach leads to more meaningful tests that reflect real-world scenarios.

By combining Jest with React Testing Library, we gain the advantages of both a powerful testing framework and a user-centric approach, allowing us to thoroughly test our components while maintaining test readability and efficiency.

## ADR13 - Back End & Front End Meeting

* **Context**- 
Need for touching base with both teams to check status and figure out status and align teams. 

* **Decision**- 
BE confirmed that they will be building an API that we can call on the FE to retrieve all data. This API can be it's own thing in the future which others can use. For now it will be limited to our project. MongoDB will be used as the database. User Schema is almost done and Movie schema is being worked on. BE is about 2 sprints out from coding due to the up front ADR type work. Both teams decided on separating the FE site and the BE API into two different locations, this way we can flesh out the API for other uses down the road. 

* **Consequences**- FE was updated and we can now have a better idea of what to put in as placeholders etc. Communicated this information team and how they can communicate questions by just posting them in the #dunder mifflin chat

## ADR14 - Back-End Testing Suite

* **Context**- 
For back-end development three major areas of testing are: 
       * Unit testing- Testing individual units or components of the backend code in isolation to ensure they function correctly.
       * Integration Testing- Verifying that different backend modules and services work together correctly.
       * API testing- Ensure that API endpoints respond appropriately to different requests and handle errors gracefully.

WE aspire to 100% coverage.

* **Decision**- 
For the Unit testing, Jest will be used. 

For both Integration testing and API testing postman will be used. Postman provides a user-friendly graphical interface, making it easy for testers and developers to create and run API tests without extensive coding knowledge. It supports various request types (GET, POST, PUT, DELETE, etc.) and allows us to set custom headers, parameters, and body data for flexible testing scenarios. Postman offers built-in test assertions, enabling us to verify the response data, status codes, and headers, ensuring the correctness of our APIs.

* **Consequences**- 

Jest provides a simple and intuitive syntax for writing test cases, making it easier for developers to write and maintain tests. It has excellent support for asynchronous code, which is essential for testing asynchronous backend operations. Jest offers built-in code coverage reports, helping us monitor our test coverage and identify areas that require more testing. But most of us are unfamiliar with it's usage and implementation so there will be a bit of a learning curve.
 
Postman provides a user-friendly graphical interface, making it easy for testers and developers to create and run API tests without extensive coding knowledge. It supports various request types (GET, POST, PUT, DELETE, etc.) and allows us to set custom headers, parameters, and body data for flexible testing scenarios. Postman offers built-in test assertions, enabling us to verify the response data, status codes, and headers, ensuring the correctness of our APIs. We are all familiar, at least surface level, with the usage of Postman so the learning might not be as steep but for maybe the more complex use cases.

For the future, Stress testing will be vital as the site grows. For that I propose Locust, an open source python based scripting approach that allows users to define custom scenarios and user behaviors to better mimic real world traffic.

## ADR15 - Backend API choice:

* **Context**- An API for a database of shows containing easily accessible info that is cost-effective and complete with MPAA ratings, images, and show times.

* **Decision**- After considering and testing TVMaze, OMDB, TMDB, and TraktAPI I have chosen OMDB. 

* **Consequences**- I decided on it because of its ease of use, completeness of information, inclusion of both TV and movies, cost, and inclusion of MPAA ratings. While TVMaze had a more complete set of data, the team decided that MPAA ratings are important to include and having a single access API will make the workflow easier. It notably does not include show times. But the other info included ranked higher. And while TVMaze had a more complete data set, no MPAA ratings disqualifies it for now.

[API comparisons](https://inky-clove-3a9.notion.site/5a77ae62f965408fb991ba969baab148?v=a322dde1824947bebca14f0714f28218)

## ADR16- Authentication and authorization method CURRENT

**Context**:

We need to decide on a model for authentication and authorization to make our application secure, and protect our user’s data.

**Decision**:

We will use Passport with both a local strategy for a plain username and password, as well as Google OAuth 2.0. 

**Consequences**:

Other authentication and authorization models exist, but Passport remains the best use case for our application. Many popular alternatives today are third party services instead of libraries that we can run on our server. While they often boast a generous free tier, eventually they scale up to becoming a paid service, which is something we want to avoid for our application. Of the alternatives that are a library, passport remains the most popular in use with our tech stack.

Using a library and building the authentication and authorization logic within our application helps us build experience and understanding. Using both a local strategy as well as Google OAuth 2.0 lets us get the benefits of both building the back end logic ourselves, as well as allowing our users the ease of use of using a google account. 

## ADR17 - Formatting Module CURRENT

**Context**:

* Enforcing a format guide would make working together as a group easier because everyone would follow the same coding styles.

**Decision**:

* Prettier is a great, light-weight code formatter. In addition, a custom config was included to help mimic AirBnB's style guide.
* To use Prettier, install the addon in VSCode and press `shift` + `alt` + `f`.

**Consequence**:

* We decided to explore using Prettier and/or ESLint as possible solutions.
* After installing both, I found that Prettier is lighter weight and easier to use. It focuses more on smaller syntax changes, such as double quotes vs single quotes.
* On the other hand, ESLint is a more opinionated formatter that enforces best practices. For example, it'll throw an error if unused variables are declared or React PropTypes aren't utilized.
* Both can be customized. However, because it is more opinionated, I felt that ESLint would have taken too much time for everyone to configure and learn. It's a great tool, but out of the scope of this project.

## ~~ADR18 - User and User Profile Schemas in Mongoose/MongoDB~~

**Context**

In the context of developing a web application that requires user management and user profile functionality, we need to design the data schema to store user-related information in a MongoDB database. The application will be built using Node.js and utilize the Mongoose library for Object-Document Mapping (ODM) to interact with the MongoDB database. For further information, see issue [GRFTBE-11](https://dundermifflindevs.atlassian.net/browse/GRFTBE-11)

**Decision**

We will use two separate MongoDB schemas named "UserID" and "UserProfile" to store user data and user profile data, respectively.

*Modularity*: By separating user data and user profile data into different schemas, we ensure modularity and maintainability in the data structure. This allows us to extend and modify the user profile data independently of the core user data if requirements change. It will make it faster to login, as it will be fetching a smaller data set.

*Normalization*: Storing user profile data in a separate schema with references to the "UserID" schema via User_id (using mongoose.Schema.Types.ObjectId) adheres to the principles of database normalization. This avoids data duplication and reduces the risk of inconsistencies. 

*Relationships*: Using mongoose.Schema.Types.ObjectId allows us to establish relationships between user data and user profile data, making it easier to query and maintain related information. Relationship Entity Diagram available [here](https://drive.google.com/file/d/1sYVVNb0fI8_NvHI9CWs_w7Pz-g9z5Y40/view?usp=sharing) and Schema (formatted for Node/Mongoose) is [here](https://github.com/Dunder-Mifflin-Devs/GoodReadsForTV/wiki/Schemas).

The heavily notated ERD:
![ERD](https://github.com/Dunder-Mifflin-Devs/GoodReadsForTV/assets/76888383/c9f21529-1ef8-416f-8c11-ab1a17d3945f)

*Flexibility*: The schema design allows us to add or remove fields specific to user profile data without affecting the user data schema. This flexibility is crucial as user profiles may evolve over time.

*Data Integrity*: The use of required and type constraints in the schemas ensures that essential data fields are present and of the correct data type.

*Scalability*: The schema design, based on UUIDs for various entities such as "Genre," "Show," and "Movie," facilitates scalability, as UUIDs are unique across distributed systems.

**Consequences**


The chosen architectural decision of using separate "UserID" and "UserProfile" schemas in MongoDB provides a robust foundation for user management and user profile functionalities in our web application. This design ensures data consistency, flexibility, and scalability, allowing us to easily adapt to future changes and feature additions. Additionally, it promotes modularity and maintainability, enabling the development team to work efficiently on different aspects of the user-related data. However, it requires careful consideration when querying and updating data to maintain the integrity of relationships between the two schemas. Regular schema reviews and updates are essential to keep the data model aligned with the evolving requirements of the application.

## ADR-19 Microservices Needed - CURRENT

[GRFTBE-22](https://dundermifflindevs.atlassian.net/browse/GRFTBE-22)

**Context**

As we have determined we will be using microservices to build our app, we need to break it down into those specific services. 

**Decision**

### Controller Service:

- Provides a gateway for client applications to interact with the microservices.
- Handles API composition, authentication, and routing.

[Link to repo](https://github.com/Dunder-Mifflin-Devs/WaWController)


### Authentication and Authorization Service:

- Provides centralized authentication and authorization functionality for all microservices.
- Ensures secure access to various parts of the application.

[Link to repo](https://github.com/Dunder-Mifflin-Devs/WaWAuth)


### User Management Service:

- Handles user registration, authentication, and authorization.
- Manages user profiles, settings, and preferences.

[Link to repo](https://github.com/Dunder-Mifflin-Devs/WaWuserManagementService)


### Media Service:

- Manages the collection of TV shows that can be reached by our app. 
- Provides search and filtering capabilities for users to discover other media properties.


[Link to repo](https://github.com/Dunder-Mifflin-Devs/MediaService)


### Review and Rating Service:

- Enables users to leave reviews and ratings for media properties they've watched.
- Handles the calculation of overall ratings and aggregates user reviews.

[Link to repo](https://github.com/Dunder-Mifflin-Devs/ReviewRatingsService)


### Search and Discovery Service:

- Provides advanced search capabilities across the entire platform.
- Enables users to find shows, actors, producers, directors, genres, and other users.

[Link to repo](https://github.com/Dunder-Mifflin-Devs/WaWSearch)


### *Future iterations may include:*

### Recommendation Service:

- Analyzes user preferences, watch history, and reviews to provide personalized recommendations.
- Can use collaborative filtering or machine learning algorithms to suggest new media.
- Can use friends watched properties to provide recommendations.


### Watch Progress Service:

- Tracks users' watch progress for each TV show.
- Allows users to mark media as watched, watching, or want-to-watch.


### Social Network Service:

- Facilitates connections between users, allowing them to follow and interact with each other's watching activities.
- Provides features like commenting on reviews, sharing lists, and sending messages.


### Notifications Service:

- Sends notifications to users about new show releases, recommendations, comments, and other relevant activities.


### Messaging Service:

- Handles real-time messaging between users, allowing them to communicate directly.


### Analytics and Monitoring Service:

- Collects and analyzes user interaction data to gain insights into user behavior and app usage.
- Monitors the health and performance of the microservices.


### Content Management Service:

- Manages static content, blog posts, news, or other textual information.
Can be used for creating editorial content related to media.


**Consequences**
The services I have chosen should enable us to spin our MVP up very quickly, but also gives up room to break them up further.

## ADR20 - User, Profile, Series, Episodes and Reviews Schemas in Mongoose/MongoDB - CURRENT

**Context**

In order to build our application, we need a database structure. This ADR documents the schema for the User, Profile, Series, Episodes and Reviews as we are using them in Mongoose / MongoDB. For further context please see [ADR 18](https://github.com/Dunder-Mifflin-Devs/GoodReadsForTV/wiki/ADRs#adr18---user-and-user-profile-schemas-in-mongoosemongodb)

**Decision**

We will use two separate MongoDB schemas named "User" and "Profile" to store user data and user profile data, respectively. We will use a “Series” and “Episode” schema to store information on the media our app is based on, and a “Review” schema to link users to the media and collect their ratings and text reviews.

*Modularity*: By separating user data and user profile data into different schemas, we ensure modularity and maintainability in the data structure. This allows us to extend and modify the user profile data independently of the core user data if requirements change. It will make it faster to login, as it will be fetching a smaller data set.

*Normalization*: Storing user profile data in a separate schema with references to the "User" schema via User._id (using mongoose.Schema.Types.ObjectId) adheres to the principles of database normalization. This avoids data duplication and reduces the risk of inconsistencies. 

*Relationships*: Using mongoose.Schema.Types.ObjectId allows us to establish relationships between user data and user profile data, making it easier to query and maintain related information. Relationship Entity Diagram available [here](https://drive.google.com/file/d/1H8bT9C_YzoMXLujSi6zfB4RY8jNbicH2/view?usp=sharing) and Schema (formatted for Node/Mongoose) is [here](https://github.com/Dunder-Mifflin-Devs/GoodReadsForTV/wiki/Schemas).

*Flexibility*: The schema design allows us to add or remove fields specific to user profile data without affecting the user data schema. This flexibility is crucial as user profiles may evolve over time.

*Data Integrity*: The use of required and type constraints in the schemas ensures that essential data fields are present and of the correct data type.

*Scalability*: The schema design, based on UUIDs for various entities such as “User”, "Series," and "Episode," facilitates scalability, as UUIDs are unique across distributed systems.

**Consequences**


The chosen architectural decision of using separate "UserID" and "UserProfile" schemas in MongoDB provides a robust foundation for user management and user profile functionalities in our web application. This design ensures data consistency, flexibility, and scalability, allowing us to easily adapt to future changes and feature additions. Additionally, it promotes modularity and maintainability, enabling the development team to work efficiently on different aspects of the user-related data. However, it requires careful consideration when querying and updating data to maintain the integrity of relationships between the two schemas. Regular schema reviews and updates are essential to keep the data model aligned with the evolving requirements of the application.

# ADR21 - Rating and Review Design Decisions - CURRENT

## Context

This ADR is the culmination of multiple brainstorming and decision-making sessions related to the design of the Rating and Review (R&R) feature. The primary objective of this documentation is to establish a comprehensive guide that will serve as the cornerstone for shaping the flow and functionality of our services, as it plays a pivotal role in the overall project.

## Decision

After thorough deliberation, the following decisions have been reached:

1. **Backend Controller Integration**: The R&R service will be seamlessly integrated into the backend controller application. This strategic placement positions it in close proximity to the yet-to-be-defined Friends service and ensures smooth access to essential components such as user management, show data, API integration, and, in the future, the movies service.

2. **Rating Mechanism**: The chosen approach for rating aggregation will involve using whole numbers. These whole number ratings will aggregate into single decimal returns. This decision aligns with our visual style and simplifies user interactions, both on the front-end and back-end.

3. **IMDBid Utilization**: To enhance continuity and user-friendliness, we have opted to utilize IMDBids (IMDB identifiers) rather than our internal DBids (Database identifiers). This choice streamlines data management and promotes ease of use across various services.

## Consequences

The decisions outlined above carry significant consequences, as follows:

- **Integration with Other Services**: Placing the R&R service between the controller and other services has been necessitated by its extensive reliance on various components. Given its integral role, it is anticipated that this service will experience the highest volume of usage within our project.

- **Rating Format**: The adoption of whole number ratings is a deliberate choice to maintain a consistent visual style and simplify user interactions. This format will be user-friendly and intuitive, catering to both front-end and back-end needs.

In summary, these decisions have been made with careful consideration of their impact on the overall project. They provide a clear direction for the development and implementation of the Rating and Review feature, ensuring its seamless integration with other services and an optimal user experience.


![image](https://github.com/Dunder-Mifflin-Devs/GoodReadsForTV/assets/1313712/027e1f77-1a32-487c-9cb7-743d08f2a3ef)

# ADR22 - Choice of HTTP Request Library - CURRENT

## Context

We are developing a monolithic web application that includes a React frontend and a Node.js backend. The application's primary purpose is to interact with a TV show database, facilitating CRUD operations and user interactions. We need to decide on the HTTP request library to use for making requests between the frontend and the backend.

## Decision

After careful consideration and evaluation of available options, we have decided to use Axios as our HTTP request library for the following reasons:

1. Familiarity and Community Support: Axios is a widely-used and well-documented library for making HTTP requests in both React and Node.js. Many team members are already familiar with Axios, which reduces the learning curve and streamlines development.

2. Versatility and Consistency: Axios provides a consistent and straightforward API for sending requests and handling responses. This consistency simplifies development and maintenance across frontend and backend components.

3. Promise-Based: Axios is promise-based, which aligns well with modern JavaScript and async/await patterns. This makes it easy to handle asynchronous operations and manage complex workflows in our application.

4. Cross-Origin Requests: Axios handles cross-origin requests and CORS (Cross-Origin Resource Sharing) effectively, ensuring that our frontend can communicate securely with the backend, even when hosted on different domains.

5. Configuration and Customization: Axios offers extensive configuration options, allowing us to set default headers, timeouts, and other request parameters. This flexibility enables us to tailor requests to our specific needs.

## Alternatives Considered

While Axios is our chosen library, we considered the following alternatives:

Fetch API: We evaluated the native Fetch API, which is lightweight and built into modern browsers. However, we decided against it because it lacks some of the convenience and features provided by Axios.

Superagent: Superagent is another viable option with a simple API for HTTP requests. Although it offers features like query parameters and request timeouts, we believe Axios provides a more comprehensive and consistent solution for our needs.

## Consequences

By selecting Axios as our HTTP request library, we anticipate the following benefits:

Improved development efficiency due to the familiarity of the library among team members.
Enhanced maintainability and consistency in managing HTTP requests.
Reliable handling of cross-origin requests and robust customization options.
However, we acknowledge that Axios introduces a small dependency to our project, which we consider an acceptable trade-off for the advantages it offers.

In summary, this decision has been made with careful consideration of its impact on the overall project. It provides a clear rationale for the decision and serves as a reference for team members and contributors involved in the project.

# ADR23‐ Choice of Carousel Framework-CURRENT   
### Context

In order to enhance the user experience, creating a horizontal carousel will be better suited for allowing users to navigate through a list of TV shows rather than scrolling down. With many options available, selecting a framework that prioritizes user experience and ease of implementation is preferable.

### Decision
After careful consideration and evaluation of available options, we have decided to utilize the Embla API.

* _Lightweight_: Embla Carousel is a library agnostic, dependency free and lightweight carousel library. It aims to solve the hardest technical challenges with building carousels.
* _Flexibility_: The Embla site provides developers with several predefined examples and options to generate carousel code based on the chosen framework, alignment, slide settings, navigation settings, and additional plugins.
* _Developer Experience and Implementation_: Embla includes an embedded sandbox that allows developers to test and adjust settings. Once preferences are configured, developers can easily copy and paste the code into their local environment.

### Consequences

By selecting Embla Carousel API, we anticipate the following benefits:

Improved development efficiency due to prebuilt examples that match various carousel versions commonly used. As the site grows, other carousel versions can be easily deployed from these prebuilt templates.

In summary, this decision has been made after careful consideration of its impact on the overall project. It provides a clear rationale for the decision and serves as a reference for team members and contributors involved in the project.

**# ADR24- Choice of Backend Deployment-CURRENT**

**## Context**
In order to have the backend available for public use and the release of the application, it is necessary to find a service to host the backend on. There are many options to consider, but it is necessary to find a service that allows the many functions that is needed for a low cost.

**## Decision**
After evaluating multiple of the options available, we have decided to use the Render service (https://render.com/) for the benefits listed:

* _Low Cost_: It allows hosting of web services for free with the drawback of requiring a brief moment to spin up the service after a period of not being used. It also can be upgraded for $7 a month to remove that problem when prepared for full release.
* _Automatic Rebuilding_: It extends GitHub and automatically rebuilds and deploys the backend whenever a change is made to the main branch.
* _Separate Secrets_: It allows the replacement of the .env file when deployed to allow common .env files for development and a private .env for deployment.
* _Automatic Testing_: It allows the use of Cron Jobs to automatically perform E2E and unit testing after a set interval of time on the main branch.

**## Consequences**

By selecting Render, it will allow a quick deployment for continued development and public use of the application. It will also allow easy upgrading for future use and implementation of continuous integration. The benefits of Render allow for easy development and continuous deployment with minimal input necessary when restructuring the project.

## ADR25  Implementing Secondary Confirmation for User Profile Deletion

**Context:**
In our current system, users can delete their profiles immediately upon request. This poses risks of accidental deletions or malicious activities. To enhance security and prevent unintended consequences, a more robust method is required for profile deletion.

**Decision:**
We have decided to implement a secondary confirmation process for user profile deletion. This process will require users to re-enter specific information (username and password) upon requesting account deletion. This ensures the request is intentional and authenticated.

**Consequences:**

-Enhanced Security: By requiring username and password, we reduce the risk of unauthorized deletions.

-Prevention of Accidental Deletion: The additional step acts as a safeguard against unintended deletions by the user.

-User Accountability: Users are made more aware of their actions due to the additional confirmation step.

-Potential User Inconvenience: This method may introduce a minor inconvenience for users, but this is outweighed by the security benefits.

-Technical Implementation: Additional backend logic and frontend UI elements will be required to handle this process.

-This decision aligns with our commitment to user security and data integrity, even at the cost of minor additional complexity in the user experience.

