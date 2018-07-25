The Infobase has been designed with portability in mind. This means that given the satisfaction of the base requirements, the system will work out of the box. More streamlining for deployment is always welcome.

# Installing Dependencies
Refer to the [[Stack Overview]] to see what needs to be installed. If something is missing, the system will misbehave early.

# Preparing the Database
## Create new Datatool Database
Produce the database tables as outlined on the [[Database]] page. This may be facilitated using the existing [Database Import Scripts](https://github.com/knyzorg/Infobase/tree/master/SQL%20Scripts/PASS).

## Configure Entity Framework
TODO

## Create Views
TODO

# Building Assets with Webpack
Webpack is intended to handle everything related to the front-end which is outside of MVC's realm of responsibility. In the root of the project directory, execute `webpack` to build assets.

# Running
Finally, run `dotnet run` or use the Visual Studio debugger to run the application. It will be accessible on `http://localhost:8080`.