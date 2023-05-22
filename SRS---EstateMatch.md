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
