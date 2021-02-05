## HTML

* `GET StaticPagesController#root`

## API Endpoints

### `users`
* `GET/api/users` - returns information of the users 
* `GET/api/users/:id` - returns information of the specified user
* `POST/api/users` - sign up 

### `session`
* `POST/api/session` - log in 
* `DELETE/api/session` - log out 

### `notes`
* `GET/api/notes` - returns relevant notes 
* `GET/api/notes/:id` - retrieves an existing note
* `POST/api/notes` - creates a new note 
* `DELETE/api/notes/:id` - removes an existing note
* `PATCH/api/notes/:id` - updates an existing note

### `notebooks`
* `GET/api/notebooks` - returns relevant notebooks
* `GET/api/notebooks/:id` - retrieves an existing notebook
* `POST/api/notebooks` - creates a new notebook
* `DELETE/api/notebooks/:id` - removes an existing notebook along with all the notes within in the notebook
* `PATCH/api/notebooks/:id` - updates an existing notebook

### `tags`
* `GET/api/tags` - returns relevant tags
* `POST/api/tags` - creates a new tag
* `PATCH/api/tags/:id` - updates an existing tag
* `DELETE/api/tags/:id` - removes an existing tag