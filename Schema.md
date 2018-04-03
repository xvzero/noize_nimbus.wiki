# NoizeNimbus Schema

## users
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| profile_url | string | not null, indexed, unique |
| age | integer | not null |
| profile_img_url | string  | not null |
| first_name  | string  |   |
| last_name  | string  |   |
| city  | string  |   |
| country  | string   |   |
| bio  | text  |   |   |

- associations:
  - **`has_many` `tracks`** //required
  - `has_many` `playlists`
  - `has_many` `likes`
  - `has_many` `comments`
  - `has_many` `followers`
  - `has_many` `following`
  - `has_many` `reposts`

## tracks
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| author_id | integer | not null, foreign key |
| title | string | not null |
| genre | string | not null |
| description | text |  |
| track_img_url | string | not null |
| audiofile_url | string | not null |
| created_at | datetime | not null |

- foreign keys
  - `author_id` references `users`

- associations
  - **`belongs_to` `user`** //required
  - `has_many` `tags`
  - `has_many` `reposts`
  - `has_many` `likes`
  - `has_many` `plays`

## comments
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| author_id | integer | not null, foreign key |
| track_id | integer | not null, foreign key |
| description | text | not null |
| created_at | datetime | not null |
| _track_timestamp_ | _integer_ | _not null_ |

- foreign keys
  - `author_id` references `users`
  - `track_id` references `tracks`

- associations
  - **`belongs_to` `author`** //required
  - **`belongs_to` `track`** //required

***
_**BONUS**_
***

## playlists
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| author_id | integer | not null, foreign key |
| title | string | not null |
| genre | string | not null |
| description | text |  |
| playlist_img_url | string | not null |
| created_at | datetime | not null |

- foreign keys
  - `author_id` references `users`

- associations
  - `belongs_to` `user`
  - `has_many` `tracks`
  - `has_many` `reposts`
  - `has_many` `likes`
  - `has_many` `tags`

## track_reposts
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| author_id | integer | not null, foreign key |
| track_id | integer | not null, foreign key |
| created_at | datetime | not null |

- foreign keys
  - `author_id` references `users`
  - `track_id` references `tracks`

- associations
  - `belongs_to` `user`
  - `belongs_to` `track`

## playlist_reposts
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| author_id | integer | not null, foreign key |
| playlist_id | integer | not null, foreign key |
| created_at | datetime | not null |

- foreign keys
  - `author_id` references `users`
  - `playlist_id` references `playlists`

- associations
  - `belongs_to` `user`
  - `belongs_to` `playlist`

## tags
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| description | string | not null |

## track_likes
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| track_id | integer | not null, foreign key |

- foreign keys
  - `user_id` references `users`
  - `track_id` references `tracks`

- associations
  - `belongs_to` `user`
  - `belongs_to` `track`

## playlist_likes
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| playlist_id | integer | not null, foreign key |

- foreign keys
  - `user_id` references `users`
  - `playlist_id` references `playlists`

- associations
  - `belongs_to` `user`
  - `belongs_to` `playlist`

## user_follows
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| follower_id | integer | not null, foreign key |

- foreign keys
  - `user_id` references `users`
  - `follower_id` references `users`

- associations
  - `belongs_to` `user`
  - `belongs_to` `follower`

## track_tags
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| track_id | integer | not null, foreign key |
| tag_id | integer | not null, foreign key |

- foreign keys
  - `track_id` references `tracks`
  - `tag_id` references `tags`

- associations
  - `belongs_to` `track`
  - `belongs_to` `tag`

## playlist_tags
| column | data type | details |
| :------------ | :------------ | :------------ |
| id | integer | not null, primary key |
| playlist_id | integer | not null, foreign key |
| tag_id | integer | not null, foreign key |

- foreign keys
  - `playlist_id` references `playlists`
  - `tag_id` references `tags`

- associations
  - `belongs_to` `playlist`
  - `belongs_to` `tag`
