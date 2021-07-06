# Users

## Sign-Up

- As an unregistered user, I want to be able to sign up for the website via a sign-up form, either by clicking the sign up button on a simply designed nav-bar. Upon click, the button should redirect to the sign-up page.
- When I'm on the sign-up page: 
  - I would like the website to log me in after successful completion and valid submission of the sign-up form so that I can seamlessly access the site's functionality as an authenticated user.
  - Upon successful authentication, as a blind or vision-impaired user, I want to be redirected to a "Recent Recordings" page that contains a list of recordings with links to each recording, so that I can choose which recording to which to listen.
  - Upon successful authentication, as a sighted user, I want to be redirected to an audio recorder page, so that I can record new audio and save it as a recording. 
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries - except my password.
    - So that I can try to login, again, without needing to refill forms that contain valid data.

## Log In / Log Out

- As a registered user, I want to be able to login and logout from the website. When logged in, I want to have access to registered-user-only features.
- I would like to be able to enter my username and password on a clearly laid out form on the login page.
 - When I enter invalid data on the login form:
   - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries - except my password.
- I would like the website to log me in upon successful authentication.
  - Successful authentication occurs when my password hash matches the stored hash.
- I would like to have an easy to access button to log out when on any page and logged in. The button should be prominently displayed on a simply designed nav-bar.
  - Upon logout, I should be redirected to the home page.

## Demo User

- I would like to have full access like a normal user without having to register or log in, so that I can test features and functionality.
- I would like to have an easy to see and access demo button on the nav-bar.

## Non-Logged In

- When trying to do things that require authentication like posting audio:
  - I would like to be redirected to sign-up/login page.

# Recordings

## Create 

- As a logged in user, I want to be able to record and post my recording to the website with an easy to see and access  "record" button on the audio player.
- I also want to be able to stop recording with an easy to see and access "stop" button.
- I want to listen to my current recording before uploading it to the site via an easy to see and access "listen" button.
- Upon listening to my audio recording, I want a clear and easy to access "upload" button near the audio player.
- When I click the "upload" button, I want a form to appear that allows me to add a title, description, and choose a category for my recording.
- Upon successful upload, the website will redirect to that individual recording's page, where the audio can be played.

## View

- As a logged in user I want to be able to listen to recordings that have been posted to the website.
  - When I am on the home page:
    - I can click a button labeled "Listen" that will take me to an "Alphabetical Recordings" feed of recordings listed alphabetically.
      - So that I can listen to and comment on the recordings posted by other users.
- As a logged in user, I can listen to a recording and see the associated comments. I can do this by clicking on the title of a recording on either the "Alphabetical Recordings" page, the user page, or the audio player page. Upon clicking the button I am redirected to that recording's page.
  - So that I can read other user's comments and add my own - as an authenticated user.
- When I am on an individual recording's page, I can listen to that recording, as well as favorite it, or delete it by clicking the relevant buttons.

## Delete

- As a logged in user, I want to be able to delete my own recordings from the website by clicking an easily accessible delete button on the recordings' pages.
  - When I am on the individual recording's page:
    - I can click "Delete" to permanently delete a recording that I have posted. Upon deletion, the website will redirect the user to the user's page.

# Comments

## Create

- As a logged in user, I want to be able to post a comment. 
  - When I am on an individual recording page:
    - I can compose my comment in a text-area.
    - On submit of comment, the new comment appears in rendered list of comments.

## View

- As a logged in user I want to be able to view comments that have been posted to recordings on the individual recording's page.

## Update

- As a logged in user, I want to be able to click an edit button on my own comments.
  - When I am on an individual recording's page:
    - Comments I have posted will have an edit button.
      - The edit button renders the text-area autofilled with the comment content.
      - On submit of comment, the edited comment appears in rendered list of comments.

## Delete

- As a logged in user, I want to be able to delete my comments.
  -When I am on an individual recording's page:
    - Comments I have posted will have a delete button.