# Driver Suggestion Microservice

## Contents:
  * [Download and Setup](https://github.com/prashanthkumar02/DriversSuggestion/wiki#download-and-setup) 
  * [Features of the application](https://github.com/prashanthkumar02/DriversSuggestion/wiki#Features-of-the-application)
  * [Known problems](https://github.com/prashanthkumar02/DriversSuggestion/wiki#Known-problems)
***

### Download and Setup
  * Firstly, download all the pre-required software (links are provided on the Readme page)
    * Maven
    * Docker Compose
    * JDK 8 or above
  * Clone the repository to your local machine by using the following command 
```
   git clone https://github.com/prashanthkumar02/DriversSuggestion.git
```
  * Open the command-line runner where you downloaded the project, and use the following command to build a package (if somehow failed to build the package use the second command, _this happens mainly in failure running the test cases, further information is explained in the **known problems** section_)
```
   mvn clean package
   mvn clean package -DskipTests
```
  * Once the package is created run the following command to bring the services up and running, services used
    * Zookeeper
    * Kafka
    * MySQL
    * Spring boot Microservice
```
   docker-compose up
```
  * Go to the following link once all the services are up, [Swagger](http://localhost:9080/swagger-ui/#/)
***
### Features of the application
  * This microservice offers four endpoints working each independently
    * /fetchNearestDrivers
    * /postDriversData
    * /postStoresData
    * /putStoresData

 * /fetchNearestDrivers:
   * This endpoint takes two params _storeID_, _numOfDrivers_ and returns the _numOfDrivers_ closest drivers to the given _storeID_
   * Tyepes of cases:
     
        |_storeID_|_numOfDrivers_|status|message|
        |--------|--------------|-------|--------|
        |Valid value exists in database|Valid value greater than zero|200|Retrieved data|
        |Null/Empty|Null/Empty|400|Appropriate message with field null/empty
        |Type mismatch|Type Mismatch|400|Appropriate message with field type mismatch
        |Valid value|value less than zero|400|_numOfDrivers_ cannot be less than zero         
        |Value not found in database|value greater than zero|404|No data found message will be displayed
    
 * /postDriversData
***
### Known problems
* Test case failure - this happens when the Zookeeper and Kafka are down, try to bring up these services and run the maven command.
 * Database allocation - sometimes while using the docker-compose command the database might not be allocated correctly to its port, please retry to run the below commands
```
   docker-compose build
   docker-compose up
```