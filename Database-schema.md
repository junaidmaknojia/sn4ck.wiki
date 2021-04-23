[DrawSQL Diagram](https://drawsql.app/appacademy-7/diagrams/snack#)

## `users`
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

## `channels`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| type | varchar(50) | not null |
| title | varchar(255) | not null |
| userId | integer | nullable foreign key references `Users` (many-to-one relationship) |
| created_at | date | not null |
| updated_at | date | not null |

## `messages`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| body | text | not null |
| channel_id | integer | not null, foreign key references `channels` (many-to-one relationship) |
| user_id | integer | not null, foreign key references `users` (many-to-one relationship) |
| created_at | date | not null |
| updated_at | date | not null |

## `reactions`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| type | varchar(100) | not null|
| user_id | integer | not null, foreign key references `users` (many-to-one relationship) |
| message_id | integer | not null, foreign key references `users` (many-to-one relationship) |
| created_at | date | not null |
| updated_at | date | not null |

## `channel_users`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key references `users` (one-to-one relationship) |
| channel_id | integer | not null, foreign key references `channels` (one-to-one relationship) |
| created-at | date | not null |
| updated-at | date | not null |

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
