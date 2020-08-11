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
                droppedPins: [[12, 12], [13, 14], [12, 12]],
                distance: 12.245,
                authorId: 1,       
            },
            2: {
                id: 2,
                droppedPins: [[42.184, 93.1010], [43.12312, 91.123], [44.123, 89.12], [45.12, 90.121]],
                distance: 11.132,
                authorId: 2, 
            }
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