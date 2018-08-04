The modularity of the system allows work to be done without understand the system as a whole. The back-end does not require database knowledge and the front-end does not require back-end knowledge, though it may be helpful in both cases. Regardless of the area which you are working on, it is indeed necessary to have a working deployment.

# Importing the Repository
While you may be able to find a copy of this project laying around on a shared drive, it is recommended that you instead clone this repository using git and upstream your changes once in a while.

If you are unfamiliar with how git works, please refer to [the official manual](https://git-scm.com/doc).

# Retrieving NuGet Dependencies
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

# Install NPM Dependencies
The front-end requires a number of JavaScript packages which can be installed through npm:

```
>> npm install
```

# Setup Flow Type-Checking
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

# Building Bundles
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