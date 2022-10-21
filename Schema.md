### Database Schema

## users

| Column Name  | Data Type | Details |
| ------------- | ------------- | --------- |
| `email`  | string  | not null, indexed, unique |
| `id`  | integer  | primary key|
| `password_digest`  | string  | not null |
| `first_name`  | string  | not null |
| `last_name`  | string  | not null |
| `session_token`  | string  | not null, indexed, unique |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
| `zip`  | integer | not null |

- has many `reviews`

## reviews
| Column Name  | Data Type | Details |
| ------------- | ------------- | --------- |
| `body`  | string  | not null |
| `business_id`  | integer  | not null, indexed |
| `user_id`  | integer | not null, indexed |
| `id`  | string  | primary key |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

- belongs_to user

## businesses
| Column Name  | Data Type | Details |
| ------------- | ------------- | --------- |
| `id`  | string  | primary key |
| `zip`  | integer | not null |
| `name`  | string  | not null |
| `phone_number`  | integer  | |
| `website`  | string  | |
| `street_address`  | string  | not null |
| `city` | string  | not null |
| `state` | string  | not null |
| `business_type`  | string  | not null |
| `lat`  | float| not null |
| `lng`  | float| not null |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |

