## Users
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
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
| `phone_number`  | integer       |                           |
| `website`       | string        |                           |
| `cost`          | integer       | not null                  |
| `open`          | string        | not null                  |
| `close`         | string        | not null                  |
| `createdAt`     | datetime      | not null                  |
| `updatedAt`     | datetime      | not null                  |

* business has many reviews


## reviews 
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `review_body`   | string        | not null                       |
| `rating`        | integer       | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `business_id`   | integer       | not null, indexed, foreign key |
| `createdAt`     | datetime      | not null                       |
| `updatedAt`     | datetime      | not null                       |

* review belongs to a user
* review belongs to a business

