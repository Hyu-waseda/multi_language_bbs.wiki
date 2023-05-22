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

| Column       | Data Type      |
|--------------|---------------|
| ThreadID     | INT (Primary Key, AUTO_INCREMENT) |
| Title        | VARCHAR(255)  |
| PostDate     | DATETIME      |
| UserID       | INT (Foreign Key, references UserID in Users table) |
| Other Thread Information | Any data type (add as needed) |

## Comments (Comment Table)

| Column       | Data Type      |
|--------------|---------------|
| CommentID    | INT (Primary Key, AUTO_INCREMENT) |
| Body         | VARCHAR(255)  |
| PostDate     | DATETIME      |
| UserID       | INT (Foreign Key, references UserID in Users table) |
| ThreadID     | INT (Foreign Key, references ThreadID in Threads table) |
| Other Comment Information | Any data type (add as needed) |

## Likes (Like Table)

| Column       | Data Type      |
|--------------|---------------|
| LikeID       | INT (Primary Key, AUTO_INCREMENT) |
| UserID       | INT (Foreign Key, references UserID in Users table) |
| CommentID    | INT (Foreign Key, references CommentID in Comments table) |
| Other Like Information | Any data type (add as needed) |
