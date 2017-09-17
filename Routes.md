# Routes

## API Endpoints

### `USERS`

GET `/api/users` - returns the user information for review feed display  
POST `/api/users` - sign up

### `DRINKS`
GET `/api/drinks` - returns relevant drink (filtered by data/params), will be used for global feed  
GET `/api/drinks/:id` - returns a drink  
POST `/api/drinks` - creates a drink  
PATCH `/api/drinks/:id` - edit a drink  
DELETE `/api/chirps/:id` - remove a drink  

POST /api/likes - like a chirp
DELETE /api/likes - unlike a chirp
Note: likes does not include a GET route because we will have these routes render the api/chirps/show.json.jbuilder view. See Sample State.

Frontend Routes

/login
/signup
/feed - chirp feed, homepage
/users/:userId - user profile
/chirps/new - create a chirp
/chirps/:chirpId - chirp show
/chirps/:chirpId/edit - update a chirp