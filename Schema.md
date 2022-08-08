## Users
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* user has many reviews


## Business
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `name`          | string        | not null, indexed, unique |
| `address`       | string        | not null                  |
| `city`          | string        | not null                  |
| `state`         | string        | not null                  |
| `zip_code`      | string        | not null                  |
| `phone_number`  | string        |                           |
| `website`       | string        |                           |
| `cost`          | string        | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* business has many reviews


## reviews 
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `body`          | string        | not null                       |
| `rating`        | integer       | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `business_id`   | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* review belongs to a user
* review belongs to a business

