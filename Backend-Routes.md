## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the user information for a single user, 
* `POST /api/users` - sign up a user and logs them in
* `PATCH /api/users/:id` - allows user to edit their account information (require logged_in)

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `profiles`
* `GET /api/users/:id/profiles` - returns a user's own profiles
* `GET /api/profile/:id` - returns the profile information for a single profile
* `POST /api/users/:id/profiles` - create a new profile for a user's account
* `PATCH /api/profile/:id` - update a profile from a user's account
* `DELETE /api/profile/:id` - delete a profile from a user's account

### `videos`
* `GET /api/videos` - returns all of the video information for titles offered on the homepage
* `GET /api/video/:id` - returns all of the video information for a specific title

Note: genres and likes do not include a GET route because we will access this data through video associations. Video likes will be filtered depending on the current user/profile.

### `likes`
* `POST /api/likes` - allows a profile to like a video through association between video_id and profile_id
* `DELETE /api/likes/:id` - allows a profile to unlike a video through association between video_id and profile_id

### `mylists`
* `GET /api/profiles/:id/mylists` - returns all of the mylist videos for a specific profile
* `POST /api/mylists` - adds a selected video to a profile's mylist through association between video_id and profile_id
* `DELETE /api/mylists/:id` - deletes a selected video from a profile's mylist through association between video_id and profile_id
