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
* The app should use AI algorithms to filter properties 
* The app should use AI algorithms to match properties based on user preferences.
* Swiping right indicates interest in a property
* Swiping left dismisses the property.


### Filtering and Sorting:
* Users should be able to apply filters to narrow down property search results.
* Filters may include keywords, location, price range, property type, amenities, etc.
* Sorting options should be available to order the property listings based on relevance, price, date, etc.
* Use AI to determine user preferences through image and metadata analysis
* Use that information gathered by the AI to filter properties displayed by cards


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
* Puppeteer