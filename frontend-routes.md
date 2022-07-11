# Global Components:
- NavHeader
   - Home
   - SearchBar
   - UserMenu

# Frontend Routes:
- `/`
   - Splash
      - ListingIndex
         - ListingIndexItem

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
   - ReviewIndex (by listing)
      - ReviewIndexItem
   - CreateReservationForm (pre-filled based on search)

- `/trips`
   - ReservationIndex
      - ReservationIndexItem

- `/trips/:reservationId`
   - ReservationShow
   - Change button
   - Cancel button

- `/trips/:reservationId/edit`
   - EditReservationForm (pre-filled based on reservation)

- `/users/reviews`
   - PendingReviews
   - ReviewIndex (by user)
      - ReviewIndexItem
      - Edit button
      - Delete button

- `users/reviews/new`
   - CreateReviewForm (only accessible after reservation end date)

- `users/reviews/:reviewsId/edit`
   - EditReviewForm (pre-filled based on review)

- `/users/:userId`
   - ProfileComponent
   - (bonus: ListingsIndex (by user/owner))


