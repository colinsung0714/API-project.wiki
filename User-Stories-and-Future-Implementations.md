# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I click the `sign-up' button in user profile button:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I click the `log-in button' in user profile button:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `user-profile-button`:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page.
      * So that I can easily log out to keep my information secure.

## Spot

### Landing Page - List of All Spots

* As a site visitor or authenticated user, I want to see a list of spots offered for rent with a thumbnail image, location, and price.

### Spot Details

* As a site visitor or authenticated user, I want to see a minimum of 1 image (preview image) on the spot's details page with:
  * The location, with the country
  * 1-5 spot images
  * The host's name
  * A description
  * The price

### Rating and Review

* As a site visitor or authenticated user, when viewing the home page, I want to see the rating of each spot (average rounded to 1 decimal place).
* As a site visitor or authenticated user, when viewing a spot's details, I want to see the reviews posted for that spot. Starting with the most recent.
* As an authenticated user, if there are no reviews yet, I should see a prompt encouraging me to leave the first review.
* As a site visitor or authenticated user, I want to see the average rating for the spot rounded to the nearest single decimal place, followed by the number of reviews posted for that spot.

### Create a New Spot

* As an authenticated user, I want to create a spot to include in the listings.
* As an authenticated user, if I make a mistake while creating a spot, I want useful error messages (a.k.a. validation).
* As an authenticated user, when I successfully create a spot, I want to see its details immediately.

### Manage Spots

* As an authenticated user, I want to be able to view the spots I have posted in one place.
* As an authenticated user, I want to be able to update a spot I posted.
* As an authenticated user, I want to be able to delete a spot I posted.
* As an authenticated user, if I have not posted any spots, I want to see a friendly message.

### Update a Spot

* As an authenticated user, I want to update a spot I created.

### Delete a Spot

* As an authenticated user, I want to delete a spot I created.
* As an authenticated user, I want to be prompted to confirm deleting a spot before it happens.

## Review

### Post a Review

* As an authenticated user, when viewing a spot's details, I want to leave a review about that spot.
* As an authenticated user, when posting a review, I want to set a star rating from 1 to 5.
* As an authenticated user, when posting a review, if I forgot to enter text or a rating for the message, I want to see a friendly error.

### Update a Review

* As an authenticated user, I want to be able to update a review I posted.

### Delete a Review

* As an authenticated user, I want to be able to delete a review I posted.

## Booking

### Viewing Booking

* As a logged in user, I want to view all bookings.
 
### Updating Booking

* As a logged in user, I want to be able to edit my booking by clicking an 'change reservation' button in booking detail page.

### Deleting Booking

* As a logged-in user, I would like the option to cancel my booking by clicking on a 'cancel reservation' button on the booking detail page.







