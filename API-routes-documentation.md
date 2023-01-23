# Backend API Endpoints

## users
* GET /api/users/:id - returns details of a single user, their bookings, and their owned spots, and the reviews they've left
* POST /api/users - sign up a new user

## session
* GET /api/session - Get the Current User
* POST /api/session - log in user
* DELETE api/session - log out user

## spots
* GET /api/spots- Get all Spots
* GET /api/spots/current - Get all Spots owned by the Current User
* GET /api/spots/:spotId- Get details of a Spot from an id
* GET /api/spots/:spotId/bookings- Get all Bookings for a Spot based on the Spot's id
* GET /api/spots/:spotId/reviews- Get all Reviews by a Spot's id
* PUT/api/spots//:spotId - Edit a Spot
* POST /api/spots- Create a Spot
* POST /api/spots/:spotId/bookings- Create a Booking from a Spot based on the Spot's id
* POST /api/spots/:spotId/reviews- Create a Review for a Spot based on the Spot's id
* POST /api/spots/:spotId/images- Add an Image to a Spot based on the Spot's id
* DELETE /api/spots/:spotId- Delete a Spot

## bookings
* GET /api/bookings/current - Get all of the Current User's Bookings
* PUT /api/bookings//:bookingId - Edit a Booking
* DELETE /api/bookings/:bookingId - Delete a Booking

## reviews
* GET /api/reviews/current - Get all Reviews of the Current User
* POST /api/reviews/:reviewId/images - Add an Image to a Review based on the Review's id
* PUT/api/reviews/:reviewId - Edit a Review
* DELETE /api/reviews/:reviewId  - Delete a Review