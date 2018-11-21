_This page deals exclusively with the design of the data_

The Database used is SQL Server. It is not a hard dependency and may be replaced with little difficulty. Furthermore, there can be a mix of database engines used. Entity Framework is responsible for handling all the details; both schema and querying.

# Design
The database design is complex due two featuring all 3 kinds of relationships at the same time, all the time. 
![All the tables](https://i.imgur.com/Z9B8wnu.png)

The above visual may not be immediately helpful, but it will be a good reference point once the relationships are understood. Note that this page features a non-up-to-date design of the PASS data set; while the general relationships are the same, the fields are not. 

# Hierarchical Relationships
![Hierarchy](https://i.imgur.com/PFrTHQd.png)

The first relationship, and the most important one is the hierarchical one. A single Activity contains multiple Indicator Groups, each of which contain a Life Course and so on until we reach the lowest possible unit. Each given element has a single parent and one or more children (except the extremes, obviously); this is commonly understood as a 1-M (One-to-Many) relationship.

# Translation Relationships
![Translations](https://i.imgur.com/7PqpeQJ.png)
The type of relationship between each item and it's translations is M-M (Many-To-Many). This means that a single item can have multiple translations as well as that a single translations can belong to multiple items. This method allows us to maximize the re-usage of text. This is done to allow the Infobase to support an indeterminate number of languages without ever modifying the schema. 

Roughly speaking, the Translations table would look as follows:

<table>
<thead>
<tr>
<th colspan="3">Translation</th>
</tr>
<tr>
<th>TranslationId</th>
<th>LanguageCode</th>
<th>Type</th>
<th>Text</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>EN</td>
<td>Datatool</td>
<td>Hello World</td>
</tr>
<tr>
<td>2</td>
<td>FR</td>
<td>Datatool</td>
<td>Bonjour Monde</td>
</tr>
<tr>
<td>3</td>
<td>EN</td>
<td>Datatool</td>
<td>Goodbye</td>
</tr>
<tr>
<td>4</td>
<td>FR</td>
<td>Datatool</td>
<td>Au Revoir</td>
</tr>
</tbody>
</table>

And would be leveraged using a join table for every property needing a translation (anything except numbers, really). The `Type` column is there to distinguish between variations of the same attribute. For example, the _Quick Stats_ page wants to display "Hello", while the Data tool would want to display "Good day". Separating these into separate attributes proves painful when pushed to the front-end by requiring it to work with inconsistent data. 

<table>
<thead>
<tr>
<th colspan="2">ActivityNameTranslation</th>
</tr>
<tr>
<th>ActivityId</th>
<th>TranslationId</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>1</td>
<td>2</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="2">IndicatorGroupNameTranslation</th>
</tr>
<tr>
<th>IndicatorGroupId</th>
<th>TranslationId</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>3</td>
</tr>
<tr>
<td>1</td>
<td>4</td>
</tr>
</tbody>
</table>

# Default Relationships
The last kind of relationship is a 1-1 (One-to-One). It associates parents with a single (or null) child which is to be selected if the lower level is not specified.

The default columns are constructed such that the Measure receives the ID of the first Strata under it or null if there is none under it. After that, the hierarchy is walked upwards, assigning the first ID of the bottom level to the upper level under the condition that it's default is not null.

This system is able to either guarantee that there is no dead end node in the graph or to provide a clear path from any level to the bottom-most without wasting queries. 

# From Table to Graph (To Third Normal Form)

The process to go from a table to a graph-like structure requires something more than simple normalization. Essentially, the table has to be cut up and have all set-specific info joined together. It is not a simple concept to explain and table visuals help immensely:

> Large contents, click to expand

<details>
<summary><b>Before</b></summary>
<table>
<thead>
<tr>
<th>Activity Info</th>
<th>Indicator Group Info</th>
<th>Life Course Info</th>
<th>Point Info</th>
</tr>
</thead>
<tbody>
<tr>
<td>Activity 1</td>
<td>Indicator Group 1</td>
<td>Life Course 1</td>
<td>Point 1</td>
</tr>
<tr>
<td>Activity 1</td>
<td>Indicator Group 1</td>
<td>Life Course 1</td>
<td>Point 2</td>
</tr>
<tr>
<td>Activity 1</td>
<td>Indicator Group 1</td>
<td>Life Course 2</td>
<td>Point 3</td>
</tr>
<tr>
<td>Activity 1</td>
<td>Indicator Group 1</td>
<td>Life Course 2</td>
<td>Point 4</td>
</tr>
<tr>
<td>Activity 1</td>
<td>Indicator Group 1</td>
<td>Life Course 2</td>
<td>Point 5</td>
</tr>
<tr>
<td>Activity 1</td>
<td>Indicator Group 2</td>
<td>Life Course 3</td>
<td>Point 6</td>
</tr>
<tr>
<td>Activity 1</td>
<td>Indicator Group 2</td>
<td>Life Course 3</td>
<td>Point 7</td>
</tr>
<tr>
<td>Activity 1</td>
<td>Indicator Group 2</td>
<td>Life Course 4</td>
<td>Point 8</td>
</tr>
<tr>
<td>Activity 1</td>
<td>Indicator Group 2</td>
<td>Life Course 4</td>
<td>Point 9</td>
</tr>
<tr>
<td>Activity 2</td>
<td>Indicator Group 3</td>
<td>Life Course 5</td>
<td>Point 10</td>
</tr>
<tr>
<td>Activity 2</td>
<td>Indicator Group 3</td>
<td>Life Course 5</td>
<td>Point 11</td>
</tr>
<tr>
<td>Activity 2</td>
<td>Indicator Group 3</td>
<td>Life Course 6</td>
<td>Point 12</td>
</tr>
<tr>
<td>Activity 2</td>
<td>Indicator Group 3</td>
<td>Life Course 6</td>
<td>Point 13</td>
</tr>
<tr>
<td>Activity 2</td>
<td>Indicator Group 3</td>
<td>Life Course 6</td>
<td>Point 14</td>
</tr>
<tr>
<td>Activity 2</td>
<td>Indicator Group 4</td>
<td>Life Course 7</td>
<td>Point 15</td>
</tr>
<tr>
<td>Activity 2</td>
<td>Indicator Group 4</td>
<td>Life Course 7</td>
<td>Point 16</td>
</tr>
<tr>
<td>Activity 2</td>
<td>Indicator Group 4</td>
<td>Life Course 8</td>
<td>Point 17</td>
</tr>
<tr>
<td>Activity 2</td>
<td>Indicator Group 4</td>
<td>Life Course 8</td>
<td>Point 18</td>
</tr>
</tbody>
</table>
</details>

<details>
<summary><b>After</b></summary>
<table>
<thead>
<tr>
<th>Activity Info</th>
<th>Indicator Group Info</th>
<th>Life Course Info</th>
<th>Point Info</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="9">Activity 1</td>
<td rowspan="5">Indicator Group 1</td>
<td rowspan="2">Life Course 1</td>
<td>Point 1</td>
</tr>
<tr>
<td>Point 2</td>
</tr>
<tr>
<td rowspan="3">Life Course 2</td>
<td>Point 3</td>
</tr>
<tr>
<td>Point 4</td>
</tr>
<tr>
<td>Point 5</td>
</tr>
<tr>
<td rowspan="4">Indicator Group 2</td>
<td rowspan="2">Life Course 3</td>
<td>Point 6</td>
</tr>
<tr>
<td>Point 7</td>
</tr>
<tr>
<td rowspan="2">Life Course 4</td>
<td>Point 8</td>
</tr>
<tr>
<td>Point 9</td>
</tr>
<tr>
<td rowspan="9">Activity 2</td>
<td rowspan="5">Indicator Group 3</td>
<td rowspan="2">Life Course 5</td>
<td>Point 10</td>
</tr>
<tr>
<td>Point 11</td>
</tr>
<tr>
<td rowspan="3">Life Course 6</td>
<td>Point 12</td>
</tr>
<tr>
<td>Point 13</td>
</tr>
<tr>
<td>Point 14</td>
</tr>
<tr>
<td rowspan="4">Indicator Group 4</td>
<td rowspan="2">Life Course 7</td>
<td>Point 15</td>
</tr>
<tr>
<td>Point 16</td>
</tr>
<tr>
<td rowspan="2">Life Course 8</td>
<td>Point 17</td>
</tr>
<tr>
<td>Point 18</td>
</tr>
</tbody>
</table>
</details>

The first table would be stored exactly as you see it while the latter would be spread out over multiple tables:

<table>
<thead>
<tr>
<th colspan="2">Activity</th>
</tr>
<tr>
<th>ActivityID</th>
<th>Activity Info</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>....</td>
</tr>
<tr>
<td>2</td>
<td>....</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="3">Indicator Group</th>
</tr>
<tr>
<th>ActivityID</th>
<th>IndicatorGroupId</th>
<th>Indicator Group Info</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>1</td>
<td>....</td>
</tr>
<tr>
<td>1</td>
<td>2</td>
<td>....</td>
</tr>
<tr>
<td>2</td>
<td>3</td>
<td>....</td>
</tr>
<tr>
<td>2</td>
<td>4</td>
<td>....</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="3">Life Course</th>
</tr>
<tr>
<th>IndicatorGroupId</th>
<th>LifeCourseId</th>
<th>Life Course Info</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>1</td>
<td>....</td>
</tr>
<tr>
<td>1</td>
<td>2</td>
<td>....</td>
</tr>
<tr>
<td>2</td>
<td>3</td>
<td>....</td>
</tr>
<tr>
<td>2</td>
<td>4</td>
<td>....</td>
</tr>
<tr>
<td>3</td>
<td>5</td>
<td>....</td>
</tr>
<tr>
<td>3</td>
<td>6</td>
<td>....</td>
</tr>
<tr>
<td>4</td>
<td>7</td>
<td>....</td>
</tr>
<tr>
<td>4</td>
<td>8</td>
<td>....</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th colspan="3">Point</th>
</tr>
<tr>
<th>LifeCourseId</th>
<th>PointId</th>
<th>Point Info</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>1</td>
<td>....</td>
</tr>
<tr>
<td>1</td>
<td>2</td>
<td>....</td>
</tr>
<tr>
<td>2</td>
<td>3</td>
<td>....</td>
</tr>
<tr>
<td>2</td>
<td>4</td>
<td>....</td>
</tr>
<tr>
<td colspan="3">-snip-</td>
</tr>
<tr>
<td>8</td>
<td>18</td>
<td>....</td>
</tr>
</tbody>
</table>

Each point also features a _Display_ property which is either 0, 1 or 2: 1 means it is a total population average within the strata (the horizontal line across the bars), 2 means that it is the population average across the measure (Displayed in Quick Stats) as well as naturally being the average within its strata.

The "Info" columns can in effect be any number of columns, they are usually used to store purely numeric data.