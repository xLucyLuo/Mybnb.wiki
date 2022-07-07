# Frontend Routes
- `/`
   - Splash

- `/login`
   - SessionForm
- `/signup`
   - SessionForm

- `/listings`
   - ListingIndex (by location / filters)
      - ListingIndexItem
      - MapComponent

- `/listings/:listingId`
   - ListingShow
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


