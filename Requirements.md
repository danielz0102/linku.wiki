These are the detailed requirements the app must meet:

## Authorization

### Functional Requirements

- The app must have a form to create an account, with username and password fields.
- The app must have a form to login, entering the username and password fields.
- The app must redirect to the home page once a user is authenticated.
- The app must have a way to log out.

### Non-Functional Requirements

- The app must forbid access to any page to authenticated users, except for authentication-related pages.
- The app must ensure that usernames are unique.
- The app must ensure that passwords have a minimum length of 8 characters and a special character.
- The app must save the user session on login. After 15 days, the user has to login again.
- The app must have a rate limit of 10 request per minute in the login form.

## Sending messages

### Functional Requirements

- The app must allow users to search others to start a 1-1 conversation.
- The app must show users who they have chatted with.
- The app must show users if they have new messages and from whom.
- The app must allow users to send text messages in a conversation.

### Non-Functional Requirements

- The app must ensure the conversation is in real time.
- The app must show the user they have received a new message in real time.

## Customize Profile

### Functional Requirements

- The app must have a profile page where they can modify their name, username and profile picture.

### Non-Functional Requirements

- The app must verify that the username is unique before update it.