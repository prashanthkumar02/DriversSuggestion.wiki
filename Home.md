# Driver Suggestion Microservice

## Contents:
  * [Download and Setup](https://github.com/prashanthkumar02/DriversSuggestion/wiki/_new#download-and-setup) 
  * [Features of the application]()
  * [Known problems]()
  * [Obstacles faced]()
***

### Download and Setup
  * Firstly, download all the pre-required softwares (links are provided on the Readme page)
    * Maven
    * Docker Compose
    * JDK 8 or above
  * Clone the repository to your local machine by using the following command 
```
   git clone https://github.com/prashanthkumar02/DriversSuggestion.git
```
  * Open the command-line runner where you downloaded the project, use the following command to build a package (if somehow failed to build the package using the second command, _this happens mainly in failure running the test cases, further information is explained in the **known problems** section_)
```
   mvn clean package
   mvn clean package -DskipTests
```

***
