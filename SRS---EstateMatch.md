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