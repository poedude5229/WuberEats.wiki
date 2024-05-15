# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, firstname, lastname, phone number, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.



### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.


### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying restaurants and there items.
     * I would like to show a logout button only when i am logged in 
      
### Wuber Eats

### Create Restaurant

* As a logged in user, I want to be able to be able to post a new restaurant.
  * When I'm on the `/new-restaurant ` page:
    * I can fill out and submit a new restaurant.
      * So that I can provide the people in my area with great food.

### Viewing restaurants 

* As a logged in _or_ logged out user, i want to be able to see a list of all of the restaurants in my area on the `/restaurants`
  * I would like to be able to see an individual restaurant on the `/restaurants/:restaurantId
    * So that i can look at the restaurant and what they provide for the food i want to order


### Posting a Restaurant 
* As a logged in user i would like to be able to post a new restaurant to serve food to the people in my area on `/new-restaurant`
    * i would like to be able to add a address, a name, the type of food we serve, description, hours, phone number
      * i would like to be able to be redirected to see the restaurant i created. Once i hit the create a restaurant button
 

### Updating restaurants 

* As a logged in user, i want to be able to edit the restaurants that i have posted by clicking an edit button associated with the restaurant 
   * When I'm on `/restaurants/:restaurantId` i would like to be able to make permanent changes that update the restaurant 
   * when i click the edit button i would like to be able to be given a form to change the data and show any errors that i may have 
     induced with the new info

### Deleting restaurants 

* As a logged in user, I want to be able to delete my restaurants by clicking a Delete button associated with the restaurant anywhere that a restaurant appears.
  * When I'm on the `/restaurants/:restaurantId `,
  * I can click "Delete" to permanently delete a restaurant I have posted.
  * So that when I realize I shouldn't have publicly said something, I can easily remove it.

### View Reviews 
* As a logged in user or logged out user i would like to be able to see the reviews with a start rating for each restaurant
   * As a logged in user i would like to be able to see my review if i posted one with a update/delete button
   * On the review i would like to see a description, a star rating, the name of the reviewer and the date


### Post a review 
* as a logged in user i would like to be able to post a review with a description and a star rating
   * when I'm on the `/restaurants/:restaurantId/reviews` page i would like to have a form where i can share my opinion of this place
   * i want to be able able to write and submit this review and have it update in the reviews section


### Update a review 
 * as a logged in user, if i created a review i would to be able to update it at `/restaurants/:restaurantId/reviews`
    * i want to be able to click a button to update my review in case i changed my opinion of the restaurant 
      * i want to be able to change my star rating to my new rating 
      * when i click update review button i would like the review data to change

### Delete a review
  * as a logged in user if i created a review i would like to be able to delete it at `/restaurants/:restaurantId/reviews`
     * when i delete this review i would like a button to come back to post another review if i ever decide to
     * i would like the website to delete all of the data and update the review information

### View shopping cart
  * as a logged in user i would like to be able to see my shopping cart and all the items that i want inside of it
     * i would like a remove button, and a interface to display an image of what the item is and the price of the cart with a checkout button
     * when i click on the shopping cart icon i would like a pop up of the cart on the right side of the screen

### Post in shopping cart
   * as a logged in user i would like to be able to add food from the restaurant i choice to purchase
      * i would like an add button to add to the shopping cart with whatever food i want
      * i would like it to update whenever i change items

### Update my shopping cart 
  * as a logged in user i would like to be able to update whats in my cart 
    * when there is nothing in my cart i would like to be able to add a new menu item

### Delete menu item from my cart
  * as a logged in user i would like to be able to delete any items that are in my cart
     * i would like there to be a delete button
     * when i click the delete button i would like menu item i want deleted to be taken out of my cart

### Order items in my cart
* as a logged in user i would like to be able to checkout the items that are in my cart
   * i would like a checkout button with the subtotal of the cart
      * when i click checkout i would like my cart to be empty and i would like to get information on my order
      * i would also like the subtotal to be reset to 0.00


 ### Viewing Menu items

* As a logged in user or a logged out user i would like to be able to see the list of menu items a restaurant has on `/restaurants/:id/menu-items
    * i would like to be able to see pictures of the food provided with a name, the price and the rating of the dish
    * i would like to be able to click on a plus button and add that menu item to my cart
    * i would like a heading to show the featured items of that restaurant

### Post Menu item
* as a logged in user that created a restaurant i would like to be able to post a new menu item for my restaurant at `/restaurants/:restaurantId/new-item`
   * when i click on an add a menu item button i would like a form to pop up where i can input all the data i want to add
   * when i post the new menu item i would like it to show up underneath my restaurant 
   * if someone is not logged in and did not make the restaurant, I don't want them to be able to post a new item

### Update a menu item 
* as a logged in user that created a restaurant i would like to be able update a current menu item at `/restaurants/:restaurantId/menu/:itemId`
    * when i click update menu item i would like it to take me to a form to update the menu item
    * when i submit the update form i would like the menu items details to be updated and the new information being shown

### Delete a menu item
* as a logged in user that created a restaurant i would like to be able to delete a menu item at `/restaurants/:restaurantId/menu/:itemId`
   * i would like there to be a delete button that pops up a warning are you sure you want to delete this menu item 
   * when i click yes on the warning i would like the page to delete my menu item and not show it on the page anymore
      







