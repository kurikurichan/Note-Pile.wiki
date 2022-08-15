# User Stories

## Users

### Splash Page
- As a site visitor or a registered user, I want to land on an stylish splash page that shows me exactly what the site is about, and has clear buttons that I can follow to log in or sign up
  - So that I can understand the site's purpose
  - So that I can easily make an account if I want to 
  - So that I can sign in
- As a registered user, I want to see what is new on the site and easily find a log in button
  - So that I can log in 

**Acceptance Criteria**
* Page should be clear enough to make someone understand the site and want to use it 
* Page should clearly show the purpose of the site
* Log in and signup buttons should be easily accessible

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I should be able to upload a picture (for now a URL) for my account 
    - I would like the website to log me in upon successful completion of the sign-up form
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

**Acceptance Criteria**
* Form should match the overall design of the site 
* Upon successful account creation, user should be redirected to their "home" view (like a view of their private messages)
* When failing to register, the form should be repopulated with user's prior input
* Error messages should also be displayed with failed registration

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a login form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the login form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

**Acceptance Criteria**
* Form should be a similar style to the signup form  
* Upon successful login, user should be redirected to home page
* When login fails, the form should be repopulated with user's valid prior input except for password
* An error message should display when login fails

### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

**Acceptance Criteria**
* On login & signup pages, have a "Demo User" button to use site as a normal user
* Should follow same route as login and signup

### Log Out
- As a logged in user, I want the log out button to be in an intuitive place
  - While on any page of the site:
    - I can log out of my account and be redirected to a login page.

**Acceptance Criteria**
* Logout button should be in a user dropdown menu (in Evernote it's on the top left)
* Upon logout, redirect to splash page

## Notebooks
- As a logged in and authorized user, I would like to have a home page where I can see my notebooks.
  - So that I may easily access their functionality
  - So that I may select whichever one I want by their title
- I want to be able to change the name of the notebook. If I delete the notebook, I would like a notification to stop me from deleting it if I did not intend to 

**Acceptance Criteria**
- Notebooks should have full CRUD
- Deletion should have a notification 
- Notebooks should show in the home view in a dropdown 
- Clicking a notebook leads to that notebook's page


## Pages
- As a logged in and authorized user, I would like to see the pages of my notebooks when viewing that notebook
  - So that I may access the different pages and input data into them.
- I want to be able to change any pages in my notebook, and be able to delete them.
- Upon deletion, they should go to the trash, so that if I deleted them by accident, I can get them back. 
- I would also like to be able to do whatever i want into these pages- for example, have a to do list ability with checkmarks.

**Acceptance Criteria**
- Pages show when clicking on a notebook
- Pages should render in a list, showing their title and short excerpt of text from them
- Pages should be easy and dynamic to edit
- Upon deletion, pages go to the trash, where they can then be permanently deleted
- BONUS: We want search so we can search our pages in each notebook
- BONUS: We want the ability to make a to-do list


## Trash
- As a logged in and authorized user, I would like my deleted notes to be stored somewhere in case I need them again.
  - Just in case I deleted something I still need
- I would like to be able to retrieve my notes from the trash if needed
- I would like to be able to empty my trash when it gets too full 

**Acceptance Criteria**
- Trash should be able to be emptied (permanently delete all of those trashed pages)
- Trash notes can be restored to their notebooks
- A registered user can only have access to their own pages
- Only does read & update

## Scratches
- As a logged in and authorized user, I would like a little scratch pad to appear on my home page, that I can put a quick note in.
  - So I may have easy and quick to access notes
- The little scratch pad is always there and I cannot delete it, only change what is on the inside

**Acceptance Criteria**
- Scratch cannot be deleted
- Only does read & update

