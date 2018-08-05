# Frontend Routes

### Main component organization :
* `Root`
  * `App`
    * `NavBar` 
    * `main components`
    * `Footer`

### Splash page and User Authentication organization :

* `/`
  * `Splash` - Teaser for the website
* `/login`
  * `SessionForm` 
* `/signup`
  * `SessionForm`

### Note component organization

* `/notes`  - List of all `Notes` in chronological order
  * `/new`  - Creating new `Note`
  * `/:note_id`   - Shows existing `Note`

* `/notebooks`  - List of all `Notebooks` in alphabetical order
  * `/new` - Creating new `Notebook`
  * `/:notebook_id/notes`   - Shows all the `Notes` of specific `Notebook`

* `/tags`  - List of all `Tags` in alphabetical order
  * `/new`  - Creating new `Tag`
  * `/tag_id/notes`   - Shows all the `Notes` with specific `Tag`
