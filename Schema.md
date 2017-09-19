## Users

| Column Name     | Data Type | Details                 |
|-----------------|-----------|-------------------------|
| id         | integer   | not null,primary key    |
| username        | string    | not null,indexed,unique |
| email           | string    | not null, unique        |
| password_digest | string    | not null                |
| session_token   | string    | not null,indexed,unique |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not_null                |

## Drinks
| Column Name | Data Type | Details              |
|-------------|-----------|----------------------|
| id          | integer   | not null,primary key |
| name        | string    | not null,uniq,indexed|
| image_url   | string    | optional             |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not_null             |


## Locations 
| Column Name | Data Type | Details              |
|-------------|-----------|----------------------|
| id          | integer   | not null,primary key |
| name        | string    | not null,unique      |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not_null             |

## Reviews 
| Column Name | Data Type | Details              |
|-------------|-----------|----------------------|
| id          | integer   | not null,primary key |
| drink_id    | integer   | not null, idx, foreign key|
| location_id | integer   | not null,idx,foreign key |
| user_id     | integer   | not null,idx,foreign key |
| rating      | integer   | not null             |
| body        | text      | not null             |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not_null             |

