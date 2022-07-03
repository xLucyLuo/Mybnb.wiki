```js
{
  entities: {
    listings: {
      1: {
        id: 1,
        title: "Super renovated studio in the quiet old town",
        description: "Very nice independent furnished studio renovated in the city center.",
        address: "9 Rue des Jardins",
        city: "Strasbourg",
        state: "Alsace",
        zipCode: "67000",
        country: "France",
        latitude: 48.5773603,
        longitude: 7.748515,
        currency: "CAD",
        price: 60,
        priceUnits: "per night",
        otherFees: [47, 23, 2],
        otherFeesType: ["Cleaning fee", "Service fee", "Occupancy taxes and fees"],
        amenities: ["Body soap", "Bed linens", "Wifi", "Kitchen", "Paid parking lot on premises", "Self check-in", "TV"],
        maxGuests: 2,
        numBedrooms: 1,
        numBeds: 2,
        numBaths: 1,
        propertyType: "Apartment",
        typeOfPlace: "Entire place",
        hostId: 1,
        startDate: 2015-07-03,
        endDate: undefined,
        imgUrls: ["https://bed2go.com/photo/listings/1-1.jpg", "https://bed2go.com/photo/listings/1-2.jpg"]
      }
    },
    users: {
      1: {
        id: 1,
        firstName: "Marc",
        lastName: "Dupont",
        email: "Marc007D@gmail.com",
        imgUrl: "https://bed2go.com/photo/users/1-1.jpg"     
      },
      2: {
        id: 3,
        firstName: "Lucy",
        lastName: "Luo",
        email: "lucyluo08@gmail.com",
        imgUrl: "https://bed2go.com/photo/users/2-1.jpg"
      }
    },
    reservations: {
      1: {
        id: 1,
        userId: 2,
        listingId: 1,
        numGuests: 2,
        startDate: 2016-11-07,
        endDate: 2016-11-11
      },
    },
    reviews: {
      1: {
        id: 1,
        listingId: 1, 
        reviewerId: 2,
        cleanliness: 5,
        accuracy: 5,
        communication: 5,
        location: 5,
        checkIn: 5,
        value: 5,
        comment: "The place was very cosy and clean! Would recommend, thank you!"
      },
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review fields cannot be blank"],
  },
  session: { 
    currentUserId: 3,
    currentUserReservations: [1]
  }
}
```