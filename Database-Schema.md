[DB Schema](https://drive.google.com/file/d/1XpPEoL8-Nw98Ng5Rgik3njwU5AEkhY2W/view?usp=sharing)

## Users
| Column name    | Data type    | Details               |
|----------------|--------------|-----------------------|
| id             | int          | not null, primary key |
| username       | string       | not null, unique      |
| email          | string       | not null, unique      |
| hashedPassword | string       | not null              |
| created_at     | datetime     | not null              |
| updated_at     | datetime     | not null              |

## Profiles
| Column name    | Data type    | Details               |
|----------------|--------------|-----------------------|
| id             | int          | not null, primary key |
| name           | string       | not null              |
| description    | text         | not null              |
| imageUrl       | string       |                       |
| soundUrl       | string       |                       |
| rating         | int          |                       |
| category       | string       | not null              |
| userId         | int          | not null, foreign key |
| created_at     | datetime     | not null              |
| updated_at     | datetime     | not null              |

## Comments
| Column name    | Data type    | Details               |
|----------------|--------------|-----------------------|
| id             | int          | not null, primary key |
| comment        | text         | not null              |
| rating         | int          | not null              |
| imageUrl       | string       |                       |
| profileId      | int          | not null, foreign key |
| userId         | int          | not null, foreign key |
| created_at     | datetime     | not null              |
| updated_at     | datetime     | not null              |

