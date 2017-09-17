## Usesrs

| Column Name     | Data Type | Details                 |
|-----------------|-----------|-------------------------|
| user_id         | integer   | not null,primary key    |
| username        | string    | not null,indexed,unique |
| email           | string    | not null, unique        |
| password_digest | string    | not null                |
| session_token   | string    | not null,indexed,unique |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not_null                |