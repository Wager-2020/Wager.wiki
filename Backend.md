## HTML
* `GET /StaticPageController#root`

## API Endpoints
### users
* `GET /api/users/:id` -fetch user info
* `POST /api/users` -sign up

### session
* `POST /api/session` -log in
* `DELETE /api/session` -log out

### wagers
* `GET api/wagers` -get all the wagers 
* `GET api/wagers/:id` - user can get for specific wagers by id 
* `POST api/groupId/wagers` -create a wagers
* `DELETE api/groupId/wagers/:id` -delete a wagers
* `PATCH api/groupId/wagers/:id` -update a wagers

### messages
* `GET api/messages` -get all the messages 
* `GET api/messages/:id` - user can get for specific messages by id 
* `POST api/messages` -create a wagers
* `DELETE api/messages/:id` -delete a wagers
* `PATCH api/messages/:id` -update a wagers

