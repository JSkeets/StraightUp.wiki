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
DELETE `/api/drinks/:id` - remove a drink  

### `LOCATIONS`
POST `/api/locations` - Create a location  
GET `/api/locations/:id` - returns an individual location for show page 

### `REVIEWS`
GET `/api/reviews` - returns relevant review (filtered by data/params), will be used for global feed  
GET `/api/reviews/:id` - returns a review for user show page
POST `/api/reviews` - Create a review
DELETE `/api/reviews/:id` - remove a review 
PATCH `/api/reviews/:id` - edit a review  
DELETE `/api/reviews/:id` - remove a review




Frontend Routes

/login
/signup
/feed - chirp feed, homepage
/users/:userId - user profile
/chirps/new - create a chirp
/chirps/:chirpId - chirp show
/chirps/:chirpId/edit - update a chirp