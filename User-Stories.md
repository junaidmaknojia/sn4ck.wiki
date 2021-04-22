# Logged Out User
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
       * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality.
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

# User Experience
## Log Out 
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and stay on the page with limited functionality, so that I can easily log out to keep my information secure.
## Live Chat
* As a user, I want to be able to read a message board.
   * When I'm on a given message board
      * It has all the past posts in that board
      * Each post has the reactions to it loaded underneath the text
      * Past messages are organized by date
      * Each post has a time stamp
      * I can't see messages past 5 days
* As a user, I want to add/edit a comment in the board
   * When I want to add a comment
      * I can type in the text box and add emojis to the text content and click submit/enter
   * When I want to edit a comment
      * I can hover over my comment and have the option to edit
      * Clicking edit, an edit form pops up where the preexisting content is loaded
      * After submitting edit, the comment has a subtle edited tag

## Channels
A channel is a version of a live chat
* As a user, I want to create a channel
   * When I click the "Add Channel" button under all my channels in the side bar
      * I see a form where I can add a name and users to the channel
* As a user, I want to join a channel
   * When I click the plus button next to the sidebar channel label
      * I see a list of channels I can join by clicking on the join button next to the name
* As a user, I want to add users to an existing channel
   * When I click on the + button next to the channel title
      * I can add existing users to the channel from a list of users
* As a user, I want to view all the users that are in the channel
   * When I click on the people icon next to the channel title
      * I open a modal with a list of all the users in the channel

## DM (Direct Message)
Has the same messaging features as live chat
* As a user, I want to create a DM with another user(s)
   * When I click on the plus button next to Direct Messages in the sidebar
      * I can create a 1-1 or group message by adding users from a list
      * The name of the message thread is the other user's name or collection of names
* As a user, I can not add more users once the chat is created

## Teams or Multi-person DMs
Multi-person DMs follows DM's features for DMs with 2+ participants

# Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/signup` or `/login` pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user, so that I can test the site's features and functionality without needing to stop and enter credentials.