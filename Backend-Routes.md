# HTML
* GET / - StaticPagesController#FrontendIndex
***
# API Endpoints
## Users
* GET /api/users Returns the user information of displayed chirps and is utilized for the User Search feature.
* POST /api/users Sign up for a new account.
## Session
* GET /api/session Restores the user session.
* POST /api/session Logs in the user.
* DELETE /api/session Logs out the user.
## Posts
* GET /api/posts Retrieves relevant posts filtered by data/parameters.
* GET /api/posts/:id Returns a specific post.
* POST /api/posts Creates a new post.
* PATCH /api/posts/:id Edits an existing post.
* DELETE /api/posts/:id Removes a post.
## Votes
* POST /api/votes Allows users to vote a post.
* DELETE /api/votes/:id Allows users to unvote a post.