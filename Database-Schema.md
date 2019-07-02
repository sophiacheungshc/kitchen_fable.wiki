## `users`
***

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| location        | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many `reservations`
* has_many `reviews`
* has_many `favorites`

## `restaurants`
***

| column name  | data type | details               |
|--------------|:---------:|-----------------------|
| id           |  integer  | not null, primary key |
| name         |   string  | not null              |
| address      |   string  | not null              |
| location     |   string  | not null              |
| phone_number |   string  | not null, unique      |
| cuisine      |   string  | not null              |
| menu         |   string  | not null              |
| hours        |    text   | not null              |
| dress_code   |   string  | not null              |
| exec_chef    |   string  | not null              |
| description  |    text   | not null              |
| created_at   |  datetime | not null              |
| updated_at   |  datetime | not null              |
* has_many `reservations`
* has_many `reviews`
* has_many `tags` through `reviews`

## `reservations`
***

| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| id           |  integer  | not null, primary key          |
| rest_id      |   string  | not null, indexed, foreign key |
| user_id      |   string  | not null, indexed, foreign key |
| time         |    time   | not null, indexed              |
| date         |    date   | not null, indexed              |
| party_size   |  integer  | not null, indexed              |
| occasion     |   string  |                                |
| phone_number |   string  | not null                       |
| created_at   |  datetime | not null                       |
| updated_at   |  datetime | not null                       |
* index on `rest_id`
* index on `user_id`
* index on `date`
* index on `time`
* index on `party_size`
* belongs_to `restaurants`
* belongs_to `users`

## `reviews`
***

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| id          |  integer  | not null, primary key          |
| rest_id     |   string  | not null, indexed, foreign key |
| author_id   |   string  | not null, indexed, foreign key |
| overall     |  integer  | not null                       |
| food        |  integer  | not null                       |
| ambience    |  integer  | not null                       |
| service     |  integer  | not null                       |
| recommend   |  boolean  | not null                       |
| body        |   string  | not null                       |
| created_at   |  datetime | not null                       |
| updated_at   |  datetime | not null                       |
* index on `rest_id`
* index on `author_id`
* belongs_to `restaurants`
* belongs_to `users`
* has_many `tags`

## `tags`
***

| column name | data type | details                                          |
|-------------|:---------:|--------------------------------------------------|
| id          |  integer  | not null, primary key                            |
| review_id   |  integer  | not null, indexed, foreign key                   |
| body        |  string   | not null                                         |
| created_at   |  datetime | not null                                        |
| updated_at   |  datetime | not null                                        |
* belongs_to `review`

## `favorites`
***

| column name | data type | details                                          |
|-------------|:---------:|--------------------------------------------------|
| id          |  integer  | not null, primary key                            |
| user_id     |  integer  | not null, indexed, foreign key                   |
| rest_id     |  integer  | not null, indexed, foreign key                   |
| created_at   |  datetime | not null                                        |
| updated_at   |  datetime | not null                                        |
* index on `user_id`
* index on `rest_id`
* belongs_to `user`