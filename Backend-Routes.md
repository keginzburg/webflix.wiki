## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the user information for a single user, 
* `POST /api/users` - sign up a user and logs them in
* `PATCH /api/users/:id` - allows user to edit their account information (require logged_in)

### `session`
* `

### `profiles`
* `GET /api/profiles` - returns all of the profile information that will be filtered and return a user's own profiles
* `GET /api/profile/:id` - returns the profile information for a single profile
* `POST /api/profiles` - create a new profile for a user's account
* `PATCH /api/profile/:id` - update a profile from a user's account
* `DELETE /api/profile/:id` - delete a profile from a user's account

### `videos`
* `GET /api/videos` - returns all of the video information for titles offered on the homepage
* `GET /api/video/:id` - returns all of the video information for a specific title's show page

### `genres`

### `likes`
* `POST /api/likes` - allows a user to like a video
* `DELETE /api/likes/:id` - allows a user to unlike a video

### `mylists`
