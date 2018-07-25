The Infobase has been designed with portability in mind. This means that given the satisfaction of the base requirements, the system will work out of the box. More streamlining for deployment is always welcome.

# Installing Dependencies
Refer to the [[Stack Overview]] to see what needs to be installed. If something is missing, the system will misbehave early.

# Preparing the Database
## Import Data
Typically, the data we work with is produced in Microsoft Excel format. The SQL Server Import tool handles it decently but is finicky with strings longer than 255 characters (common for notes). 
One method to work around it is to first import the excel file into an Access Database and then import the Access Database through the import tool. 

[This thread may be useful](http://archive.is/S0GrU)

## Normalize Data
Produce the database tables as outlined on the [[Database]] page. This may be facilitated using the existing [Database Import Scripts](https://github.com/knyzorg/Infobase/tree/master/SQL%20Scripts/PASS).

## Configure Entity Framework
TODO

## Create Views
TODO

# Building Assets with Webpack
Webpack is intended to handle everything related to the front-end which is outside of MVC's realm of responsibility. In the root of the project directory, execute `webpack` to build assets.

# Running
Finally, run `dotnet run` or use the Visual Studio debugger to run the application. It will be accessible on `http://localhost:8080`.