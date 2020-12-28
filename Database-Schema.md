The schema for PostgresQL using Sequelize ORM

<img src="https://github.com/AnnaBullard/what-u-wanna-do/blob/master/wiki/DatabaseSchema.png" alt="Database Schema" height="500"/>

## `Users`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|username|string(50)|4-50 chars, unique, not null|
|email|string(256)|3-256 chars, unique, not null|
|hashedPassword|binary|60 chars, bcrypt, not null|
|createdAt|date||
|updatedAt|date||
- Sequelize hasMany `Experiences` association
- Sequelize hasMany `Bookings` association
- **Bonus:** Sequelize belongsToMany `Users` association through `Dialogs` as `FirstUser` and as `SecondUser`

## `States`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|name|string(14)|not null|
|abb|string(2)|not null|
|createdAt|date||
|updatedAt|date||
- Sequelize hasMany `Locations` association

## `Locations`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|address1|string(500)|not null|
|address2|string(255)||
|city|string(255)|not null|
|stateId|integer| FK "States" table, not null|
|zip|string(10)|not null|
|lat|float(10,6)|not null|
|lng|float(10,6)|not null|
|createdAt|date||
|updatedAt|date||
- Sequelize belongsTo `States` association
- Sequelize hasMany `Experiences` association

## `Experiences`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|title|string(255)|not null|
|description|text||
|max|integer|min 1, not null|
|duration|integer|min 1|
|currentPrice|number(10,2)|not null|
|locationId|integer|FK "Locations" table, not null|
|createdAt|date||
|updatedAt|date||
- Sequelize belongsTo `Users` association
- Sequelize belongsTo `Locations` association
- Sequelize hasMany `Bookings` association
- **Bonus:** Sequelize belongsToMany `Tags` through `ExperiencesTags` association

## `Statuses`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|label|string(9)|not null|
|createdAt|date||
|updatedAt|date||
- Sequelize hasMany `Bookings` association

## `Bookings`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|experienceId|integer|FK "Experiences" table|
|date|date|not null|
|time|time|not null|
|currentPrice|number(10,2)||
|userId|integer|FK "Users" table|
|statusId|integer|FK "Statuses table, not null|
|rate|integer|min = 1, max = 5|
|createdAt|date||
|updatedAt|date||
- Sequelize belongsTo `Users` association
- Sequelize belongsTo `Experiences` association
- Sequelize belongsTo `Statuses` association
- Sequelize hasMany `Reviews` association

## `Reviews`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|bookingId|integer|FK "Bookings" table, not null|
|message|text|not null|
|userId|integer|FK "Users" table|
|createdAt|date||
|updatedAt|date||
- Sequelize belongsTo `Bookings` association

# [Bonus 6](https://github.com/AnnaBullard/what-u-wanna-do/wiki/MVP-Feature-List#6-bonus-dialogs):
## `Dialogs`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|firstUserId|integer|FK "Users" table, not null|
|secondUserId|integer|FK "Users" table, not null|
|createdAt|date||
|updatedAt|date||

## `Messages`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|dialogId|integer|FK "Dialogs" table, not null|
|message|string(255)|not null|
|createdAt|date||
|updatedAt|date||
- Sequelize belongsTo `Dialogs` association

# [Bonus 8](https://github.com/AnnaBullard/what-u-wanna-do/wiki/MVP-Feature-List#8-bonus-tags):
## `Tags`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|label|string(30)|not null|
|createdAt|date||
|updatedAt|date||
- Sequelize belongsToMany `Experiences` through `ExperiencesTags` association

## `ExperiencesTags`
|column name|data type|details|
|-----------|---------|-------|
|id|serial|PK|
|experienceId|integer|FK "Experiences" table|
|tagId|integer|FK "Tags" table|
|createdAt|date||
|updatedAt|date||