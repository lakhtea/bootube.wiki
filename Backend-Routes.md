## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `videos`

- `GET /api/videos` - all videos
- `GET /api/videos/:id` - open a specific video
- `POST /api/videos` - upload a video
- `PATCH /api/videos/:id` - edit a video
- `DELETE /api/videos/:id` - delete a video

### `users`

- `GET /api/users` - returns channel list & subscriber count, links to channels
- `POST /api/users` - create a new user

### `session`

- `POST /api/session` - create a new session (log in)
- `DELETE /api/session` - destroy current session (log out)

### `likes`

- `POST /api/likes` - like/dislike a video
- `DELETE /api/likes/:id` - remove a like/dislike on a video

### `comments`

- `POST /api/videos/video_id/comments` - comment on a video
- `GET /api/videos/video_id/comments` - all comments from a specific video
