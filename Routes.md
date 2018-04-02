# NoizeNimbus Routes

## Frontend Routes
- `/` - splash page
- `/stream` - home page
- `/upload` - song upload
- `/profile_url` - user profile
- `/profile_url/tracks` - user tracks
- `/profile_url/playlists` - user playlists
- `/profile_url/reposts` - user reposts

## API Endpoints
### `users`
- `GET /api/users` - returns users for search feature
- `POST /api/users` - sign up

## `session`
- `POST /api/session` - login
- `DELETE /api/session` - logout

### `tracks`
- `GET /api/tracks` - returns tracks for search feature
- `GET /api/tracks/:id` - returns track
- `POST /api/tracks` - creates track
- `PATCH /api/tracks/:id` - edit a track
- `DELETE /api/tracks/:id` - delete a track

### `comments`
- `GET /api/tracks/:track_id/comments` - returns comments for track
- `POST /api/tracks/:track_id/comments` - create comment for track
- `PATCH /api/tracks/:track_id/comments/:id` - edit comment for track
- `DELETE /api/tracks/:track_id/comments/:id` - delete comment for track

***
**BONUS**
***

### `playlists`
- `GET /api/playlists` - returns playlists for search feature
- `POST /api/playlists` - create playlist
- `PATCH /api/playlists/:id` - edit playlist
- `DELETE /api/playlists/:id` - delete playlist

### `tags`
- `POST /api/tags` - create a tag
- `DELETE /api/tags/:id` - delete a tag

### `playlist_likes`
- `POST /api/playlist_likes` - like a playlist
- `DELETE /api/playlist_likes/:id` - unlike a playlist

### `track_likes`
- `POST /api/track_likes` - like a track
- `DELETE /api/track_likes/:id` - unlike a track

### `user_follows`
- `POST /api/user_follows` - follow a user
- `DELETE /api/user_follows/:id` - unfollow a user

### `track_reposts`
- `POST /api/track_reposts` - repost a track
- `DELETE /api/track_reposts/:id` - delete track repost

### `playlist_reposts`
- `POST /api/playlist_reposts` - repost a playlist
- `DELETE /api/playlist_reposts/:id` - delete playlist repost

### `playlist_reposts`
- `POST /api/playlist_reposts` - repost a playlist
- `DELETE /api/playlist_reposts/:id` - delete playlist repost