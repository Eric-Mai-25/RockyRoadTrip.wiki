## Frontend and Backend Routes for Rocky Road Trip

### Frontend Routes

1. `/` - HomePage (Landing page with the map of the USA)
2. `/login` - AuthPage (For user login)
3. `/signup` - AuthPage (For user registration)
4. `/itineraries/new` - ItineraryForm (Create a new itinerary)
5. `/itineraries/:id` - ItineraryDetail (View details of a specific itinerary)
6. `/itineraries/:id/edit` - ItineraryForm (Edit an existing itinerary)
7. `/reviews` - ReviewList (Displays list of reviews for itineraries)
8. `/reviews/new` - ReviewForm (Create a new review)
9. `/user/:id` - UserProfile (Displays user-specific details and itineraries)

### Backend Routes

#### HTML Endpoint
- `GET /` - serves the React app

#### API Endpoints

##### Users
- `GET /api/users` - returns all users
- `GET /api/users/:id` - returns specific user details
- `POST /api/users` - user sign-up
- `PATCH /api/users/:id` - update user details

##### Session
- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

##### Itineraries
- `GET /api/itineraries` - returns all itineraries
- `GET /api/itineraries/:id` - returns a specific itinerary
- `POST /api/itineraries` - creates a new itinerary
- `PATCH /api/itineraries/:id` - edit an existing itinerary
- `DELETE /api/itineraries/:id` - delete an itinerary

##### Reviews
- `GET /api/reviews` - returns all reviews
- `GET /api/reviews/:id` - returns a specific review
- `POST /api/reviews` - creates a new review
- `PATCH /api/reviews/:id` - edit a review
- `DELETE /api/reviews/:id` - delete a review
