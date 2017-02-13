## How to run with command line


* Create an application.properties file to main/resources dictionary use application.properties.template content and write your database's username and password.
* Create emaildata.properties from emaildata.properties.template content as above. This files must have that application can send emails.
* Run on command line: mvn package && java -jar target/sherwoodbet-0.0.1-SNAPSHOT.jar
* Open in a web browser: http://127.0.0.1:8080/