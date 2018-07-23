The Database used is SQL Server. It is not a hard dependency and may be replaced with little difficulty. Furthermore, there can be a mix of database engines used. Entity Framework is responsible for handling all the details; both schema and querying.

# Design
The database design is complex due two featuring 2 kinds of relationships at the same time, all the time. 
![All the tables](https://i.imgur.com/Z9B8wnu.png)

The above visual may not be helpful, but it will be a good reference point once the relationships are understood. This page features the PASS data set, other data sets will may have minor differences.

# Hierarchical Relationships
![Hierarchy](https://i.imgur.com/PFrTHQd.png)

The first relationship, and the most important one is the hierarchical one. A single Activity contains multiple Indicator Groups, each of which contain a Life Course and so on until we reach the point. Each given element has a single parent and one or more children (except the extremes, obviously).

# Translation Relationships
TODO

# From Table to Graph

I hope that my (lack of) drawing skills does not make the illustration lose meaning. Think of the process as cutting the table at each level. This approach cleanly isolates each child to only a single parent.

[Add White Board Drawing]()