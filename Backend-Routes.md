#Backend Routes 
## HTML
* `Get /`  `StaticPagesController#root`

## API Endpoints 
### `users`
* `GET /api/users/:id` - returns the user information 
* `POST /api/users` - new user sign up
### `routes`
* `GET /api/users/:id/routes` - returns all route information from by one specific user
* `GET /api/routes/:id` - returns specific route information 
* `POST /api/routes` - saves a new route 
* `PUT /api/routes/:id` - updates a selected route 
* `DELETE /api/routes/:id` - deletes a specified route 
### `workouts`
* `GET /api/users/:id/workouts` - returns a specific users workouts
* `GET /api/workouts/:id` - returns a specific workouts information 
* `POST /api/workouts` - saves a workout
* `PUT /api/routes/:id` - updates selected workout
* `DELETE /api/routes/:id` - deletes a selected workout