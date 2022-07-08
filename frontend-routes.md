# Global Components:
- NavHeader
   - Home
   - SearchBar
   - UserMenue

# Frontend Routes:
- `/`
   - Splash
      - ListingsIndex
         - ListingsIndexItem

- `/login`
   - SessionForm

- `/signup`
   - SessionForm

- `/listings`
   - ListingsIndex (by location / filters)
      - ListingsIndexItem
      - MapComponent

- `/listings/:listingId`
   - ListingShow
   - ReviewsIndex (by listing)
      - ReviewsIndexItem
   - CreateReservationForm (pre-filled based on search)

- `/trips`
   - ReservationsIndex
      - ReservationsIndexItem

- `/trips/:reservationId`
   - ReservationShow
   - Change button
   - Cancel button

- `/trips/:reservationId/edit`
   - EditReservationForm (pre-filled based on reservation)

- `/users/reviews`
   - PendingReviews
   - ReviewsIndex (by user)
      - ReviewsIndexItem
      - Edit button
      - Delete button

- `users/reviews/new`
   - CreateReviewForm (only accessible after reservation end date)

- `users/reviews/:reviewsId/edit`
   - EditReviewForm (pre-filled based on review)

- `/users/:userId`
   - ProfileComponent
   - (bonus: ListingsIndex (by user/owner))


