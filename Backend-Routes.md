# API Endpoints
### session
* **`POST /api/session`** - sign in
* **`DELETE /api/session`** - sign out

### user
* **`GET /api/users`** - user information
* **`POST /api/users`** - sign up

### listings
* **`GET /api/listings`** - all listings
* **`GET /api/listings/:listing_id`** - get listing by ID
* **`GET /api/:user_id/favorites/listings`** - get all listings favorited by a user (to populate in the user/favorites page, and to mark favorites in the listing index and listing show page.)
* **`POST /api/listings`** - create a new listing
* **`PATCH /api/listings/:listing_id`** - edit listing
* **`DELETE /api/listings/:listing_id`** - delete listing

### favorites
* **`POST /api/favorites`** - create a new favorite
* **`DELETE /api/favorites`** - delete favorite

### appointments
* **`POST /api/appointments`** - create a new appointment
* **`DELETE /api/appointments`** - delete appointment
* **`GET /api/:user_id/appointments`** - get all appointments scheduled for a user
* **`GET /api/:user_id/appointment_id`** - show appointment details



