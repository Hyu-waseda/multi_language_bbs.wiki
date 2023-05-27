# DB関連

今は検討段階

今後、随時編集していく

## Users (User Table)

| Column       | Data Type      |
|--------------|---------------|
| UserID       | INT (Primary Key, AUTO_INCREMENT) |
| Username     | VARCHAR(255)  |
| Email        | VARCHAR(255)  |
| Password     | VARCHAR(255)  |
| Other User Information | Any data type (add as needed) |

## Threads (Thread Table)

| Column                  | Data Type                            |
|-------------------------|--------------------------------------|
| ThreadID                | INT (Primary Key, AUTO_INCREMENT)     |
| Title                   | VARCHAR(255)                         |
| CreatedAt               | TIMESTAMP                            |
| UpdatedAt               | TIMESTAMP                            |
| UserID                  | INT (Foreign Key, references UserID in Users table) |
| Content                 | LONGTEXT (or appropriate text type)            |
| Language                | VARCHAR(2)                                    |
| Views                   | INT                                           |
| Likes                   | INT                                           |
| Tags                    | VARCHAR(255) (or appropriate text type)        |
| CategoryID              | INT (Foreign Key, references CategoryID in Categories table) |
| ImageURL                | VARCHAR(255) (or appropriate text type) |
| Other Thread Information | Any data type (add as needed)         |

## Comments (Comment Table)

| Column       | Data Type                                   |
|--------------|---------------------------------------------|
| CommentID    | INT (Primary Key, AUTO_INCREMENT)            |
| ThreadID     | INT (Foreign Key, references ThreadID in threads table) |
| UserID       | INT (Foreign Key, references UserID in users table) |
| Content      | TEXT                                        |
| CreatedAt    | TIMESTAMP                                   |
| UpdatedAt    | TIMESTAMP                                   |
| Likes                   | INT  
| Other Comment Information | Any data type (add as needed) |

