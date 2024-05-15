# User-facing routes

## `/login`

### Log in page

This page displays a log in form

- `GET /login`
- `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

- `GET /signup`
- `POST /signup`

## `/` (Home Page)

This page displays featured restaurants, places you might like, and all stores as well as a navigation bar with login/signup or logout buttons.

- `GET /`

## Restaurants

## `/new-restaurant`

This page displays a form with which a logged in user can craft a new restaurant, as well as a navigation bar with login/signup or logout buttons.

- `POST /new-restaurant`

## `/restaurant/:restaurantId`

This page displays individual restaurant along with reviews and menu items, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the restaurant, this page also displays an update and delete button. Logged in users can update and delete (their own) review(s) if they are not the owner of the restaurant.

## Restaurants

- `POST /new-restaurant`

- `GET /restaurants` (see all restaurants)
- `GET /restaurants/:restaurantId` (see individual restaurant)
- `POST /restaurants/:restaurantId` (update restaurant)
- `DELETE /restaurants/:restaurantId` (delete restaurant)

## Reviews

- `POST /restaurants/:restaurantId/reviews` (create review)

- `GET /restaurants/:restaurantId/reviews/:reviewId` (get individual review)
- `POST /restaurants/:restaurantId/reviews/:reviewId` (update review)
- `DELETE /restaurants/:restaurantId/reviews/:reviewId` (delete review)

## Shopping Cart

- `GET /shopping-cart` (get shopping cart/ view all items added)

## Menu Items

- `POST /restaurants/:restaurantId/new-item` (create new menu item)

- `GET /restaurants/:restaurantId/menu` (see menu)
- `POST /restaurants/:restaurantId/menu/:itemId` (update menu item)
- `DELETE /restaurants/:restaurantId/menu/:itemId` (delete menu item)
