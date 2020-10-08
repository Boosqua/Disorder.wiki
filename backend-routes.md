# **Backend Routes**

***

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
## **`users`**
* `GET /api/users` - returns the users servers, users friends, and the users personal messages.
* `POST /api/users` - sign up
## **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## **`servers`**
* `POST /api/users/server` - creates a server with the logged in users id as the `owner_id`
* `GET /api/server/id` - displays the servers channels and members
## **`channels`**
* `POST /api/server/id/channel` - creates a channel within a server
* `GET /api/server/id/channel/id` - displays a channel within a server and the channels messages
* `GET /api/server/id/channel` - displays a list of the servers channels
## **`messages`**
* `GET /api/server/id/channel/id/message/id` - displays a message from a user (Carlos idk if this is right this seems way too nested)
* `POST /api/server/id/channel/id/message` - Posts a message to a channel
* `PATCH /api/message/id` - updates a message

(I'm missing a bunch I need to figure out how I want to do DMS likes and other stuff)




