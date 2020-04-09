# Database Schema

##  `users`
| **Column Name** | **Data Type** | **Details** |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `mod_status` | boolean | not null, default: false |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index on `email, unique: true`
- index on `session_token, unique: true`

---

## `routes`
| **Column Name** | **Data Type** | **Details** |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `difficulty` | string | not null, indexed |
| `pitches` | integer | not null, indexed |
| `route_type` | string | not null, indexed |
| `area_id` | integer | not null, indexed |
| `elevation` | integer | not null |
| `name` | string | not null |
| `description` | string | not null |
| `protection` | string | not null |
| `shared_by` | id | not null, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index on `difficulty`, to aid search
- index on `route_type`, to aid search
- index on `area_id`, to aid search
- index on `pitches`, to aid search

---

## `route_moderators`
| **Column Name** | **Data Type** | **Details** |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `route_id` | integer | not null, foreign key |
| `mod_id` | integer | not null, foreign key |
- joins table connecting routes to their moderators
- index on `route_id`
- index on `mod_id`

---

## `areas`
| **Column Name** | **Data Type** | **Details** |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `parent_id` | integer | indexed, foreign key |
| `name` | string | not null |
| `description` | string | not null |
| `lat` | float | not null |
| `lng` | float | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `parent_id` is self referential 
- index on `parent_id`

---

## `photos`
| **Column Name** | **Data Type** | **Details** |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `route_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `user_id` references `users`
- `route_id` references `routes`
- index on `user_id`
- index on `route_id`

---

## `comments`
| **Column Name** | **Data Type** | **Details** |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `user_id` | string | not null, foreign_key |
| `body` | string | not null |
| `commentable_type` | string | not null |
| `commentable_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `user_id` references `users`
- polymorphic association: `commentable_type` references `routes` or `photos`
- polymorphic association: `commentable_id` references the id of `routes` or `photos`

---

## `ratings`
| **Column Name** | **Data Type** | **Details** |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `route_id` | integer | not null, indexed, foreign key |
| `rating` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `user_id` references `users`
- `route_id` references `routes`
- index on `[:user_id, :route_id], unique: true`

---

## `projects`
| **Column Name** | **Data Type** | **Details** |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `route_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `user_id` references `users`
- `route_id` references `routes`
- index on `[:user_id, :route_id], unique: true`

