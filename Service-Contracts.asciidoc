# Authentication

# Profile

# Preferences

# Property
Preconditions: 
User needs to be logged in/Have an account

PostConditions: 
The Content feed will be available and able to see the content feed from the logged in 
User will be able to swipe through potential houses

Trigger:
When the user is logged in or when the content feed is refreshed
Swiping

Structure for POST- Data sent when the user opens the application (Checks if user is logged in or not)

const dataToSend = {
   LoggedIn: true/false
}


Response if the user is logged in

const dataReceived = 
{
   Status_code: 200,
   Status_name: success,
   Content: {
               scraped_houses: <scraped_houses>
            }
}


Response if the user is logged out

const dataReceived = {
   Status_code: 400,
   Status_name: failed,
   Content: {
                error_message: "Please log in"
      
            }

}


# Liked Properties