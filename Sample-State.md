```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Thomas",
        lastName: "Ly",
        email: "ILoveAppAcademy@gmail.com"
      }, 
      2: {
        id: 2,
        firstName: "Chris",
        lastName: "Cheasty",
        email: "IHeartAppAcademy@gmail.com"
      },
      3: {
        id: 2,
        firstName: "Paulo",
        lastName: "Bocanegra",
        email: "DudeDudeDude@gmail.com"
      }
    },
    listings: {
        1: {
           id: 1, 
           name: "Cool Ocean Beach House",
           description: "A house with a crazy view of ocean beach",
           price: 530,
           address: "1111 Ocean Beach Drive, 12345, San Francisco",
           coordinates: "12312312332, 123123123312",
           amenities: "Wifi OceanView HotTub",
           numOfGuests: 10,
           numOfBaths: 1,
           numOfBedrooms: 5,
           ownerId: 3,
        }
    }, 
    reservations: {
        1: {
           id: 1, 
           listingId: 1,
           renterId: 2,
           numOfGuests: 10,
           checkInDate: 2023-07-14 3:00:00,
           checkOutDate:  2023-07-16 12:00:00
        }
    },
    reviews: {
        1: {
           id: 1, 
           reviewer_id: 1,
           rental_id: 1,
           rating: 5,
           body: "Super sick and clean place"
        }
    }
  },
  ui: {
    loading: true,
    modal: true
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 2 }
}
```






