# Users

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in 
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

# Events

## Creating Events
* As a logged-in user, I want to be able to create and host my own event
  * While on the 'events/new' page:
    * I can write about an upcoming event I am planning and post it
      * So that I can advertise the event and inform other users what it is about

## Viewing Events
* As a logged-in user, I want to be able to see all the events happening near me
  * While on the Yard Hunters '/' page:
    * I can scroll down to see all the events happening near me
      * So I can read and plan to go to these events
* As a logged-in user, I want to be able to see a specific event and all its details
  * While on the 'events/:event_id' page:
    * I want to be able to see the event details such as the place, the host, date, and time of the event
      * So I can plan to go to this event

## Editing Events
* As a logged-in user, I want to be able to edit any future events I have posted
  * While on the 'events/:event_id' or 'users/:user_id/events' pages:
    * I want to be able to click an update button to make changes to an event I am hosting
      * So that I can fix any errors I make or new updates about my event.

## Deleting Events
* As a logged-in user, I want to be able to delete any future events I have posted
  * While on the 'events/:event_id' or 'users/:user_id/events' pages:
    * I want to be able to click a delete button to delete a canceled event
      * So that I can delete any events that are no longer happening
 
# Items For Sale

## Creating Items
* As a logged-in user, I want to be able to create a post for an item
  * While on the 'items/new' page:
    * I can write about an item I am planning to sell and post it
      * So that I can advertise that item and inform other users where they can buy it

## Viewing Items
* As a logged-in user, I want to be able to see all the items being sold around me
  * While on the '/market' page:
    * I can scroll down to see all the items being sold near me
      * So I can read and see if I want to buy that item
* As a logged-in user, I want to be able to see a specific item and all its details
  * While on the 'items/:item_id' page:
    * I want to be able to see the item details such as the photos, condition, and price
      * So I can plan to buy this item

## Editing Events
* As a logged-in user, I want to be able to edit any items I have posted
  * While on the 'items/:item_id' or 'users/:user_id/items' pages:
    * I want to be able to click an update button to make changes to an item I am selling
      * So that I can fix any errors I make or new updates about my item.

## Deleting Events
* As a logged-in user, I want to be able to delete any items I have posted
  * While on the 'items/:item_id' or 'users/:user_id/items' pages:
    * I want to be able to click a delete button to delete an item I am no longer selling
      * So that I can delete any items that are no longer available


