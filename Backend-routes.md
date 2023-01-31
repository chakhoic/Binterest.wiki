``` rails

**HTML**

GET / - StaticPagesController#root

**API Endpoints**

users
GET /api/users - returns the user information of displayed posts and for the User Search feature
POST /api/users - sign up

session
GET /api/session - restore session
POST /api/session - log in
DELETE /api/session - log out

posts
GET /api/chirps - returns relevant posts (filtered by data/params like ownProps.match.params/otherId)
GET /api/chirps/:id - returns post
POST /api/chirps - creates a post
PATCH /api/chirps/:id - edit a post
DELETE /api/chirps/:id - remove a post

likes
POST /api/likes - like a post
DELETE /api/likes/:id - unlike a post
```