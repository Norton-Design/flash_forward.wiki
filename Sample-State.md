```
 {
    entities: {
        routes: {
            24: {
                id: 24,
                name: "Big Bird",
                routeType: 'BOULDER',
                difficulty: "V6",
                pitches: 1,
                area: 89,
                elevation: 23,
                gpsLoc: "41.7248° N, 74.2046° W",
                description: "Intense dynamic move to begin this...",
                protection: "Rocky landing; USE PADS! besides that...."
            },
            84: {
                id: 84,
                name: "The Sly Dog",
                routeType: 'ROCK',
                difficulty: "5.11b",
                pitches: 4,
                area: 5231,
                elevation: 543,
                gpsLoc: "42.0093° N, 74.3821° W",
                description: "Chimney part in the middle leads...",
                protection: "Rock breakage and marring during wet conditions...."
            }
        },
        areas: {
            5231: {
                  id: 5231,
                  name: "Shawangunks",
                  parent_id: 34
            },
            34: {
                id: 34,
                name: "New York State",
                parent_id: 1
            },
            1: {
               id: 1,
               name: "United States",
               parent_id: null
            }
        },
        photos: {
            12: {
                id: 12,
                userId: 20,
                routeId: 84,
            },
            77: {
                id: 77,
                userId: 20,
                routeId: 84,
            },
            5: {
                id: 5,
                userId: 2,
                routeId: 24,
            }
        },
        comments: {
            10: {
                id: 10,
                userId: 2,
                body: "This is easily one of the pitches in the park...",
                commentableType: "route",
                commentableId: 84
            },
            4: {
                id: 4,
                userId: 20,
                body: "WOOOOOWW, WAHT A GREAT SHOT!",
                commentableType: "photo",
                commentableId: 5
            },
            
        },
        users: {
            2: {
                id: 2,
                email: "slopersaretheworst@test.com",
                name: "Sally",
                lastName: "Smith"
            },
            20: {
                id: 20,
                email: "wheresmyrope@test.com",
                firstName: "Wally",
                lastName: "J"
            },
        }
    },
    ui: {
        loading: true/false,
        loginModal: true/false,
    },
    errors: {
        login: ["Invalid email or password"],
        comment: ["Comment body cannot be blank"],
        photo: ["Photo must be uploaded to post"],
        route: ["All fields must be filled to create a new route"]
    },
    session: {currentUserId: 20}
}
```