# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the sign-up modal:
    * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the login and sign-up modal to allow me to visit the site as a guest without signing up.
  * When I'm on the login or sign-up modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.


### User Profile
* As a logged in user, I want to be able to access a page showing all of my recent activity and any beers or breweries I have created.
  * When I'm on any page:
    * I can open the user menu and find an option labeled "My Profile"
      * So I can view, edit, and delete my Beers, Breweries, and Check-Ins
* As a logged in or logged out user, I want to be able to access a page for any user showing their recent activity and any beers or breweries they have created.
  * When I'm on the `/users/:user_id` page where I am the current profile's user:
    * I can view, edit, and delete my Beers, Breweries, and Check-Ins
  * When I'm on the `/users/:user_id` page where I am NOT the current profile's user:
    * I can view the user's Beers, Breweries, and Check-Ins



## Breweries

### Create a Brewery

* As a logged in user, I want to be able to add my own brewery to the site.
  * When I'm on any page:
    * I can open the user menu and find an option labeled "Add a Brewery"
      * So I can add my own Brewery to share
  * When I'm on the `/users/:user_id` page where I am the current profile's user:
    * I can find a button labeled "Add a Brewery"
      * So I can add my own Brewery to share
  * When I'm on the `/breweries/new` page:
    * I can specify the name, type, address, logo image, description, and website url of the Brewery
      * So that this Brewery is accessible to other users
    

### View a Brewery
* As a logged in _or_ logged out user, I would like to be able to view the details of a specific brewery.
  * When I'm on the `/breweries/:brewery_id` page:
    * I can view the details of the specific Brewery, as well as any Beers or Check-In's associated with the Brewery
      * So that I can learn about the Brewery

* As a logged in _or_ logged out user, I would like to be able to view a general selection of all breweries, through a "Breweries" button at the top of my screen.
  * When I'm on the `/breweries` page:
    * I can view all Breweries
      * So that I can see which Breweries are trending and discover new Breweries/Beers

* As a logged in user _or_ logged out user, I would like to be able to view Breweries that another user or I have created through a button labeled "Breweries" on their profile page.
  * When I'm on the `/users/:user_id` page and I am NOT the current profile user:
    * I can see a list of all Breweries a user has created
      * So that I can review what Breweries the user has created in the past
  * When I'm on the `/users/:user_id` page where I am the current profile's user:
    * I can see a list of all Breweries I have created
      * So I can view, edit, and delete my Breweries


### Update a Brewery
* As a logged in user, I would like to be able to edit the details of Breweries I have created through an "Edit" button.
  * When I'm viewing all of my created Breweries at `/users/:user_id`:
    * I can click "Edit" to make permanent changes to Breweries that I have created.
      * So that I can make any necessary updates to my Brewery's information.


### Delete a Brewery
* As a logged in user, I want to be able to delete my Breweries by clicking a "Delete" button associated with the Brewery.
  * When I'm viewing all of my created Breweries at `/users/:user_id`:
    * I can click "Delete" to permanently delete a Brewery I have created
      * So that I can remove my Brewery info if I no longer wish for it to be public or associated with OnTap.


## Beers

### Create a Beer

* As a logged in user, I want to be able to add a new Beer to the website.
  * When I'm on the `/beers/new` page:
    * I can specify the Beer name, Brewery name, ABV, IBU, style, and description of the Beer
      * So that I and others can share our experience with this Beer through Check-In's, as well as view others' experiences with the Beer


### View a Beer
* As a logged in _or_ logged out user, I would like to be able to view the details of a specific Beer, as well as view others' experiences with the Beer.
  * When I'm on the `/beers/:beer_id` page
    * I can see the details of the specific Beer 
      * So that I can decide if I want to try the Beer

* As a logged in _or_ logged out user, I would like to be able to view a general selection of all Beers, through a "Beers" button at the top of my screen.
  * When I'm on the `/beers` page:
    * I can view a selection of all Beers
      * So that I can see which Beers are trending and discover new Breweries/Beers

* As a logged in _or_ logged out user, I would like to be able to view a listing of the Beers associated with a certain Brewery.
  * When I'm on the `/breweries/:brewery_id` page:
    * I can see a list of all Beers associated with the specified Brewery
      * So that I can discover the beers this Brewery produces

