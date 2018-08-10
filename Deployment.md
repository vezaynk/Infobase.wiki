The Infobase has been designed with portability in mind. This means that given the satisfaction of the base requirements, the system will work out of the box. More streamlining for deployment is always welcome.

# Installing External Dependencies
Refer to the [[Stack Overview]] to see what needs to be installed. If something is missing, the system will misbehave early.


# Importing the Repository
While you may be able to find a copy of this project laying around on a shared drive, it is recommended that you instead clone this repository using git and upstream your changes once in a while.

If you are unfamiliar with how git works, please refer to [the official manual](https://git-scm.com/doc).

# Setting Up a Development Environment
## Dependencies
### Retrieving NuGet Dependencies
While this step is in theory optional as it gets ran automatically when needed, it is good to be aware of NuGet dependencies to be a thing.

```
>> dotnet restore
 Restoring packages for /home/slava/Workspace/Infobase/Infobase.csproj...
 Installing System.Composition.TypedParts 1.0.31.
 Installing System.Composition.Runtime 1.0.31.
 .....
 Restore completed in 54.19 ms for /home/slava/Workspace/Infobase/Infobase.csproj.
```

The packages are installed globally, such that multiple copies of the same project do not needlessly duplicate their dependencies (unlike npm).

### Install NPM Dependencies
The front-end requires a number of JavaScript packages which can be installed through npm:

```
>> npm install
```

## Setup Flow Type-Checking
To enable Flow's static type checking, you will need the library definitions for the used packages which can be installed using Flow Typed.

```
>> npm install -g flow-typed
>> flow-typed install
```

Now you may run flow to make sure there are no errors in the project:

```
>> npm run flow -- check
Found 0 errors
```

## Building and Bundling
Now the JavaScript is full of JSX and scattered over dozens of files. It is necessary to bundle it all into a single plain JavaScript file using Webpack.

```
# To build quickly, once
>> npm run webpack
# To build for production
>> npm run webpack -- -p
# To build and watch for changes
>> npm run webpack -- -w
```

Webpack will output the resulting bundle into `/wwwroot/js/`. Be aware that not all files in that directory are generated.

# Database
## Import Data
Typically, the data we work with is produced in Microsoft Excel format. The SQL Server Import tool handles it decently but is finicky with strings longer than 255 characters (common for notes). 
One method to work around it is to first import the excel file into an Access Database and then import the Access Database through the import tool. 

## Normalize Data
Produce the database tables as outlined on the [[Database Architecture]] page. This may be facilitated using the existing [Database Import Scripts](https://github.com/knyzorg/Infobase/tree/master/SQL%20Scripts/PASS).

# Running
Finally, run `dotnet run` or use the Visual Studio debugger to run the application. It will be accessible on `http://localhost:8080`.

A custom port can be supplied using the `PORT` environment variable.

## Environments
There are 4 different environment profiles. [The environment should always be explicitly specified](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments?view=aspnetcore-2.1).

### Production
_// TODO_

### Staging
The staging profile is the same as dev, but uses a publicly-accessible database with SQL authentication. This is the profile to be used with Cloud9 and Heroku. It is meant to make sure that the application is not dependent on the specifics of a given workstation.

An instance of a Staging deployment is always accessible on [Heroku](https://infobase-staging.herokuapp.com/Strata).

### Development
The development profile is the profile meant for active development. It features all available logging and uses the network database.