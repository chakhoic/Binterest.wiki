```
## HTML

GET / - StaticPagesController#root

## API Endpoints

users
GET /api/users - returns the user information of displayed posts and for the User Search feature
POST /api/users - sign up

session
GET /api/session - restore session
POST /api/session - log in
DELETE /api/session - log out

posts
GET /api/posts - returns relevant posts (filtered by data/params like ownProps.match.params/otherId)
GET /api/posts/:id - returns post
POST /api/posts - creates a post
PATCH /api/posts/:id - edit a post
DELETE /api/posts/:id - remove a post

likes
POST /api/likes - like a post
DELETE /api/likes/:id - unlike a post

saves
POST /api/saves - save a post
DELETE /api/saves/:id - unsave a post
GET /api/saves/:id - returns a saved post


```