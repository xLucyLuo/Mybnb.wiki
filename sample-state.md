```js
{
  entities: {
    listings: {
      1: {
        id: 1,
        title: "Super renovated studio in the quiet old town",
        description: "Very nice independent furnished studio totally renovated in the city center.",
        location: "9 Rue des Jardins, Strasbourg, Alsace 67000, France",
        currency: "CAD",
        price: 60,
        price_units: "per night",
        other_fees: [47, 23, 2],
        other_fees_type: ["Cleaning fee", "Service fee", "Occupancy taxes and fees"],
        features: ["Body soap", "Bed linens", "Wifi", "Kitchen", "Paid parking lot on premises", "Self check-in", "TV"],
        host_id: 1,
        start_date: 2015-07-03,
        end_date: undefined,
        imgUrls: ["https://bed2go.com/photo/listings/1-1.jpg"]
      },
      2: {
        id: 2,
        title: "Best location! Japanestay Apartment Hotel",
        description: "The machiya is a traditional wooden historical house.",
        location: "本町４丁目71-10, 高山市, 岐阜県 506-0011, Japan",
        currency: "CAD",
        price: 114,
        price_units: "per night",
        other_fees: [38, 22],
        other_fees_type: ["Cleaning fee", "Service fee"],
        features: ["Wifi", "Kitchen", "Free parking lot on premises", "Washer", "Air Conditioning", "Hot Tub"],
        host_id: 2,
        start_date: 2017-05-11,
        end_date: undefined,
        imgUrls: ["https://bed2go.com/photo/listings/2-1.jpg", "https://bed2go.com/photo/listings/2-2.jpg"]
      }
    },
    users: {
      1: {
        id: 1,
        username: "Marc007",
        email: "Marc007@gmail.com",
        imgUrl: "https://bed2go.com/photo/users/1-1.jpg"     
      },
      2: {
        id: 2,
        username: "Naoko123",
        email: "Naoko123@gmail.com",
        imgUrl: "https://bed2go.com/photo/users/2-1.jpg"
      },
      3: {
        id: 3,
        username: "xlucyluo",
        email: "lucyluo08@gmail.com",
        imgUrl: "https://bed2go.com/photo/users/3-1.jpg"
      }
    },
    reservations: {
      1: {
        id: 1,
        user_id: 3,
        listing_id: 1,
        guests: 2,
        start_date: 2016-11-07,
        end_date: 2016-11-11
      },
      2: {
        id: 2,
        user_id: 3,
        listing_id: 2,
        guests: 6,
        start_date: 2019-03-29,
        end_date: 2019-03-30
      }
    },
    reviews: {
      1: {
        id: 1,
        reservation_id: 1, 
        reviewer_id: 3,
        receiver_id: 1,
        rating: 5,
        comment: "The place was very cosy and clean! It was also convenient to the bus stop and in a good neighbourhood :) The room and kitchen was fully equipped as well! Would recommend, thank you!"
      },
      2: {
        id: 2,
        reservation_id: 1, 
        reviewer_id: 1,
        receiver_id: 3,
        rating: 5,
        comment: "Awesome guest, highly recommended to all other airbnb hosts."
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Listing description cannot be blank"],
  },
  session: { currentUserId: 3 }
}
```