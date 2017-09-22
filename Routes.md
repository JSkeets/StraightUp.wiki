# Routes
## Root 
GET `/` - loads React web app
## JSON API Endpoints

### `USERS`

GET `/api/users` - returns the user information for review feed display  
GET `/api/users/:id` - returns a specific user information    
POST `/api/users` - sign up

### `DRINKS`
GET `/api/drinks` - returns relevant drink (filtered by data/params), will be used for global feed  
GET `/api/drinks/:id` - returns a drink  
POST `/api/drinks` - creates a drink  

### `LOCATIONS`
POST `/api/locations` - Create a location  
GET `/api/locations/:id` - returns an individual location for show page    
GET `/api/locations - Returns all locations 

### `REVIEWS`
GET `/api/reviews` - returns relevant review (filtered by data/params), will be used for global feed  
GET `/api/reviews/:id` - returns a review for user show page   
POST `/api/reviews` - Create a review   
DELETE `/api/reviews/:id` - remove a review    
PATCH `/api/reviews/:id` - edit a review     
GET `/api/drink/:id/reviews` - returns a reviews for specific drink  
GET `/api/location/:id/reviews` - returns a reviews for specifc location  
GET `/api/user/:id/reviews` - returns a reviews for specific user  


### `SESSION` 
POST `/api/session` - signs user in   
DELETE `/api/session` - signs user out  



## Frontend Routes
`/home` - Initial home page with no session  
`/login`  -New Session  
`/signup`  -New User  
`/users/:userId` - Protected Route which will be initial page after login, also user show page with some varying 
                   functionality depending if currentUserId ===  userId    
`/review/new` - Protected create/update a new drink/review  
`/drink/:drinkId` - Drink Show Page   
`/global` -Global show page with global reviews  
`/ranked` -Show page for highest rated drink/location    
`/location/:locationId` - Location Show Page  
/users/:userId - user profile  