```javascript 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "solomon",
                email: "solomon@solomon.com"
            },
            2: {
                id: 2,
                username: "elijah",
                email: "elijah@elijah.com"
            },
            3: {
                id: 3,
                username: "tirzah",
                email: "tirah@tirzah.com"
            }     
        },
        routes: {
            1: {
                id: 1,
                name: "around the block and back again",
                distance: 12.245,
                authorId: 1,       
            },
            2: {
                id: 2,
                name: "a quick jaunt",
                distance: 11.132,
                authorId: 2, 
            }
        },
        waypoints: { 
            1: {
                id: 1, 
                lat: 37.833513, 
                lng: -122.478091, 
                routeId: 12, 
                routeOrder: 1
            }, 
            2: {
                id: 2, 
                lat: 37.935431, 
                lng: -122.468341, 
                routeId: 12, 
                routeOrder: 2
            }, 
            1: {
                id: 3, 
                lat: 37.836511, 
                lng: -122.475321, 
                routeId: 12, 
                routeOrder: 3
            }, 
        workouts: { 
            1: {
                id: 1, 
                activityType: "running", 
                routeId: 1, 
                duration: 120, 
                userId: 1
            }, 
            2: {
                id: 2, 
                activityType: "swimming", 
                routeId: , 
                duration: 40, 
                userId: 2
            }, 
            3: {
                id: 3, 
                activityType: "hiking", 
                routeId: 2, 
                duration: 183, 
                userId: 3
            }, 
            
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        routeForm: ["Must have two or more pins on the map"],
        workoutForm: ["Activity type can not be blank", "Duration must not be blank"]
  },
    session: { currentUserId: 25 }
}
```