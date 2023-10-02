# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the ```/signup``` page: 
    * I would like to be able to enter my name, username, email, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

### Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the ```/login``` page:
    * I would like to be able to enter my username/email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the form so that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find button on the ```/login``` page that allows me to visit the site as a guest without signing up or logging in.
  * When I'm on the ```/login``` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user so that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy-to-find log out button in the user menu.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page so that I can easily log out and keep my information secure.
## 

## 1. Teas

### Posting Teas

* As a logged in user, I want to be able to post a new tea for other users to interact with.
  * When I'm on the ```/teas/new``` page:
    * I can submit information about the tea name, company, type, availability, certifications, ingredients, caffeine level, and any additional info for display on the website.
* As a logged in user, if I make a mistake while creating a tea, I want useful error messages to indicate what I'm doing wrong (a.k.a. validation).
* As an logged in user, when I successfully create a tea, I want to see its details page immediately.

### Viewing Teas

* As a logged in or logged out user, I want to be able to view a selection of the highest rated teas.
  * When I'm on the ```/teas``` page:
    * I can view a grid of the highest rated teas so that I can read and interact with the teas posted by website users.
  * When I'm on the ```/teas/:id``` page:
    * I can view the details of the selected tea, which includes details about the following:
      * User that posted the tea
      * Tea Type, Ingredients, Flavors, Availability, Caffeine Levels, Certifications
      * Additional information about the tea as how the company describes it
      * Average Tasting Note Score, all associated Tasting Notes, as well as total number of Tasting Notes 

### Updating Teas

* As a logged in user, I want to be able to edit my posted tea by clicking an edit button associated with the tea. 
  * When I'm on the ```/teas/:id``` or ```/users/:id/tealog``` pages:
    * I can click "Edit tea info" or "Edit" to make permanent changes to the tea that I posted so that I can fix any errors I make while posting my tea.

### Deleting Teas

* As a logged in user, I want to be able to delete my teas by clicking a delete button associated with the tea.
  * When I'm on the ```/teas/:id``` or ```/users/:id/tealog``` pages:
    * I can click "Delete" to permanently delete a tea that I posted.
* As an logged in user, I want to be prompted to confirm deleting a tea before it happens.

## 2. Tasting Notes

### Posting Tasting Notes

* As a logged in user, I want to be able to post a new Tasting Note for other users to view and interact with.
  * When I'm on the ```/teas/:id``` page for a specific tea:
    * I can submit information about the tea score, how much tea and water I used, how I brewed my tea, the flavors and scents I noticed, as well as additional notes I may have. 
* As a logged in user, if I make a mistake while creating a Tasting Note, I want useful error messages to indicate what I'm doing wrong (a.k.a. validation).
* As an logged in user, when I successfully create a Tasting Note, I want to see it on the respective tea's detail page.

### Viewing Tasting Notes

* As a logged in or logged out user, I want to be able to view a list of Tasting Notes that other users have written, as well as those written by me.
  * When I'm on the ```/teas/:id``` page for a specific tea:
    * I can view a grid of the most recent Tasting Notes posted by myself and/or other website users.
  * When I'm on the ```/users/:id/tearatings``` page:
    * I can view all the Tasting Notes that I have posted.
* As a logged in or logged out user, I can view the average score rounded to the nearest integer on any page that displays the associated tea's details.

### Updating Tasting Notes

* As a logged in user, I want to be able to edit my Tasting Note by clicking an edit button associated with the note. 
  * When I'm on the ```/teas/:id``` or ```/users/:id/tearatings``` pages:
    * I can click "Edit" to make permanent changes to the Tasting Note that I posted so that I can fix any errors I make while posting my Tasting Note.

### Deleting Tasting Notes

* As a logged in user, I want to be able to delete my Tasting Notes by clicking a delete button associated with the note.
  * When I'm on the ```/teas/:id``` or ```/users/:id/tearatings``` pages:
    * I can click "Delete" to permanently delete a Tasting Note that I posted.
* As an logged in user, I want to be prompted to confirm deleting a Tasting Note before it happens.