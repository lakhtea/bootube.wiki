# users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | int       | not null, pk              |
| username        | str       | not null, indexed, unique |
| email           | str       | not null, unique          |
| password_digest | str       | not null                  |
| session_token   | str       | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* username indexed for faster channel search

# videos
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, pk          |
| title       | str       | not null, indexed     |
| uploader_id | int       | not null, foreign key |
| description | text      | not null              |
| video_url   | str       | not null, unique      |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* uploader_id will reference users with a many-to-one relationship
* video title indexed for faster search

# likes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, pk          |
| video_id    | int       | not null, foreign key |
| liker_id    | int       | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* video_id will reference a video with a many-to-one relationship
* liker_id will reference a user with a one-to-one relationship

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

* video_id will reference a video with a many-to-one relationship
* author_id will reference a user with a many-to-one relationship