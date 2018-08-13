Understanding and internalizing the separation of concerns paradigm is essential to avoiding problems down the line. This document outlines where data should be stored in the simplest way possible.

# Database
The only data which belongs in the database is data which comes from the Excel sheets. _Everything_ else belongs elsewhere.  
There is simply no good reason to store non-relational data which doesn't change in a database.

# React
React is even simpler than the database, it stores _no_ data; **none**! It should not even store text. The only "data" which may be placed into React are JSX tags. Absolutely everything else is taken or derived from data which is fed into it either from an API or by ReactJS.NET.

This must be adhered to unconditionally as breaking this paradigm will inevitably lead to internationalization difficulties.

Furthermore, no two components must be accomplishing similar tasks. If such a situation occurs, a new component which encompasses all needs must be created.

# Razor
Razor stores all static text within `@if` or `@switch` statements for different languages and feeds in appropriate data into React.

# MVC Controller
The controller only serves to connect the views to the database. It provides an escape-hatch from the rigid data flow by putting arbitrary data into `ViewData`. If at any point you need to pass data to the view which is neither possible to insert into the model nor possible to store within Razor, it may be used. Such situations are rare and would warrant modifying the core if they become an issue.