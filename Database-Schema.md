![db schema](https://i.gyazo.com/c631f04316fee85e36cf13aa9c27c48c.png)
# Database Schema

## Users
| column name | Data Type   | constraints
| ----------- | ----------- |------------
|     id      |    integer  |  not null, Primary Key
|      email  |   string(50)| not null , unique
| firstName   | string(50)  | not null
| lastName    | string(50)  | not null
|Date of Birth| Date        | not null
|hashedPassword|string binary|not null
|avatar       | string(360) |
|username|   string(50)  | not null
|description| text | 

* A user **hasMany** bookmarks
* A user **hasMany** tickets
* A user **hasMany** events

## Events
| column name | Data Type   | constraints
| ----------- | ----------- |------------
| id          |    integer         | not null, Primary Key
| userId            |      integer       | not null
| categoryId   | integer    | not null
|title  |  string(100) | not null
|description| text | not null
|start date | date | not null
|end date | date | not null
|location| integer | not null
| price | integer | not null
| capacity | integer| not null
|age limit | integer | not null
* An event **belongsTo** a host
* An event **hasMany** tickets
* An event **belongsTo** a user
* An event **belongsTo** a category
* An event **belongsTo** a bookmark

## Tickets
| column name | Data Type   | constraints
| ----------- | ----------- |------------
|id  | integer | not null, Primary Key
| userId | integer| not null
|eventId | integer | not null

* A ticket **belongsTo** a user
* A ticket **belongsTo** an event

## Bookmarks
| column name | Data Type   | constraints
| ----------- | ----------- |------------
| id   | integer | not null, Primary Key
| userId | integer | not null
|eventId | integer | not null

* A bookmark **belongsTo** a user
* A bookmark **hasOne** event

## Categories
| column name | Data Type   | constraints
| ----------- | ----------- |------------
| id   | integer | not null, Primary Key
| type| string(50) | not null
| eventId |integer| not null
* A category **hasMany** events
