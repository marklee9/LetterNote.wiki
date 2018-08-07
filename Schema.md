# **Database Schema**

## **`Users`** 
| Column Name       | Data Type  | Details  |
| ----------------- |:----------:| --------:|
| `id`                | integer    | not null, **primary key** |
| `username`          | string     | not null, indexed, unique |
| `email`             | string     | not null, indexed, unique |
| `password_digest`   | string     | not null |
| `session_token`     | string     | not null, indexed, unique |
| `created_at`        | datetime   | not null |
| `updated_at`        | datetime   | not null |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

<br/>

## **`Notes`**
| Column Name       | Data Type  | Details  |
| ----------------- |:----------:| --------:|
| `id`                | integer    | not null, **primary key** |
| `title`             | string     | not null |
| `body`              | string     |  |
| `author_id`         | integer    | not null, indexed, **foreign_key** |
| `notebook_id`       | integer    | not null, indexed, **foreign_key** |
| `created_at`        | datetime   | not null |
| `updated_at`        | datetime   | not null |

- index on `:author_id`
- index on `:notebook_id`
- `author_id` references `user`
- `notebook_id` references `notebook`

<br/>

## **`Notebooks`**
| Column Name       | Data Type  | Details  |
| ----------------- |:----------:| --------:|
| `id`                | integer    | not null, **primary key** |
| `title`             | string     | not null |
| `author_id`         | integer    | not null, indexed, **foreign_key** |
| `created_at`        | datetime   | not null |
| `updated_at`        | datetime   | not null |

- index on `:author_id`
- index on `:title`
- `author_id` references `user`

<br/>

## **`Tags`**
| Column Name       | Data Type  | Details  |
| ----------------- |:----------:| --------:|
| `id`                | integer    | not null, **primary key** |
| `name`              | string     | not null |
| `created_at`        | datetime   | not null |
| `updated_at`        | datetime   | not null |

<br/>

## **`Taggings`**
| Column Name       | Data Type  | Details  |
| ----------------- |:----------:| --------:|
| `id`                | integer    | not null, **primary key** |
| `tag_id`            | integer    | not null, **foreign_key** |
| `note_id`           | integer    | not null, **foreign_key** |
| `created_at`        | datetime   | not null |
| `updated_at`        | datetime   | not null |

- index on `:tag_id`
- index on `:note_id`
- `tag_id` references `tag`
- `note_id` references `note`