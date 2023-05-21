# Authentication and User Management

# Presentation

# Preferences 

# Property Data
## Scrape Properties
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

## Store Properties
### Parameters

### Precondition

### Actors

### Reason

### Scenario

### Postcondition


## Retrieve Properties
### Parameters

### Precondition

### Actors

### Reason

### Scenario

### Postcondition


# Recommendation

