## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `Navigation`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `RestaurantIndex`
    + `RestaurantIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `OrderIndex`
    + `OrderIndexItem`
  + `RestaurantIndex`
+ `/orders/new`
  + `OrderForm`
+ `/orders/:orderId`
  + `OrderShow`
+ `/orders/index`
  + `OrderIndex`
