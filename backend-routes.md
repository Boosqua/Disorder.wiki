# **Backend Routes**

***

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
## **`users`**
* `GET /api/users/idx` - returns the users servers, users friends, and the users personal messages if the user is logged into that account.
* `POST /api/users` - sign up
## **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## **`servers`**
* `POST /api/users/server` - creates a server with the logged in users id as the `owner_id`
* `GET /api/server/id` - displays the servers channels and members
## **`channels`**
* `POST /api/server/id/channels` - creates a channel within a server
* `GET /api/server/id/channels/id` - displays a channel within a server and the channels messages
* `GET /api/server/id/channels` - displays a list of the servers channels




