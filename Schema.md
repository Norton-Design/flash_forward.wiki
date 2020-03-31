# Database Schema

##  `users`
| **Column Name** | **Data Type** | **Details** |
| ----------- | ----------- | ----------- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `name` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index on `email, unique: true`
- index on `session_token, unique: true`

---

## `routes`

---

## `photos`

---

## `comments`

---

## `ratings`

---

## `projects`