* As a logged in user _or_ logged out user, I would like to be able to view Beers that another user or I have created for through a button labeled Beers on their profile page.
  * When I'm on the `/users/:user_id` page and I am NOT the current profile user:
    * I can see a list of all Beers a user has created
      * So that I can review what Beers the user has created in the past
  * When I'm on the `/users/:user_id` page where I am the current profile's user:
    * I can see a list of all Beers I have created
      * So I can view, edit, and delete my Beers
  

### Update a Beer
* As a logged in user, I would like to be able to edit the details of Beers I have created through an "Edit" button.
  * When I'm viewing all of my created Beers at `/users/:user_id`:
    * I can click "Edit" to make permanent changes to Beers that I have created.
      * So that I can make any necessary updates to my Beer's information.  


### Delete a Beer
* As a logged in user, I want to be able to delete my Beers by clicking a "Delete" button associated with the Beer.
  * When I'm viewing all of my created Beers at `/users/:user_id`:
    * I can click "Delete" to permanently delete a Beer I have created
      * So that I can remove my Beer info if I no longer wish for it to be public or associated with OnTap.


## Check-Ins

### Create a Check-In
* As a logged in user I would like to be able to submit a Check-In form detailing my experience drinking the beer.
  * When I'm on the `/beers/:beer_id` page:
    * I can click a button below the beer description that reads "Check In!" that opens the Check-In form modal
      * So I can share my thoughts and opinions with my friends and the greater community

### Read Check-Ins
* As a logged in or logged out user I would like to be able to view all Check-Ins for a specific beer
  * When I'm on the `/beers/:beer_id` page:
    * I can view a feed of the most recent Check-Ins for the beer
      * So I can see which users have tried this beer and their thoughts on it

* As a logged in user I can see all of my own and others' past Check-Ins
  * When I'm on the `/users/:user_id` page:
    * I can view a feed of the user's recent Check-Ins

### Delete a Check-In
* As a logged in user I would like to be able to delete any Check-Ins I have made
  * When I'm on the `/users/:user_id` or the `/beers/:beer_id` page:
    * I can click a "delete" option on any of my Check-Ins
      * So I can remove any errant Check-Ins or Check-Ins I no longer wish to be public



## Comments 
### Create a Comment
* As a logged in user I would like to be able to submit a Comment form to reply to my own or another user's Check-In
  * When I'm on the `/beers/:beer_id` or the `/users/:user_id` page:
    * I can click an "Add Comment" button on a Check In
      * So I can interact with my fellow users

### Read Comments
* As a logged in _or_ logged out user I would like to be able to view all Comments on all Check-Ins
  * When I'm on the `/beers/:beer_id` page:
    * I can click a "Show Comments" button on a Check In
      * So I can see what other users have to say about Check-Ins

### Update Comment
* As a logged in user I would like to be able to edit the content of my Comments
  * When I'm on the `/beers/:beer_id` page and there is a Comment that belongs to me:
    * I can click an "Edit" button on my Comment
      * So that I can fix any mistakes I made in my Comment

### Delete Comment
* As a logged in user I would like to be able to delete my Comments
  * When I'm on the `/beers/:beer_id` page and there is a Comment that belongs to me:
    * I can click a "Delete" button on my Comment
      * So that I can remove any Comments I no longer wish to exist on the OnTap website


## Cheers (Likes)

### Create a Cheer
* As a logged in user I would like to be able to Cheer another user on their Check In
  * When I'm on the `/beers/:beer_id` or the `/users/:user_id` page:
    * I can click a "Cheers!" button on a Check-In
      * So that I can let another user know I like their activity
      
### Read Cheers
* As a logged in _or_ logged out user I would like to be able to view how many Cheers a Check In has, and who has given the Cheers
  * When I'm on the `/beers/:beer_id` or the `/users/:user_id` page:
    * I can see on each Check-In how many Cheers each Check-In has
    * I can click a button to show who has given Cheers to a Check-In
      * So that I can see how popular a Check-In is

### Delete a Cheer
* As a logged in user I would like to be able to undo my Cheers to another user on their Check In
  * When I'm on the `/beers/:beer_id` or the `/users/:user_id` page:
    * I can click a "Cheers!" button on a Check-In that I have given Cheers
      * So that I can undo any errant Cheers


## Friends

## Lists
