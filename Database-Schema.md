## users
***

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| phone_number    | string    | unique                    |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## restaurants
***


| column name  | data type | details               |
|--------------|:---------:|-----------------------|
| id           |  integer  | not null, primary key |
| name         |   string  | not null              |
| address      |   string  | not null              |
| rating       |  integer  | not null              |
| menu         |    text   | not null              |
| cuisine      |   string  | not null              |
| info         |    text   | not null              |
| phone_number |   string  | not null, unique      |
| created_at   |  datetime | not null              |
| updated_at   |  datetime | not null              |

## reservations
***


| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| id           |  integer  | not null, primary key          |
| rest_id      |   string  | not null, indexed, foreign key |
| user_id      |   string  | not null, indexed, foreign key |
| date         |    date   | not null, indexed              |
| time         |    time   | not null, indexed              |
| party_size   |  integer  | not null, indexed              |
| occasion     |   string  |                                |
| phone_number |   string  | not null                       |
| created_at   |  datetime | not null                       |
| updated_at   |  datetime | not null                       |

## reviews
***

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| id          |  integer  | not null, primary key          |
| rest_id     |   string  | not null, indexed, foreign key |
| author_id   |   string  | not null, indexed, foreign key |
| rating_id   |  integer  | not null, indexed, foreign key |
| body        |   string  | not null                       |
| recommend   |  boolean  | not null                       |

## ratings
***

| column name | data type | details                                          |
|-------------|:---------:|--------------------------------------------------|
| id          |  integer  | not null, primary key                            |
| overall     |  integer  | not null, include: [1, 2, 3, 4, 5]               |
| food        |  integer  | not null, include: [1, 2, 3, 4, 5]               |
| service     |  integer  | not null, include: [1, 2, 3, 4, 5]               |
| ambience    |  integer  | not null, include: [1, 2, 3, 4, 5]               |
| noise_level |   string  | not null, include: ["quiet", "moderate", "loud"] |