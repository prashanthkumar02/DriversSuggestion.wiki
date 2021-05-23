## Contents:
  * [Download and Setup](https://github.com/prashanthkumar02/DriversSuggestion/wiki/Driver-Suggestion-Microservice#download-and-setup) 
  * [Features of the application](https://github.com/prashanthkumar02/DriversSuggestion/wiki/Driver-Suggestion-Microservice#Features-of-the-application)
  * [Validations](https://github.com/prashanthkumar02/DriversSuggestion/wiki/Driver-Suggestion-Microservice#Validations)
  * [Known problems](https://github.com/prashanthkumar02/DriversSuggestion/wiki/Driver-Suggestion-Microservice#Known-problems)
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
  * This microservice offers four endpoints working each independently, these endpoints are triggered only if the data had met the validation criteria for further information visit _Validation section_.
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
        |Null/Empty|Null/Empty|400|Appropriate message with field null/empty|
        |Type mismatch|Type Mismatch|400|Appropriate message with field type mismatch|
        |Valid value|value less than zero|400|_numOfDrivers_ cannot be less than zero|        
        |Value not found in database|value greater than zero|404|No data found message will be displayed|
    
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
     |Improper data is passed (JSON errors)|400|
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
      |All records are valid and new entries|200|
      |At least one record is Invalid (or) is not a new entry|202|
      |Improper data is passed (JSON errors)|400|
      |All the stores exist in the database (or) if all the records are in the improper format (Missing a field)|406|

 * /putStoresData
   * Use this endpoint for any update operations, No insert operations will be performed.
   * Endpoint takes a list of store's data, _storeID_, _latitude_, _longitude_, and performs the appropriate update operation.
   * All field values are not mandatory.
   * Conditions for an individual record:
     * If the record is a new entry, an appropriate error message will be displayed.
     * If the record exists in the database and had the same field values, an error message _'No need to update'_ will be displayed.
     * If the record exists in the database and had a different field value(s), the data would update and sends a success message.
   * Type of status:
     |Type|Status|
     |----|------|
     |All records has different field values and exists in the database|200|
     |Atlease one existing record has the same field value(s) or is a new entry|202|
     |Improper data format (JSON errors)|400|
     |All stores are new entries (or) is existed in the database having the same field values|406|
***
### Validations
 * Id's (typically _storeID_, _driverID_)
   * The Id given should not be either _Null_, _Empty_, or _Blank_.
   * It will accept only alpha-numeric, with the following special characters [@_-._space_].
 * Double (latitude, longitude)
   * Double values accepts all valid values (decimal will rounded to near 3 decimal, if given more)
   * It won't accept either _Empty_ or _Blank_.
   * Latitude accepts the value in the range _[-90, 90]_.
   * Longitude accepts the value in the range _[-180.180]_.
 * Integer (numOfDrivers)
   * It won't accept either _Null_, _Empty_ or _Blank_.
   * Minimum value is _one_.
***
### Known problems
 * Test case failure - this happens when the Zookeeper and Kafka are down, try to bring up these services and run the maven command.
 * Database allocation - sometimes while using the docker-compose command the database might not be allocated correctly to its port, please retry to run the below commands
```
   docker-compose build
   docker-compose up
```
 * Port in use exceptions:
   * Open the command-line runner by using _'run as administrator'_.
   * Follow the below commands to kill the port.
   * Once the port is killed, try to re-run the application using docker-compose command.
```
   netstat -ano | findstr :<port_number> -> it will give you details of the port.
   taskkill /PID <PID_number> /F -> you can find this PID in the details of port (significantly the last column displayed is PID)    
```
 * If you like to run the application locally instead of from the container please change the following configuration(s).
   * Go to _'application.properties'_ under resource folder, and find the below property and change it.
```
   spring.kafka.bootstrap-servers=kafka:9092 -> spring.kafka.bootstrap-servers=localhost:9092
```