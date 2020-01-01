`Users`

| Column Name        | Datatype |Details                   |
| :-------------   |:-----------:| :-----                  |
| id              | integer     | not null, primary key    |
| username        | string      | not null, unique, indexed|
| email           | string      | not null, unique, indexed|
| password_digest | string      | not null                 |
| session_token   | string      | not null, indexed, unique|
| created_at      | datetime    | not null                 |
| updated_at      | datetime    | not null                 |

`Users`

| Column Name        | Datatype |Details                   |
| :-------------   |:-----------:| :-----                  |
| id              | integer     | not null, primary key    |
| username        | string      | not null, unique, indexed|
| email           | string      | not null, unique, indexed|
| password_digest | string      | not null                 |
| session_token   | string      | not null, indexed, unique|
| created_at      | datetime    | not null                 |
| updated_at      | datetime    | not null                 |