# Applications:

## "/"
* returns the homepage for a user based on the session

# Rest API

## "/signup"
* requestJson = {username: "input", email: "input", password: "input"}
* responseJson = {errors:["username", "email"]} lis can contain 0, 1 or 2 elements

## "/login"
* requestJson = {username: "input", password: "input"}
* responseJson = {login_successful: boolean}

## "/logout"
* uses session to logout the user