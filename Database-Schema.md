## Users
| Column name    | Data type    | Details               |
|----------------|--------------|-----------------------|
| id             | int          | not null, primary key |
| username       | string       | not null, unique      |
| email          | string       | not null, unique      |
| hashedPassword | string       | not null              |
| created_at     | datetime     | not null              |
 