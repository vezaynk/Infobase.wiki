To be fully productive with the Infobase project, one must be acquainted with the stack used. This page is closer to an enumeration of technologies used than anything else. The technologies will have a page added for them if further information is needed.

# Front-End
## Web Experience Toolkit
[WET](https://wet-boew.github.io/v4.0-ci/index-en.html) is a project headed by the Canadian government to ensure that all canada.ca websites are, amongst other things:
 - Accessible
 - Share a common "look and feel"
 - Work on mobile devices as well as desktops

The toolkit is built around [Bootstrap 4](https://getbootstrap.com/docs/4.0/getting-started/introduction/). For the uninitiated, the recommended approach to get productive with it is by first learning Bootstrap 4 and then looking up WET utilities as needed. 

## React
[React](https://reactjs.org/) is used anytime there is a data-driven interface. There exist a plethora of tutorials around it. It is a fundamentally simple technology but a strong JavaScript (ES6) background is needed.

## Redux
[Redux](https://redux.js.org/) is the de facto store layer in the React ecosystem. While it can be replaced using the new React Context API for our purposes, thinking in Redux is easier as the rendering and the state management become strongly decoupled and communicate only through explicit channels.

## Flow
[Flow](https://flow.org/) is a static type checker for JavaScript which integrates nicely with React. It catches errors early during develop-time. Ideally, the code-base will eventually reach 100% code coverage with Flow, but any amount is good.

## D3
[D3.js](https://d3js.org/) is PHAC's defacto choice for building any sort of visualizations. It must be used for any sort of visualizations lest this section get any longer.

# Back-End
## MVC
The back-end is built entirely using [ASP.NET MVC](https://www.asp.net/mvc). Learning it's internals is unnecessary for simple maintenance work, but may be helpful when adding new functionality.

## C#
The back-end is written using .NET's C#. It is in essence a nicer Java with slightly different conventions.

## Entity Framework
[Entity Framework](https://docs.microsoft.com/en-us/ef/core/) is the standard-issue ORM which is used in any sort of database-backed back-ends.

## ReactJS.NET
[ReactJS.NET](https://reactjs.net/) is Facebook's solution to server-side rendering React in .NET. It's documentation is lacking, aim to base yourself off existing code.

## .NET Core
All of the above is powered by .NET Core which is a variant of the .NET Framework which is not limited to running in Windows.

# Database
## SQL Server
The aforementioned database is [Microsoft's SQL Server](https://www.microsoft.com/en-ca/sql-server/sql-server-2017). It supports the standardized SQL syntax and can be learned in an afternoon. Knowing it is unnecessary as Entity Framework handles generating all the actual queries for you.

## Alternatives
There is a few dozen alternatives to SQL Server which are probably just as good for this use-case such as MySQL or PostgreSQL. Entity Framework aims to be database-agnostic. If there would be a reason to switch database providers, the only difficulty would be re-writing the import scripts.

# Building
## Webpack
The only real building tool outside of what .NET does automatically is [Webpack 4](https://webpack.js.org/). Knowing how to configure it is completely unnecessary, the only thing that matters is to know what it does and how to run it. There is very little reason for the configuration to change.

## Babel
[Babel](https://babeljs.io/) is just there to do things Webpack cannot do on it's own, mainly stripping out Flow's typings.