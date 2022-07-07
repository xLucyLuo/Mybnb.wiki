# MVP List
Mybnb, an Airbnb clone, is an online marketplace for users to post and find lodging, primarily homestays for vacation rentals, and tourism activities. 

## Core Features:
### 1. Hosting on Heroku (07/05/2022)

### 2. New account creation, login, and guest/demo login (07/06/2022, 2 days)
- Users can sign up, sign in, log out
- Users can use a demo login to try the site
- Users can't use certain features without logging in (e.g. making reservations)

### 3. Listings View, Search & Filters (Google Map API) (07/08/2022, 4 days)
- Users can see listings tiles on the homepage (incl. ratings and number of reviews)
- Search bar on every page allows Users to lookup listings by:
   - Location (bonus: recent searches)
   - Date range (bonus: flexibility)
   - Number of guests (bonus: type of guest)
- Filters modal allows Users to specify more details, such as:
   - price range
   - type of place
   - number of rooms and bed
   - (bonus: property type, amenities, ratings)
- Search result page will be dynamic, narrowing down listings tiles and Google Map view/pins based on search filters
- (Bonus: users can change search location using Google Maps view

### 3. Listing Details and Reservations (07/12/2022, 2 days)
- Users can click into listing tiles to see the details of a listing
- Reservations can be made on the listing's show page
- Only logged in users can make reservations
- Reservation form will have selection for:
   - date availability (calendar)
   - pricing (calculated, including additional fees)
   - number of guests (drop-down limited by max number of guests)

   (bonus: form will be pre-filled from search filters)

### 5. Reviews (07/14/2022, 1 days)
- Users can post reviews on listings (bonus: only accessible after their check-out date)
- The average rating and number of reviews are displayed for each listing tile
- The detailed rating and review comments are displayed in listings show page
- Users can delete and update their reviews

### 6. Production README (07/15/2022, 0.5 days)

## Bonus Features:
### 7. Private User profile (07/16/2022, 1 days)
- Users can see their trips (i.e. past/upcoming reservations)
   - Users can click into reservation tiles to see the details of a reservation
   - Users can change and cancel their upcoming reservations
- Users can see their previous reviews
   - Users can delete and update their reviews

### 8. Host functionality (07/17/2022, 1 days)
- Users can become a host and create a new listing
- Hosts can view their current listings and pending listings

### 9. Chat (07/18/2022, 2 days)
- Users/Hosts can message each other

### 9. Experiences (07/20/2022, 1 days)
- Users/Hosts can book/list tourism activities
