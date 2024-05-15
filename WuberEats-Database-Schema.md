<!-- `Feel free to add or change anything below no hard feelings!!!!!!!` -->

## Database Schema Design

![wuberEats-database-schema]

[wuberEats-database-schema]: https://res.cloudinary.com/dyr9v2ynr/image/upload/v1715722885/bound2_pi5pi4.png

# **Users Schema**

## `Users`


<!-- `this is a user table with an enum option to choose between a customer and a owner. I believe this is the best way for simplicty but if anyone has other ideas shoot em` -->

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstname   | string(25)    | not null,                 |
| lastname    | string(25)    | not null                  |
| username    | string(25)    | not null                  |
| email       | string(25)    | not null                  |
| role        | string    | not null ("customer","owner)|
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


# **Restaurant Schema**

## `Restaurant`

 `A restaurant can be created if a user is logged in, and managed if the logged in user owns that restaurant. If not logged in no access to form .`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| owner_id     | integer   | foreign key to users.id   |
| name        | string(50)    | not null,                 |
| address     | string(100)    | not null,                 |
| phone_number| integer   |                           |
| cuisine     | string(15)    | not null                  |
| description | string(255)    | not null                  |
|hours_of_operation| string(255)    | not null,            |
|delivery_radius | integer   |                        |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## **Menu Schema**

## `menu`

 `Only if a restaurant exists and the logged in user is the restaurant owner can menu items be added or changed. If theres no restaurant the create_menu will not show up.`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| restaurant_id | integer  | foreign key to restaurant.id |
| name        | string(50)    | not null,                 |
| description | string(255)    | not null                  |
| price       | string(50)    | not null                  |
|category     | string(50)    | not null,                 |
|is_available | boolean   | Default True              |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |


## **Reviews Schema**

## `Reviews`

 `a customer from user can only leave a review `

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| review      | string    | not null,                 |
| rating      | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |
| user_id     | integer   | foreign key to users.id   |
| restaurant_id| integer  | not null, foreign key    |

## **Customer Cart Schema**


## `Cart`

 `A user can only add to cart menu_items from a restaurant to cart` `01001000 01100001 01110110 01100101 00100000 01100001 00100000 01100111 01101111 01101111 01100100 00100000 01100100 01100001 01111001`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | integer   | not null, primary key     |
| user_id      | integer   | not null, foreign key     |
| menu_item_id | integer   | not null, foreign key     |
| total_price  | integer   |                           |
| quantity     | integer   |                   |
| status       | string    |                  |
| created_at   | datetime  | not null                  |
| updated_at   | datetime  | not null                  |

We might use the customer cart, Joe might manipulate state for the cart and have it solely exist in the state



