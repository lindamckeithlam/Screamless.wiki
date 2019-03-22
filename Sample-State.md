```js
{
  entities: {
    users: {
      1: {
        id: 1,
        lastName: "Mckeith",
        firstName: "Blueberry",
        phone: "714-650-0000",
        address: "91 South Central Ln, New York, NY 10001"
      },
       1: {
        id: 1,
        lastName: "Mckeith",
        firstName: "Lemon",
        phone: "954-650-1111",
        address: "15674 Riverside Dr, New York, NY 10001",
     }, 
     3: {
       id: 1,
        lastName: "Johnson",
        firstName: "Kathy",
        phone: "626-612-5510",
        address: "900 S. Park Ln, New York, NY 10075",
    },
    orders: {
      11: {
        id: 11,
        restaurant_id: 4,
        user_id: 2,
        items: ["Beef Meifun", "Beef Broccoli", "Veggie Chowmein", "Veggie Nuggets"],
        
      },
      25: {
        id: 11,
        restaurant_id: 4,
        user_id: 3,
        items: ["Chicken Meifun", "Chicken Broccoli", "Chicken Chowmein", "Cow Tongue"],
      }
    }
  },
   restaurants: {
      11: {
        id: 12,
        name: "McDonald's",
        description: "fine dining on a budget", 
        address: "123 Happy Fun Dr., New York, NY 10002",
        phone: "714-774-7700",
        
      },
      25: {
        id: 12,
        name: "Dirt",
        description: "all-vegan tasting menu restaurant",
        address: "45 Cornwall St., New York, NY 10002",,
        phone: "665-554-6670,
      }
    }
  },
   food_items: {
      11: {
        id: 11,
        category_id: 1,
        restaurant_id: 2,
        description: "Mexican Pizza with Sweet Basil and Spicy Curry",
        price: 20
        
      },
      25: {
        id: 11,
        category_id: 1,
        restaurant_id: 2,
        description: "Gluten-free pasta",
        price: 21
      }
    }
  },
  reviews: {
      20: {
        id: 11,
        body: "TOO SALTY...BUT DELICIOUS. THE SERVICE WAS BAD THO...BUT STILL GOOD.",
        rating: 5,
        restaurant_id: 3,
        reviewer_id: 5
      },
      21: {
        id: 12,
        body: "Food was too basic",
        rating: 4,
        restaurant_id: 3,
        reviewer_id: 5
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    reviewForm: ["Must Specify a Rating"],
  },
  session: { currentUserId: 27 }
}
```