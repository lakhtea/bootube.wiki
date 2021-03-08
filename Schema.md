# users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | int       | not null, pk              |
| username        | str       | not null, indexed, unique |
| password_digest | str       | not null                  |
| session_token   | str       | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
# videos
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, pk          |
| title       | str       | not null              |
| uploader_id | int       | not null, foreign key |
| description | text      | not null              |
| video_url   | str       | not null, unique      |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
# likes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, pk          |
| video_id    | int       | not null, foreign key |
| liker_id    | int       | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
# comments
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| id                | int       | not null, pk          |
| video_id          | int       | not null, foreign key |
| author_id         | int       | not null, foreign key |
| body              | text      | not null              |
| parent_comment_id | int       | optional              |
| created_at        | datetime  | not null              |
| updated_at        | datetime  | not null              |