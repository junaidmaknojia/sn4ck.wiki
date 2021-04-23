[DrawSQL Diagram](https://drawsql.app/appacademy-7/diagrams/snack#)

## `Users`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| first_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| email | varchar | not null, unique |
| hashed_password | varchar(255) | not null |
| picture_url | varchar | nullable |
| created_at | date | not null |
| updated_at | date | not null |

## `Channels`
| column name | data type | details |
| :- | :- | :- |
| type | varchar(50) | not null |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Tags`
| column name | data type | details |
| :- | :- | :- |
| name | varchar(25) | not null |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) | ??
| createdAt | date | not null |
| updatedAt | date | not null |

## `Contacts`
| column name | data type | details |
| :- | :- | :- |
| userId | integer | not null, foreign key references `Users` (one-to-many relationship) |
| contactId | integer | not null, foreign key references `Users` (one-to-many relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `TaskToTags`
| column name | data type | details |
| :- | :- | :- |
| taskId | integer | not null, foreign key references `Tasks` (one-to-many relationship) |
| tagId | integer | not null, foreign key references `Tags` (one-to-many relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Tasks`
| column name | data type | details |
| :- | :- | :- |
| name | varchar(100) | not null |
| startDate | date |  |
| dueDate | date |  |
| priority | integer |  |
| estimate | integer | (in minutes) |
| listId | integer | not null, foreign key references `Lists` (many-to-one relationship) |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| giveToId | integer |foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Notes`
| column name | data type | details
| :- | :- | :- |
| id | int | not null, primary key |
| note | text | 
| taskId | integer | not null, foreign key references `Tasks` (many-to-one relationship) |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |