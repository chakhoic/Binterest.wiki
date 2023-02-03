## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

`users`
+ `GET /api/users` - returns the user information of displayed posts and for the User Search feature
+ `POST /api/users` - sign up

`session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

`pins`
+ `GET /api/pins` - returns relevant posts (filtered by `data`/`params` like ownProps.match.params/otherId)
+ `GET /api/pins/:id` - returns post
+ `POST /api/pins` - creates a post
+ `PATCH /api/pins/:id` - edit a post
+ `DELETE /api/pins/:id` - remove a post

saves
+ `POST /api/saves` - save a post
+ `DELETE /api/saves/:id` - unsave a post
+ `GET /api/saves/:id` - returns a saved post
