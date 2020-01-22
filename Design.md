Design decisions / Functional requirements
            ▪ Lock out program from being run more often than 30 seconds per the request of the api.
                • Use file handling to make a file to cache last request made, timestamp, and response given to user
            ▪ Use requests from python standard library since we are only making  get requests.
            ▪ Header values set allow us to use json, use json library.
            ▪ Class that handles nextrip operations and data handling 
            ▪ Helper function to handle api requests
            ▪ Helper function to handle class serialization