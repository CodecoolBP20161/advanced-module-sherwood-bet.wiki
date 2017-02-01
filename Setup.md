The backend runs on a tomcat server that is added by default to springboot. The frontend application is served by a webpack development server. The setup of several microservices is also required.

Backend

Frontend
In the folder containing package.json - npm install (installs all the requirements for the application) -> node_modules
In the same folder - ./node_modules/.bin/webpack --config webpack.config.js --watch -> creates the bundle, that is transfered to the server, and used int the html