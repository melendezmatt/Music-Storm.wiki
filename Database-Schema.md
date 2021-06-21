# `users`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| username    | string    | not null, unique |
| email       | string | not null, unique |
| password   | binary(hashed) | not null |
| profileImage  | string |  |
| created_at | datetime | not null |
| updated-at | datetime | not null |
* unique: true on `username` and `email`

# `albums`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| userId      | integer   | not null, foreignKey|
| title       | integer   | not null            |   
| imageUrl    | string   | not null|  
| created_at  | datetime | not null |
| updated-at  | datetime | not null |
* `userId` references `users` table.


# `tracks`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| userId      | integer  | not null, foreignKey |
| albumId     | integer  | not null, foreignKey |
| title       | string   | not null             |
| trackUrl    | string   | not null             |
| created_at  | datetime | not null |
| updated-at  | datetime | not null |
* `userId` references `users` table
* `albumId` references `albums` table


# `comments`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| content     | text   | not null |
| userId      | integer | not null, foreignKey |
| trackId     | integer | not null, foreignKey |
| created_at  | datetime | not null |
| updated-at  | datetime | not null |
* `userId` references `users` table
* `trackId` references `tracks` table


