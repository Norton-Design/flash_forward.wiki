# Frontend Routes

Component organization:
- `Root`
   - `App`
      - `Header`
      - `NavBar`
      - (main component goes here)
      - `Footer`

Routes and their corresponding components that will be hooked between `NavBar` and `Footer`:
- `/`
   - `Splash`
- `/routes/:route_id`
   - `RouteShow`
- `/user/:user_id`
   - `ProfileComponent`
- `/route-finder?`
   - `FinderComponent`
- `/edit/comment/:comment_id`
   - `EditForm`
- `/share/photo?:photo_id`
   - `SharePhoto`