    {
      session: {
        currentUser: {
          id: 1,
          username: "Jesse"
        }
      }

      errors: {
        logIn: [],
        signUp: [],
        createReview:[]
      }
      entities: {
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
        users:{
          1:{
            id: 1,
            username: "Billy Bob",
          }
          2:{
            id: 2,
            username: "John Doe"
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
    }