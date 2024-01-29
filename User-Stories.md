# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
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

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` modal to allow me to visit the site as a guest without signing up.
  * When I'm on the `/login` modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Toasts.
      * So that I can easily log out to keep my information secure


## Breweries

### Create a Brewery

* As a logged in user, I want to be able to add my own brewery to the website.
  * When I'm on the `/breweries/new-brewery` page:
    * I can specify the name, type, address, logo image, description, and website url of the Brewery
    

### View a Brewery
* As a logged in _or_ logged out user, I would like to be able to view the details of a specific brewery
  * When I'm on the `/breweries/:brewery_id` page:
    * I can view the details of the specific Brewery, as well as any photos or Check-In's associated with the Brewery
* As a logged in _or_ logged out user, I would like to be able to view a general listing of all breweries, through a Breweries button at the top of my screen

  

## Beers

### Create a Beer

* As a logged in user, I want to be able to add a new Beer to the website
  * When I'm on the `/beer/new-beer page`:
    * I can specify the Beer name, Brewery name, ABV, IBU, style, and description of the Beer
    * So that I and others can share their experience with this Beer through Check-In's, as well as view others' experiences with the Beer


### View a Beer
* As a logged in _or_ logged out user, I would like to be able to view the details of a specific beer, as well as view others' experiences with the Beer.
* As a logged in _or_ logged out user, I would like to be able to view a general listing of all beers, through a Beers button at the top of my screen
* As a logged in user, I would like to be able to view Beers that I have drank through a button labeled Beer History
* As a logged in user I would like to be able to submit a Check-In form detailing my experience drinking the beer
  * So I can share my thoughts and opinions with my friends and the greater community


### Update a Beer
* As a logged in user, I would like to be able to edit the information for a Beer that I have added to the website.



## Check-Ins


## Comments 


## Toasts/Likes


## Friends

