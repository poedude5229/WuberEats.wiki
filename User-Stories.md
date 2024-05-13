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
  * I would like to be able to see an individual restaurant on the `/restaurants/:id
    * So that i can look at the restaurant and what they provide for the food i want to order

### Updating restaurants 

* As a logged in user, i want to be able to edit the restaurants that i have posted by clicking an edit button associated with the restaurant
   * When I'm on `restaurants/id` i would like to be able to make permanent changes that update the restaurant 
     * when i click the edit button i would like to be able to be given a form to change the data and show any errors that i may have 
     induced with the new info

### Deleting restaurants 

* As a logged in user, I want to be able to delete my restaurants by clicking a Delete button associated with the restaurant anywhere that a restaurant appears.
  * When I'm on the `/restaurant/:id `,
    * I can click "Delete" to permanently delete a restaurant I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
      







