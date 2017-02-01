The backend runs on a tomcat server that is added by default to springboot. The frontend application is served by a webpack development server. The setup of several microservices is also required.

## Backend

## Frontend

In the folder containing package.json - _npm install_ (installs all the requirements for the application) -> node_modules

In the same folder - _./node_modules/.bin/webpack --config webpack.config.js --watch_ -> creates the bundle, that is transfered to the server, and used int the html