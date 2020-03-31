```
 {
    entities: {
        routes: {
            24: {
                id: 24,
                name: "Big Bird",
                type: 'BOULDER',
                difficulty: "V6",
                pitches: 1,
                state: "NEW YORK",
                region: "SHAWANGUNK",
                elevation: 23,
                gps_loc: "41.7248° N, 74.2046° W",
                description: "Intense dynamic move to begin this...",
                protection: "Rocky landing; USE PADS! besides that...."
            },
            84: {
                id: 84,
                name: "The Sly Dog",
                type: 'ROCK',
                difficulty: "5.11b",
                pitches: 4,
                state: "ARIZONA",
                region: "CAMELBACK",
                elevation: 543,
                gps_loc: "42.0093° N, 74.3821° W",
                description: "Chimney part in teh middle leads...",
                protection: "Rock breakage and marring during wet conditions...."
            }
        },
        photos: {
            12: {
                id: 12,
                user_id: 20,
                route_id: 84,
            },
            77: {
                id: 77,
                user_id: 20,
                route_id: 84,
            },
            5: {
                id: 5,
                user_id: 2,
                route_id: 24,
            }
        },
        comments: {
            10: {
                id: 10,
                user_id: 2,
                body: "This is easily one of the pitches in the park...",
                commentable_type: "route",
                commentable_id: 84
            },
            4: {
                id: 4,
                user_id: 20,
                body: "WOOOOOWW, WAHT A GREAT SHOT!",
                commentable_type: "photo",
                commentable_id: 5
            },
            
        },
        users: {
            2: {
                id: 2,
                email: "slopersaretheworst@test.com",
                name: "Sally Smith"
            },
            20: {
                id: 20,
                email: "wheresmyrope@test.com",
                name: "Wally J"
            },
        }
    },
    ui: {
        loading: true/false,
        login_modal: true/false,
    },
    errors: {
        login: ["Invalid email or password"],
        comment: ["Comment body cannot be blank"],
        photo: ["Photo must be uploaded to post"],
        route: ["All fields must be filled to create a new route"]
    },
    session: {currentUserId: 30}
}
```