![DataBase Schema connections](https://github.com/TheGuilbotine/TheIdealess/blob/main/db-schema.png)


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


## Tags
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| name | string | not null |
| value | string | not null |
| taskId | integer | not null, FK |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Indexes**
__Tags__ PK Yes, Unique Yes

**Constraints**
__taskID__ FK Yes references Tasks(id)

**Sequelize Associations**
belongsTo Tasks


NOTES:
---------------------------------------------------------------------------------------
//// -- LEVEL 1
//// -- Tables and References

// Creating tables
Table Users {
  id int [pk, increment] // auto-increment
  username string
  firstName string
  lastName string
  email string
  hashedPassword string
  created_at timestamp
  updated_at timestamp
}

Table Lists {
  id int [pk, increment]
  listName string
  userId int
  created_at timestamp
  updated_at timestamp
 }

// Creating references
// You can also define relaionship separately
// > many-to-one; < one-to-many; - one-to-one
Ref: Lists.userId > Users.id  

//----------------------------------------------//

//// -- LEVEL 2
//// -- Adding column settings

Table Tasks {
  id int [pk, increment]
  taskName string
  note text
  dueDate datetime
  isCompleted boolean
  listId int
  taskTypeId int
  created_at timestamp
  updated_at timestamp
}

Ref: Tasks.listId > Lists.id
Ref: Tasks.taskTypeId > TaskTypes.id

Table TaskTypes {
  id int [pk, increment] // primary key
  taskType string // one of three things
  created_at timestamp
  updated_at timestamp
}

Table Tags {
  id int [pk]
  name string
  value string
  taskId int
}
Ref: Tags.taskId > Tasks.id
