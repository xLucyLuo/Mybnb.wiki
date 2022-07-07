# Frontend Routes
- `/`
   - Splash

- `/login`
   - SessionForm
- `/signup`
   - SessionForm

- `/listings`
   - ListingsIndex (by location / filters)
   - MapsComponent
- `/listings/:listingId`
   - ListingsIndexItem
   - ReviewsIndex (by listing)
   - ReservationForm

- `/users/:userId`
   - ProfileComponent
   - ReservationsIndex (by user)
   - ListingsIndex (by user/owner)
- `/reservations/:reservationId`
   - ReservationShow


- `/reviews/new`
   - ReviewForm (only accessible after reservation end date)
- `/listing/new`
   - ListingForm
- `/listings/:listingId/edit`
   - ListingForm


