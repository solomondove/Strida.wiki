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
* `/feed`
    * `MainFeed`
        * `ProfileItem`
        * `WorkoutFeed`
            * `WorkoutIndexItem`
* `/routes`
    * `RoutesIndex`
        * `RouteIndexItem`
        * `RouteForm`
* `/workouts`
    * `WorkoutIndex`
        * `WorkoutIndexItem`
        * `WorkoutForm`
