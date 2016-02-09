# Business Logic Service

Business Logic Service applies business rules to various components of the application.This service is implemented with [RESTful APIs](https://github.com/introsde-final-project/business-logic-service/wiki/Supported-APIs). It obtains data from Storage Service in `JSON` analyzes it, applies logic it and sends the respective output in `JSON` to the User Interface Service.

#### Structure

**Source Folder (src)**

Possess source code files utilized in this application. 

*ENDPOINT*

Sends request to the Storage Service and obtains various information about `Users` and their respective details. `Goal`, `Activity`, `FoodRecommendation` and `Quote`.

*MODEL*

In this folder we have java classes which defines various operations and business logic that we perform.

*RESOURCES*

Consists of the java classes which are responsible to interact with the API requests sent by the client applications.

*Documentation*

Consists API Documentation files.

*App.java*

Responsible to establish server.

*ApplicationConfig.java*

Configures the application.

*ExceptionListener.java*

Used for Exception Handling.

*WebContent*

Consists the files that are required for setup.

`web.xml`

Required to set up server.

*Procfile*

Required to run command in Heroku.

*App.json*

Consists Heroku setups.

*build.xml*

It is a low-level mechanism to package. It compiles and archives source code into a single `jar` file.

*ivy.xml*

Contains description of the dependencies of a module, its published artifacts and its configurations.

#### Program Execution

To Execute Server:

1. Open the terminal.

2. Go to the root directory of the program.

3. Run `ant start`

To View API Documentation:

1. Go to the folder named `Documentation`.

2. Run `index.html`.