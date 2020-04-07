> *Flash: Doing a route/ boulder first try without falling with some information, such as a rack suggestion or beta.*

Flash-Forward, a Mountain Project clone, is a site where climbers can find the climbing routes across the US and share climbing notes and photos with others, with other climbing related features.

## Key Feature Set:
### 1. **Hosting on Heroku**
### 2. **New account creation, login, with guest and demo options** (2 Days)
- As with the site being modeled, guests that have not logged in will have access to read most pages of the site, except for those with the remaining CRUD functionalities.
- Users that have logged in will be able to create (and destroy) comments, post (and destroy) photos. Users that have moderator status on a given route can destroy or update that route, or create routes.
### 3. **Climbing directory** (2 days)
- The entire catalog of climbing routes in the US separated out by state, and then subregion, with the number of routes displayed.
- Besides the route vitals (grade, location, length...), routes will have a description of what a climber can expect from the ascend, and a guide to the protection requirements to do the ascend safely.
- Moderators have full CRUD access to routes, while other users simply have read access.
### 4. **Route Finder** (2 days)
- Routes are searchable by state, subregion, quality (implemented after ratings are created), difficulty (ranging from V0 to V17), type of climbing, and number of pitches.
### 5. **Photos** (2 day)
- Users can post photos onto routes to share with others.
### 6. **Comments** (1 day) 
- Users will be able to add comments to both routes and photos.
### 7. **Production README** (0.5 days)

---

### BONUS: User Dashboard
- This is a essential component for all of the other bonus functionality, but isn't needed for the core premise of the site (that's what drives it's current position in the hierarchy).
### BONUS: "You and this route" (NAME WILL CHANGE)
- The creation of a "relationship" widget that will sit on a route and display options to rate the route on enjoyment, and difficulty and add it to your "Future Projects" list (a later bonus feature).
- The creation of the ratings feature were routes and photos can have Ratings.
### BONUS:  Future Projects: 
- This is a sort of climber's wish list for routes.
### BONUS: Climbing Map
- Using Google Maps, set up a live map that displays all the given routes within the area of the map. This is probably going to be the hardest part of the entire project.
###BONUS: Partner Finder
- User have the ability to change their "Seeking Partner" status to open communicate with other climbers of their skill levels, experience and such, and area, availability; main portion of the feature is done through a search.
