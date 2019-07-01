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
| phone_number    | string    | unique                    |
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
| rating       |  integer  | not null              |
| menu_link    |   string  | not null              |
| cuisine      |   string  | not null              |
| details      |    text   | not null              |
| phone_number |   string  | not null, unique      |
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
| date         |    date   | not null, indexed              |
| time         |    time   | not null, indexed              |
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
| rating_id   |  integer  | not null, indexed, foreign key |
| body        |   string  | not null                       |
| recommend   |  boolean  | not null                       |
* index on `rest_id`
* index on `author_id`
* index on `rating_id`
* belongs_to `restaurants`
* belongs_to `users`
* has_one `rating`
* has_many `tags`

## `ratings`
***

| column name | data type | details                                          |
|-------------|:---------:|--------------------------------------------------|
| id          |  integer  | not null, primary key                            |
| overall     |  integer  | not null, include: [1, 2, 3, 4, 5]               |
| food        |  integer  | not null, include: [1, 2, 3, 4, 5]               |
| service     |  integer  | not null, include: [1, 2, 3, 4, 5]               |
| ambience    |  integer  | not null, include: [1, 2, 3, 4, 5]               |
| noise_level |   string  | not null, include: ["quiet", "moderate", "loud"] |
* belongs_to `review`

## `tags`
***

| column name | data type | details                                          |
|-------------|:---------:|--------------------------------------------------|
| id          |  integer  | not null, primary key                            |
| body        |  string   | not null                                         |
* belongs_to `review`

## `favorites`
***

| column name | data type | details                                          |
|-------------|:---------:|--------------------------------------------------|
| id          |  integer  | not null, primary key                            |
| user_id     |  integer  | not null, indexed                                |
| rest_id     |  integer  | not null, indexed                                |
* index on `user_id`
* index on `rest_id`
* belongs_to `user`