# Database Schema

## `users`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `email`      | string     |  not null, indexed, unique|
| `first_name`      | string     |  not null|
| `last_name`      | string     |  not null|
| `photo`      | string     |  |
| `contact_info`  | array     |  |
| `email_prefs`  | array     | not null |
| `payment_methods`  | jsonb     | |
| `favorite_tags`  | array     |  |
| `linked_accts`  | array     |  |
| `description`      | text     |  |
| `password_digest` |string      |   not null |
| `session_token`      | string      |   not null, indexed, unique |
| `created_at` | datetime     |   not null|
| `updated_at` | datetime      |   not null|
* index on `email, unique: true`
* index on `session_token, unique: true`


## `events`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `event_title`      | string     |  not null, indexed |
| `location` |string      |   not null |
| `meet_up_details` |text      |   not null |
| `event_date`      | date      |   not null |
| `start_time`      | integer      |   not null |
| `end_time`      | integer      |   not null |
| `event_image`      | string    |   not null |
| `event_description`      | text      |   not null |
| `add_faqs`      | boolean      |   not null, default:false |
| `faqs`      | array      |  |
| `organizer_name`      | string    |   not null |
| `organizer_id`      | integer      |   not null, foreign key |
| `organizer_description`      | text      |   not null |
| `social_link_q`      | boolean      |   not null, default: false |
| `social_links`      | array      |    |
| `event_type`      | string      |   not null |
| `event_topic`      | string      |   not null |
| `tags`      | array      |  |
| `ticket_num`      | integer      | |
| `ticket_price`      | integer      |   |
| `ticket_country`      | string      |   |
| `ticket_currency`      | string      |   |
| `refund_policy`      | integer      |   |
| `private_event`      | boolean      |   not null, default: false |
| `show_remaining_tickets`      | boolean      |   not null, default: false |
| `created_at` | datetime     |   not null|
| `updated_at` | datetime      |   not null|
* index on `[:event_title, :event_date], unique: true`
* organizer_id references `users`

## `tickets`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `event_id`      | integer     |  not null, indexed, foreign key |
| `user_id` | integer     |   not null, indexed, foreign key|
* index on `[:event_id, :user_id], unique: true`
* `user_id` references `users`
* `event_id` references `events`

## `categories`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `event_id`      | integer     |  not null, indexed, foreign key |
| `cat_name` | string     |   |
* index on `[:event_id, :cat_name], unique: true`
* `event_id` references `events`

## `tags`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `event_id`      | integer     |  not null, indexed, foreign key |
| `tag_name` | string     |   |
* index on `[:event_id, tag_name], unique: true`
* `event_id` references `events`



## `bookmarks`
| column name        | 	data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `event_id`      | integer     |  not null, indexed, foreign key |
| `user_id` | integer     |   not null, indexed, foreign key|

* index on `[:event_id, :user_id], unique: true`
* `user_id` references `users`
* `event_id` references `events`
