# User Stories

## Users

### Splash Page
- As a site visitor or a registered user, I want to land on an exciting splash page that shows me exactly what the site is about, and has clear buttons that I can follow to log in or sign up
  - So that I can understand the site's purpose
  - So that I can easily make an account if I want to 
  - So that I can sign in
- As a registered user, I want to see what is new on the site and easily find a log in button
  - So that I can log in 

**Acceptance Criteria**
* Page should be exciting enough to make someone want to use it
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
* Logout button should be in the gear dropdown (on discord it's on the bottom left and drops "up")
* Upon logout, redirect to splash page
