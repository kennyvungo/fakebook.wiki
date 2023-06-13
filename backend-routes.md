## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns relevant posts 
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/post/:id` - edit a post
+ `DELETE /api/post/:id` - remove a post

### `likes`
+ `POST /api/likes` - like a post/comment
+ `DELETE /api/likes/:id` - unlike a post/comment

Note: likes does not include a `GET` route because we will have these routes render the `api/posts/show.json.jbuilder` view. See [Sample State](sample-state). 