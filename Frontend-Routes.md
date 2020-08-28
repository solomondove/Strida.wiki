# Frontend Routes 
Our components are organized as follows: 
* `Root`
    * `App`
    * `NavBar` 
    * (main component here)  

The following routes will render between `NavBar` and `Footer`
* `/`
    * `Splash`
* `/login`
    * `SessionForm` 
* `/signup`
    * `SessionForm`
* `/dashboard`
    * `Dashboard`
        * `ProfileItem`
        * `WorkoutFeed`
            * `WorkoutIndexItem`
* `/routes`
    * `RoutesIndex`
        * `RouteIndexItem`
* `/routes/new`
    * `RouteForm`
* `/routes/:id`
    * `RouteDetails`
* `/routes/:id/update`
    * `RouteFrom`
* `/workouts`
    * `WorkoutIndex`
        * `WorkoutIndexItem`
* `/workouts/new`
    * `WorkoutForm`
* `/workouts/:id`
    * `WorkoutDetails`
* `/workouts/:id/update`
    * `/WorkoutForm`
