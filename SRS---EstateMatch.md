# Introduction
### Overview
The EstateMatch App is intended to change and improve the way people are looking for properties on the market to find the property of their dreams. The system will use a webscraper to scrape two of the most popular property websites in South Africa, Property24 and Private Property. 

Using AI techniques and algorithms, the properties gathered will be sorted based on the user's preferences. The sorted properties will then be displayed on a tinder-like interface where users can swipe right if they are interested in a property and left if they are not. The goal of this is to make the process of searching for a property more user friendly and enjoyable for the user. 

### System Objectives
- Build a simple and user-friendly mobile application
- Build a webscraper that will scrape the relevant websites for listed properties
- Build a responsive API
- Store the information about properties users like and dislike to build AI models that will recommend properties to the user based on their preferences.

TeamBlue will develop the system using Ionic with Angular for the frontend application and NestJS as the API and backend. A MongoDB database will be used and Tensorflow will be used for the AI models. 

### Purpose
The purpose of this SRS document is to provide a clear and detailed description of the requirements for the EstateMatch application. It outlines the user characteristics/stories, functional and non-functional requirements, service contracts, class diagram, designs, architectural requirements and constraints of the application to ensure a common understanding among all stakeholders. The SRS serves as a foundation for the development team, aiding in the design, implementation, and testing phases of the application development life cycle.

### Constraints
None 

# User Characteristics
EstateMatch only have one type of user, potential property buyer. The potential property buyer is the user of the system.

# User Stories
### Potential Property Buyer
- As a user, I want to be able to swipe through real estate listings presented in a Tinder-like interface or a Tile-like interface, so that allowing me to quickly review and either like or dislike properties based on my impression 

- As a user, I want to be able to create a user profile and be able to use the application, so that I am able to find real estate I am interested in. 

- As a user, I want to receive personalised recommendations based on my preferences, so that the app can learn and improve its matching algorithms over time showing me more relevant listings

- As a user, I want to save properties that I am interested in for later review, so that I can compare and revisit them easily

- As a user, I want to be able to use a search bar to filter real estate listings by location so that I can find real estate listings in my desired location

- As a user, I want the option to add specific locations to a list of prioritised places so that the properties in those locations are focused on when I am searching

- As a user, I want the application to utilise AI technology to analyse both images and metadata of real estate properties, so that it can accurately determine my preferences and filter the properties displayed to me based on those preferences

- As a user, I want to be able to view all properties on a map and see their details displayed when I hover over each property, so that I can easily visualize the location and key information without clicking on individual listings.

- As a user, I want to be able to add personal notes to the houses I have liked in the app, so that I can easily remember specific details or thoughts about each property when reviewing them later.

