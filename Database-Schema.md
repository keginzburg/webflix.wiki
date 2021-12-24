# Postgres Database Schema

## `users`
| **column name** | **data type** | **details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many profiles`

## `profiles`
| **column name** | **data type** | **details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `name` | string | not null, indexed |
| `avatar` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `[:user_id, :name], unique: true`
* `user_id` references `users`
* `belongs_to user`
* `has_many liked_videos through likes`

## `videos`
| **column name** | **data type** | **details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | text | not null |
| `year` | integer | not null |
| `runtime` | integer | not null |
| `genre_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `genre_id`
* `genre_id` references `genres`
* `belongs_to genre`
* `has_many likers through likes`

## `genres`
| **column name** | **data type** | **details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `genre` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `genre`
* `has_many videos`

## `likes`
| **column name** | **data type** | **details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `profile_id` | integer | not null, indexed, foreign key |
| `video_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `profile_id` references `profiles`
* `video_id` references `videos`
* index on `[:video_id, :profile_id], unique: true`
* `belongs_to profile`
* `belongs_to video`

## `mylists`
| **column name** | **data type** | **details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `profile_id` | integer | not null, indexed, foreign key |
| `video_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `profile_id` references `profiles`
* `video_id` references `videos`
* index on `[:video_id, :profile_id], unique: true`
* `belongs_to profile`
* `belongs_to video`
