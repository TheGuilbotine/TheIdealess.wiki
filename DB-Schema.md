![](https://github.com/TheGuilbotine/TheIdealess/blob/main/photos/updated-db-schema.png)


# Data Schema

## Users
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| username | string | not null |
| email | string | not null, indexed, unique |
| hashedPassword | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Indexes**
__Users__ PK Yes, Unique Yes

**Constraints**
__email__ Unique(email)

**Sequelize Associations**
hasMany Lists


## Lists
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| listName | string | not null |
| userId  | integer | not null, FK |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Indexes**
__Lists__ PK Yes, Unique Yes

**Constraints**
__userId__ FK Yes references Users(id)

**Sequelize Associations**
hasMany Tasks
belongsTo Users

## TaskTypes
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| taskType | string | not null |
| location | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Indexes**
__TaskTypes__ PK Yes, Unique Yes

**Sequelize Associations**
hasMany Tasks

## Tasks
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| taskName | string | not null |
| note | text |         |
| due Date | date |         |
| isCompleted | boolean | not null, default false |
| listId | integer | not null, FK |
| taskTypeId | integer | not null, FK |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Indexes**
__Tasks__ PK Yes, Unique Yes

**Constraints**
__listId__ FK Yes references Lists(id)
__taskTypeId__ FK Yes references TaskTypes(id)

**Sequelize Associations**
belongsTo Lists
belongsTo TaskTypes
belongsToMany Tags through TagJoins


## Tags
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| name | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Indexes**
__Tags__ PK Yes, Unique Yes

**Constraints**
__taskID__ FK Yes references Tasks(id)

**Sequelize Associations**
belongsToMany Tasks through TagJoins

## TagJoins
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| tagId | integer| not null, FK |
| taskId | integer | not null, FK |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Indexes**
__Tags__ PK Yes, Unique Yes

**Constraints**
__taskID__ FK Yes references Tasks(id)
__tagIs__ FK Yes references Tags(id)