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
   * This endpoint takes a list of driver's data, _driverID_, _latitude_, and _longitude and inserts these records into the database, by using Kafka, in following conditions and returns a success/failure message with appropriate status.
   * Conditions for an individual record:
     * If the record is a new entry every field is mandatory, if a field is missing then an error message will be displayed _'Data fields are missing'_.
     * If the record is a new entry and every field is given, then the record will be inserted into the database, and a success message will be displayed.
     * If the record already exists in the database, all field values are not mandatory, given values will be updated accordingly and a success message will be displayed. 
   * Types of status:
     * Based on the above conditions, one can say a record is valid (or) invalid.
     
     |Type|Status|
     |----|------|
     |All valid records are passed|200|
     |One of the records is valid|202|
     |Improper data is passed|404|
     |All records are invalid|406|
    
 * /postStoresData
   * This endpoint is used only if a new store record to be inserted. Update operations are invalid and had a different endpoint.
   * This endpoint takes a list of store's data, _storeID_, _latitude_, and _longitude_, and inserts the data into the database, based on the records passed the following conditions might be possible.
   * All records are mandatory for every condition. 
     * Conditions for an individual record:
       * If the record has missing fields, then an appropriate error message will be displayed.
       * If the record passed has every field but is already existed in the database, an error message will be displayed.
       * If the record has all fields and doesn't exist in the database, then the record will be inserted into the database with a success message.
    * Types of status:
      
      |Type|Status|
      |----|------|
      |All the stores exist in the database (or) if all the records are in the improper format (Missing a field)|406|
***
### Known problems
* Test case failure - this happens when the Zookeeper and Kafka are down, try to bring up these services and run the maven command.
 * Database allocation - sometimes while using the docker-compose command the database might not be allocated correctly to its port, please retry to run the below commands
```
   docker-compose build
   docker-compose up
```