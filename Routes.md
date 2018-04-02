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

### `track_likes`
- `GET /api/track_likes` - returns likes for track
- `POST /api/playlists` - create playlist
- `PATCH /api/playlists/:id` - edit playlist
- `DELETE /api/playlists/:id` - delete playlist