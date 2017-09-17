        {
          session: {
            currentUser: {
              id: 1,
              username: "Jesse"
            }
          }

          errors: {
            logIn: {errors:[]},
            signUp: {errors: []},
            createReview: {errors:[]}
          }

          drinks: {
            1: {
              id: 1,
              name: "Moscow Mule",
              image_url: "www.google.com"
            }
            2: {
              id: 2,
              name: "Long Island Iced Tea",
              image_url: "www.google.com"
            }
          }

          locations: {
            1: {
              id: 1,
              name: "Trader Vics"
            }
            2: {
              id: 2,
              name: "El Rio"
            }
          }

          reviews: {
            1: {
              id: 1,
              drink_id: 1,
              location_id: 1,
              rating: 3,
              body: "The Drink was Okay"
            }
            2: {
              id: 2,
              drink_id: 1,
              location_id: 1,
              rating: 4,
              body: "The Drink was Mediocre"
            }
          }

















        }