# Class Diagram
![Class Diagram](https://github.com/COS301-SE-2023/EstateMatch/blob/Diagrams/diagrams/class%20diagrams/exports/estate-match-class-diagram.jpg?raw=true)

# Use-case diagrams
### User Authentication and Management Subsystem
![Authentication](https://github.com/COS301-SE-2023/EstateMatch/blob/Diagrams/diagrams/use-case%20diagrams/exports/user-authentication-usecase.jpg?raw=true)

### Preference Subsystem
![Preference](https://github.com/COS301-SE-2023/EstateMatch/blob/Diagrams/diagrams/use-case%20diagrams/exports/preference-usecase.jpg?raw=true)

### Property Data Subsystem
![Property Data](https://github.com/COS301-SE-2023/EstateMatch/blob/Diagrams/diagrams/use-case%20diagrams/exports/property-data-usecase.jpg?raw=true)

### Recommendation Subsystem
![Preference](https://github.com/COS301-SE-2023/EstateMatch/blob/Diagrams/diagrams/use-case%20diagrams/exports/recommendation-usecase.jpg?raw=true)

### Presentation Subsystem
![Preference](https://github.com/COS301-SE-2023/EstateMatch/blob/Diagrams/diagrams/use-case%20diagrams/exports/presentation-usecase.jpg?raw=true)

# Functional Requirements

### User Registration and Authentication:
* Users should be able to create an account and provide necessary details.
* User authentication should be implemented to ensure secure access.

### User Profile:
* Users should be able to create and manage their profiles.
* Profiles should include relevant information about the user's preferences, such as desired property features, location, budget, etc.

### Property Listings:
* The app should provide a comprehensive and up-to-date list of available properties.
* Each property listing should include details such as description, location, price, images, and other relevant information.
* Scrape multiple property websites (minimum two) for the listings that will be displayed to users

### Swiping and Matching:
* Users should be able to swipe through property listings in a Tinder-like interface.
* The app should use AI algorithms to filter and match properties based on user preferences.
* Swiping right indicates interest in a property, while swiping left dismisses it.

### Filtering and Sorting:
* Users should be able to apply filters to narrow down property search results.
* Filters may include keywords, location, price range, property type, amenities, etc.
* Sorting options should be available to order the property listings based on relevance, price, date, etc.
* Use AI to determine user preferences through image and metadata analysis, and then use that information to filter properties displayed by cards

### Property Details:
* Users should be able to view detailed information about a property of interest.
* Property details should include all relevant information necessary for decision-making, such as property size, rooms, amenities, nearby facilities, etc.

### Saved Properties and Favourites:
* A liked feature should be available to easily access previously liked properties.

### Map of the Properties
* View all properties on a map with their details displayed when you hover over it.
* Navigate into properties from the map.
* Show points of interest on the map near listed homes, such as schools, shopping centres, petrol stations

### Scores of Properties
* Calculate a neighbourhood score based on proximity to local hotspots such as a school, shopping centre, hospital, park/beach etc.

# Non-Functional Requirements
### Performance
* EstateMatch should have fast response times and minimal loading times when displaying real estate listings and user interactions, ensuring a smooth and efficient user experience 

### Reliability 
* EstateMatch should be stable and reliable, minimizing crashes, errors, or unexpected behaviour and it should handle varying network conditions.

### Scalability 
* EstateMatch should be designed to handle a large number of users and real estate listings without a significant degradation in performance. The system should be scalable to accommodate future growth and increased usage.

### Security
* EstateMatch should implement security measures to protect user data, including personal information, and preferences. 

### Compatibility 
* EstateMatch should be compatible with a wide range of mobile devices, operating systems, and screen sizes, ensuring a consistent user experience across different platforms and devices.

### Usability 
* The user interface should be intuitive, user-friendly, and visually appealing. It should make it easy for users to navigate, search for properties, and interact with the app's features.

### Accuracy of AI 
* The AI algorithms used to sort and match real estate listings should be accurate and reliable. EstateMatch should consistently provide relevant and personalized recommendations based on user preferences, optimizing the chances of finding the ideal property match.

### Data Integrity 
* EstateMatch should ensure the integrity of the data displayed, including property details, pricing information, and availability. It should update and synchronize the listings regularly to reflect the most current and accurate data from the real estate sources.

### Privacy 
* EstateMatch should respect user privacy and comply with relevant data protection regulations. It should clearly communicate its privacy policy to users, obtain consent for data collection and usage.

# Technology Requirements
### Frontend
* Ionic with Angular

### Backend
* NestJS

### Database
* MongoDB

### AI
* Tensorflow

### Webscraper
* Scrapy

# 1. Authentication and User Management
## 1.1 Register

### Parameters
- Username
- Email
- FirstName
- LastName
- Password

### Precondition
- The user is on the Registration page

### Actors
- User (Potential Property Buyer)

### Reason
- Users want to keep their information secure

### Scenario
- The user registers account on the application
- A request is sent to the API with the users details
- If the login details are correct the user is authenticated and logged in
- If not, the user will be informed that login details are incorrect

### Postcondition
- The user will be redirected to the front page of the website, now logged into their account.

## 1.2 Login

### Parameters
- username
- password

### Precondition
- The user has to has an existing account and be logged into that account

### Actors
- User (Potential Property Buyer)

### Reason
- The user wants to login into their respective account

### Scenario
- The user presses the ‘Login’ button.
- The user enters their details.
- If the details are correct the user is logged in

### Postcondition
- The user must be now logged into their account and be redirected to their respective home page.

## 1.3 Logout

### Parameters
- None

### Precondition
- The user must be currently logged into their account.

### Reason
- The user wants to log out of their account.

### Scenario
- User presses the logout button
- User presses button to confirm
- If the user confirms they are logged out

### Postcondition
- The user is redirected to the login page.

## 1.4 Update profile details

### Parameters
One or more of the following. This will be the new values
- FirstName
- LastName
- Username
- Email

### Precondition
- The user must be logged in

### Reason
- User wants to change their profile details

### Scenario
- User clicks on change profile details
- User enters new details
- User presses button to save the details
- If the user saves the details and the details are correct the users details are changed and is redirected to the homepage

### Postcondition
- The users details are changed

# 2. Presentation
## 2.1 View Properties: 
### Parameters
-  User's preferences. 

### Precondition
- User has an account 

### Actors
- User (Potential Property Buyer)

### Reason
- Users want to go through available properties based on their preferences in search of a potential new property to buy.  

### Scenario
- User is logged in. 
- Users preferences for a property have been set. 
- Properties that match the user's preferences are displayed. 
- User is able to view these properties. 

### Postcondition
- The user will be able to swipe through/view the properties that match what they are looking for. 

## 2.2 Swipe Right
### Parameters
- Username
- Address
- Price
- Bedrooms
- Bathrooms
- Garages
- Amenities

### Precondition
- Property database not empty and user must be logged in. 

### Actors
- User (Potential Property Buyer)

### Reason
- User sees a property they like and wishes to add the property to their liked properties.   

### Scenario
- User is looking through properties on their home page. 
- User comes across a property they like.  
- User swiped right on that property.
- Property is added to user's liked properties in the database. 

### Postcondition
- Property will be displayed in the user's liked properties so they can look back at it.

## 2.3 Swipe Left
### Parameters
- Username
- Address
- Price
- Bedrooms
- Bathrooms
- Garages
- Amenities

### Precondition
- Property database not empty and user must be logged in. 

### Actors
- User (Potential Property Buyer)

### Reason
- User sees a property they dislike and wishes to dislike the property so they do not come across it again.   

### Scenario
- User is looking through properties on their home page. 
- User comes across a property they dislike.  
- User swipes left on that property.
- Property is added to user's disliked properties in the database and so the user is not shown that property again. 

### Postcondition
- Property is added to user's disliked properties in the database and so the user is not shown that property again.

# 3. Preferences 
## 3.1 Set Preferences
### Parameters
- User's preferences 

### Precondition
- User has an account 

### Actors
- User (Potential Property Buyer)

### Reason
- Users want to add or filter the preferences to see for the specified real estate 

### Scenario
- The user sets the preferences
- A request is sent to the API with the users preferences
- If the preferences returned is valid (there exist real estate for specified preference) then return the specified real estate
- If not, the user will be informed that there is no real estate with the specified preferences 

### Postcondition
- The user will be able to view the specified real estate when swiping  

## 3.2 Update Preferences
### Parameters
- User's liked OR disliked properties

### Precondition
- User has logged in

### Actors
- User (Potential Property Buyer)

### Reason
- User want to see the the specified real estate based on the preference set

### Scenario
- The user likes or dislikes a property 
- A request is sent to the API with the viewed property
- If the viewed property is liked then return a confirmation back indicating the property is liked
- If not, then return a confirmation back indicating the property is disliked

### Postcondition
- The user will be able to view the specified real estate when swiping and the filtering process becomes better  

## 3.3 Manage Properties
### Parameters
- User's liked properties

### Precondition
- User has logged in

### Actors
- User (Potential Property Buyer)

### Reason
- User want to manage and view the liked properties 

### Scenario
- The user views the liked properties list 
- The viewed property is now disliked and is removed from the liked properties list
- A request is sent to the API with the viewed property
- If the viewed property is disliked then return a confirmation back indicating the property is disliked
- If not, then return a confirmation back indicating the property is still liked

### Postcondition
- The user will be able to view the specified real estate when swiping and the filtering process becomes better
# 4. Property Data
## 4.1 Scrape Properties
### Parameters
- The URL of the website that will be scraped

### Precondition
- User used the app more than 12 hours ago
- OR Users first time using the app
- OR User have seen all the properties of the last scrape

### Actors
- User (Potential Property Buyer)

### Reason
- The user want to view properties that is on the market

### Scenario
- The user log on to the app
- A request is sent to the API with the current time
- If the current time is 12 or more hours later than the time the user last used the app the scraper will run
- If not, the last list of unseen properties, from the previous scrape, will be used
    - This list will be checked to ensure that the relevant properties are still on the market
- The unseen or scraped properties will be used to display to the user

### Postcondition
- The user will receive an appropriate message to inform them that the process is done

## 4.2 Store Properties
### Parameters
- Address
- Price
- Image URL
- Number of bedrooms
- Number of bathrooms
- Number of garages
- Amenities

### Precondition
- A scrape was performed and new properties need to be stored

### Actors
- The webscraper

### Reason
- Properties that was retrieved by the scraper need to be stored so that the scraper do not have to scrape properties every time

### Scenario
- New properties got scraped

### Postcondition
- Property added to the database


## 4.3 Retrieve Properties
### Parameters
- id or address of the property
- OR a criteria of properties to be retrieved
- OR none which will return all properties stored

### Precondition
- The database need to have stored properties 

### Actors
- User

### Reason
- Properties need to be displayed to the user either on the home page or when the search for properties

### Scenario
- The user logged on to the app and want to look for a property
- The user searches for a property

### Postcondition
- Retrieved properties displayed on the interface

## 4.4 Update Properties
### Parameters
- id or address of the property to be updated or deleted

### Precondition
- The database need to contain the property that should be updated.

### Actors
- Webscraper

### Reason
- The listed price of a property might change or may not be on the market anymore

### Scenario
- A scrape was performed and some of the properties in the data base might have changed
- If the listed price changed, update to new price
- If property not listed anymore, remove from the database

### Postcondition
- The property in the database is updated or removed

# 5 Recommendation
## 5.1 Recommended Properties based on Preferences

### Parameters
- Prefrences from the user profile

### Precondition
- Users need to have their prefences set in their profile
- Users need to be logged in
- Scraped properties need to be in the database 

### Actors
- User

### Reason 
- The properties that match the users prefrences need to displayed for the user on their content feed

### Scenario
- The user sets their prefrences and the properties being shown must include their prefrences

### Postconditions
- The properties matching the users prefrences will be shown in their content feed

## 5.2 Recommended Properties based on AI image and metadata analysis

### Parameters
- Tags set by users to describe houses

### Precondition
- Users needs to have their tags set
- Users needs to be logged in
- Scraped properties need to be in the database 
- AI needs to have analysed the images and set their tags for that property

### Actors
- User
- AI

### Reason 
- The properties that match the users tags need to displayed for the user on their content feed

### Scenario
- The user sets their tags and the properties being shown must include the tags that describe the house

### Postconditions
- The properties matching the users tags will be shown in their content feed


