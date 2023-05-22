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


