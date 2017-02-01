# Applications:

## "/" - get
* returns the homepage for a user based on the session

# Rest API

## "/signup" - post
* requestJson = {username: "input", email: "input", password: "input"}
* responseJson = {errors:["username", "email"]} list can contain 0, 1 or 2 elements

## "/login" - post
* requestJson = {username: "input", password: "input"}
* responseJson = {login_successful: boolean}

## "/logout" - post
* uses session to logout the user