## HTML
* `GET /StaticPageController#root`

## API Endpoints
### users
* `GET /api/users/:id` -fetch user info
* `GET /api/users/:id/wagers` -fetch all wagers created/placed by user
* `POST /api/users` -sign up

### session
* `POST /api/session` -log in
* `DELETE /api/session` -log out

### wagers
* `GET api/wagers` -get all the wagers 
* `GET api/wagers/:id` - user can get for specific wager by id 
* `POST api/groupId/wagers` -create a wager
* `POST api/wagers/:id` -place a wager
* `DELETE api/groupId/wagers/:id` -delete a wager
* `PATCH api/groupId/wagers/:id` -update a wager

### messages
* `GET api/messages` -get all the messages 
* `GET api/messages/:id` - user can get for specific messages by id 
* `POST api/messages` -create a message
* `DELETE api/messages/:id` -delete a message
* `PATCH api/messages/:id` -update a message

