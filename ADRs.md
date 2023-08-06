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

## ADR18 - User and User Profile Schemas in Mongoose/MongoDB - CURRENT

**Context**
In the context of developing a web application that requires user management and user profile functionality, we need to design the data schema to store user-related information in a MongoDB database. The application will be built using Node.js and utilize the Mongoose library for Object-Document Mapping (ODM) to interact with the MongoDB database. For further information, see issue [GRFTBE-11](https://dundermifflindevs.atlassian.net/browse/GRFTBE-11)

**Decision**
We will use two separate MongoDB schemas named "UserID" and "UserProfile" to store user data and user profile data, respectively.

*Modularity*: By separating user data and user profile data into different schemas, we ensure modularity and maintainability in the data structure. This allows us to extend and modify the user profile data independently of the core user data if requirements change. It will make it faster to login, as it will be fetching a smaller data set.

*Normalization*: Storing user profile data in a separate schema with references to the "UserID" schema via User_id (using mongoose.Schema.Types.ObjectId) adheres to the principles of database normalization. This avoids data duplication and reduces the risk of inconsistencies. 

*Relationships*: Using mongoose.Schema.Types.ObjectId allows us to establish relationships between user data and user profile data, making it easier to query and maintain related information. Relationship Entity Diagram available [here](https://drive.google.com/file/d/1sYVVNb0fI8_NvHI9CWs_w7Pz-g9z5Y40/view?usp=sharing) and Schema (formatted for Node/Mongoose) is [here](https://github.com/Dunder-Mifflin-Devs/GoodReadsForTV/wiki/Schemas).

The heavily notated ERD:
<?xml version="1.0" encoding="UTF-8"?>
<!-- Do not edit this file with editors other than draw.io -->
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" width="806px" height="601px" viewBox="-0.5 -0.5 806 601" content="&lt;mxfile host=&quot;app.diagrams.net&quot; modified=&quot;2023-08-06T19:42:07.950Z&quot; agent=&quot;Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/115.0.0.0 Safari/537.36&quot; etag=&quot;QcLfZ_tFgISN3mrpWj7x&quot; version=&quot;21.6.6&quot; type=&quot;google&quot;&gt;&lt;diagram id=&quot;R2lEEEUBdFMjLlhIrx00&quot; name=&quot;Page-1&quot;&gt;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&lt;/diagram&gt;&lt;/mxfile&gt;"><defs><style type="text/css">svg { filter: invert(100%) hue-rotate(180deg); }&#xa;image { filter: invert(100%) hue-rotate(180deg) }</style><style type="text/css">@import url(https://fonts.googleapis.com/css?family=Permanent+Marker);&#xa;</style></defs><g><path d="M 171 120 L 171 76 Q 171 70 165 70 L 7 70 Q 1 70 1 76 L 1 120" fill="rgb(255, 255, 255)" stroke="rgb(0, 0, 0)" stroke-width="2" stroke-miterlimit="10" pointer-events="all"/><path d="M 1 120 L 1 244 Q 1 250 7 250 L 165 250 Q 171 250 171 244 L 171 120" fill="none" stroke="rgb(0, 0, 0)" stroke-width="2" stroke-miterlimit="10" pointer-events="none"/><path d="M 1 120 L 171 120" fill="none" stroke="rgb(0, 0, 0)" stroke-width="2" stroke-miterlimit="10" pointer-events="none"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 168px; height: 1px; padding-top: 95px; margin-left: 2px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: center;"><div style="display: inline-block; font-size: 14px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: normal; overflow-wrap: normal;">User (Log in) Document</div></div></div></foreignObject><text x="86" y="99" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="14px" text-anchor="middle">User (Log in) Document</text></switch></g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe flex-start; justify-content: unsafe flex-start; width: 160px; height: 1px; padding-top: 127px; margin-left: 7px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: left; max-height: 0px; overflow: hidden;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: normal; overflow-wrap: normal;">Email (unique) 'String'</div></div></div></foreignObject><text x="7" y="139" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="12px">Email (unique) 'String'</text></switch></g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe flex-start; justify-content: unsafe flex-start; width: 160px; height: 1px; padding-top: 127px; margin-left: 7px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: left; max-height: 126px; overflow: hidden;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: normal; overflow-wrap: normal;">UserID (PK/FK) 'String'<br />+ Username (Unique) 'String'<br />+ Password Hash 'String'<br />+ Profile Image URL 'String'<br />+ OAuth Tokens(JSON)<br />+ Email (unique) 'String'<br />+ User's Name 'String'</div></div></div></foreignObject><text x="7" y="139" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="12px">UserID (PK/FK) 'String'...</text></switch></g><rect x="31" y="0" width="100" height="40" fill="rgb(255, 255, 255)" stroke="rgb(0, 0, 0)" pointer-events="none"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 98px; height: 1px; padding-top: 20px; margin-left: 32px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: center;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: normal; overflow-wrap: normal;">User Login Collection</div></div></div></foreignObject><text x="81" y="24" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="12px" text-anchor="middle">User Login Colle...</text></switch></g><rect x="376" y="0" width="100" height="40" fill="rgb(255, 255, 255)" stroke="rgb(0, 0, 0)" pointer-events="none"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 98px; height: 1px; padding-top: 20px; margin-left: 377px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: center;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: normal; overflow-wrap: normal;">Profile Collection</div></div></div></foreignObject><text x="426" y="24" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="12px" text-anchor="middle">Profile Collecti...</text></switch></g><path d="M 581 120 L 581 76 Q 581 70 575 70 L 277 70 Q 271 70 271 76 L 271 120" fill="rgb(255, 255, 255)" stroke="rgb(0, 0, 0)" stroke-width="2" stroke-miterlimit="10" pointer-events="none"/><path d="M 271 120 L 271 324 Q 271 330 277 330 L 575 330 Q 581 330 581 324 L 581 120" fill="none" stroke="rgb(0, 0, 0)" stroke-width="2" stroke-miterlimit="10" pointer-events="none"/><path d="M 271 120 L 581 120" fill="none" stroke="rgb(0, 0, 0)" stroke-width="2" stroke-miterlimit="10" pointer-events="none"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe center; width: 308px; height: 1px; padding-top: 95px; margin-left: 272px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: center;"><div style="display: inline-block; font-size: 14px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: normal; overflow-wrap: normal;">User Profile Data</div></div></div></foreignObject><text x="426" y="99" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="14px" text-anchor="middle">User Profile Data</text></switch></g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe flex-start; justify-content: unsafe flex-start; width: 1px; height: 1px; padding-top: 127px; margin-left: 277px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: left;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: nowrap;">UserID(PK/FK) 'String'<br />+Language preference 'String'<br /><div>+Favorite genres (Array of UUID Strings) <br /></div><div>+Favorite shows (Array of UUID Strings)</div><div>+Favorite movies (Array of UUID Strings)<br /></div><div>+ratedItems(Array of UUID Strings)</div><div>+individualReviews (JSON obj [see below])</div><div>+Tags (Array of user defined tags)</div><div>+watchedSeries (Array of UUID Strings)</div><div>+SeriesToWatch (Array of series UUIDs)</div><div>+moviesToWatch(Array of movie UUIDs)<br /></div><div>+watchedMovies(Array of movie UUIDs)</div><div>+friends (Array of friends' UserIDs)<br /></div></div></div></div></foreignObject><text x="277" y="139" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="12px">UserID(PK/FK) 'String'...</text></switch></g><path d="M 172.02 129.49 L 202.02 129.49 L 240.07 133.65 L 270.07 133.65" fill="none" stroke="rgb(0, 0, 0)" stroke-miterlimit="10" pointer-events="none"/><path d="M 176.02 125.49 L 176.02 133.49 M 180.02 125.49 L 180.02 133.49" fill="none" stroke="rgb(0, 0, 0)" stroke-miterlimit="10" pointer-events="none"/><path d="M 266.07 137.65 L 266.07 129.65 M 262.07 137.65 L 262.07 129.65" fill="none" stroke="rgb(0, 0, 0)" stroke-miterlimit="10" pointer-events="none"/><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe flex-start; width: 1px; height: 1px; padding-top: 407px; margin-left: 308px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: left;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: nowrap;"><div>individualProperties : { </div><div>     UUIDofProperty : </div><div>        {review : 'string holding the review",</div><div>         starRating:  float &lt;= 5 &amp;&amp; &gt; 0},</div><div>    UUIDofProperty : {</div><div>        {review : 'string holding review"</div><div>         starRating : float &lt;= 5 &amp;&amp; &gt; 0}</div><div>      }<br /></div><div><br /></div></div></div></div></foreignObject><text x="308" y="411" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="12px">individualProperties : {...</text></switch></g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe flex-start; width: 178px; height: 1px; padding-top: 355px; margin-left: 3px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: left;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: normal; overflow-wrap: normal;">user: { <br />userID: 'UUID',<br />username: 'theDude',<br />password: 'pass hash',<br />pfp: 'url to profile pic',<br />altAuth: {OAuth tokens},<br />userEmail: 'user email addy',<br />userName: 'John Doe'<br />}</div></div></div></foreignObject><text x="3" y="359" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="12px">user: {...</text></switch></g><g transform="translate(-0.5 -0.5)"><switch><foreignObject pointer-events="none" width="100%" height="100%" requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility" style="overflow: visible; text-align: left;"><div xmlns="http://www.w3.org/1999/xhtml" style="display: flex; align-items: unsafe center; justify-content: unsafe flex-start; width: 1px; height: 1px; padding-top: 530px; margin-left: 308px;"><div data-drawio-colors="color: rgb(0, 0, 0); " style="box-sizing: border-box; font-size: 0px; text-align: left;"><div style="display: inline-block; font-size: 12px; font-family: Helvetica; color: rgb(0, 0, 0); line-height: 1.2; pointer-events: none; white-space: nowrap;">userProfile: {<br />user: user,<br />lang: 'UUID-of-Esperanto',<br />favGenres: ['UUID-of-horror','UUID-of-britcoms','UUID-of-reality'],<br /><div style="">favMovies: ['UUID-of-someMovie','UUID-of-someOtherMovie,'UUID-of-yetAnotherMovie'],</div><div style="">ratedItems: ['UUID-ofsomeMovie','UUID-of-TVShow'],</div><div style="">tags: ['something like: Did Not Finish',''Has Horrible Actors but Great Plot'],</div><div style="">w</div>}</div></div></div></foreignObject><text x="308" y="534" fill="rgb(0, 0, 0)" font-family="Helvetica" font-size="12px">userProfile: {...</text></switch></g></g><switch><g requiredFeatures="http://www.w3.org/TR/SVG11/feature#Extensibility"/><a transform="translate(0,-5)" xlink:href="https://www.drawio.com/doc/faq/svg-export-text-problems" target="_blank"><text text-anchor="middle" font-size="10px" x="50%" y="100%">Text is not SVG - cannot display</text></a></switch></svg>

*Flexibility*: The schema design allows us to add or remove fields specific to user profile data without affecting the user data schema. This flexibility is crucial as user profiles may evolve over time.

*Data Integrity*: The use of required and type constraints in the schemas ensures that essential data fields are present and of the correct data type.

*Scalability*: The schema design, based on UUIDs for various entities such as "Genre," "Show," and "Movie," facilitates scalability, as UUIDs are unique across distributed systems.

**Consequences**
The chosen architectural decision of using separate "UserID" and "UserProfile" schemas in MongoDB provides a robust foundation for user management and user profile functionalities in our web application. This design ensures data consistency, flexibility, and scalability, allowing us to easily adapt to future changes and feature additions. Additionally, it promotes modularity and maintainability, enabling the development team to work efficiently on different aspects of the user-related data. However, it requires careful consideration when querying and updating data to maintain the integrity of relationships between the two schemas. Regular schema reviews and updates are essential to keep the data model aligned with the evolving requirements of the application.
