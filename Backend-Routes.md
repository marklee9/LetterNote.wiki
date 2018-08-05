# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### **`users`**
* `GET /api/users` - Shows sign up form
* `POST /api/users` - Sign up a new user

### **`session`**
* `POST /api/session` - log in user
* `DELETE /api/session` - log out user

### **`notes`**
* `GET /api/notes` - returns all of user's `Notes` (filtered by `data`/`params`)
* `POST /api/notes/` - creates a new `Note`
* `GET /api/notes/:id` - returns specific `Note`
* `PATCH /api/notes/:id` - edit a `Note`
* `DELETE /api/notes/:id` - remove a `Note`

### **`notebooks`**
* `GET /api/notebooks` - returns all of user's `Notebooks` (filtered by `data`/`params`)
* `POST /api/notebooks/` - creates a new `Note`
* `GET /api/notebooks/:id` - returns specific `Notebook`
* `GET /api/notebooks/:id/notes` - returns all `Notes` of specific `Notebook`
* `PATCH /api/notebook/:id` - edit a `Notebook`
* `DELETE /api/notebook/:id` - remove a `Notebook`

### **`tags`**
* `GET /api/tags` - returns all of user's `Tags` (filtered by `data`/`params`)
* `POST /api/tags/` - creates a new `Tag`
* `GET /api/tags/:id` - returns specific `Tag`
* `GET /api/tags/:id/notes` - returns all `Notes` with a specific `Tag`
* `PATCH /api/tags/:id` - edit a `Tag`
* `DELETE /api/tags/:id` - remove a `Tag`