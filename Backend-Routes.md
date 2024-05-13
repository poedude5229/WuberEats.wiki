Here are some backend routes the frontend is going to hit to get data

## Restaurants
 - "GET /api/restaurants"
    - A user, logged in or not, will see a list of all the restaurants
 - "POST /api/restaurants"
    - A user when logged in can post a restaurant adding it to the database
 - "GET /api/restaurants/:restaurantId"
    - A user, logged in or not, can see the details of a restaurant
 - "GET /api/restaurants/:restaurantId/menu"
    - This brings up the menu items for a specific restaurant whether or not user is logged in
 - "GET /api/restaurants/:restaurantId/reviews"
    - This brings up the reviews belonging to a specific restaurant

## Users
 - TODO: User backend routes