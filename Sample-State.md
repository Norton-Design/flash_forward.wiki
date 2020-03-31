```
const sample_state = {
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
                id: 24,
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