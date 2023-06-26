This feature document outlines the key features of the goalie project. The project aims to create a platform where friends can share goals, challenges and create communities with other friends! It focuses on providing two Minimum Viable Product (MVP) features for managing goals (posts) and challenges (like a post but shared), along with additional features for an enhanced user experience.

## MVP Features

1. **User Authentication and Authorization**

- Description: Implement a secure user authentication and authorization system.
- Feature: Log in
  - Description: Implement a secure user authentication and authorization system.
  - User Stories:
    - As a site visitor (when not signed in). I want to be able to sign in from any page.
    - As an AppAcademy instructor, I want to be able to press a single button to successfully log in to a "demo" account.
    - As an authenticated user, I want to refresh any page I'm on and stay signed in.
  - Acceptance Criteria:
    - On every page of the site, a "Log in" button (or drop down menu containing "Log in") must be at the top-right of the page.
    - If using a drop down menu, the menu must contain a "Log in" menu option.
    - If using a drop down menu, the menu must contain a "Sign up" menu option.
    - Upon clicking the "Log in" button or menu option, it opens a modal pop-up that prompts the Username and Password input boxes and a "Log in" button.
    - Within the modal, the "Log in" button must be disabled anytime the username is less than 4 characters or the password is less than 6 characters.
    - Attempting to log in with an invalid username or password must prompt the error message "The provided credentials were invalid".
    - Upon logging in with a valid username and password, it must successfully log-in the user and sets their session cookie.
    - Upon logging in with a valid username and password, the "Log in" and "Sign up" buttons at the top of the page are hidden.
    - Upon logging in with a valid username and password, it shows the User Menu Button (see next feature).
    - In the log-in modal, an extra link or button is available with the label "Log in as Demo User". Upon clicking this "Log in as Demo User" button, it will log the user into the "demo" account.
    - Upon closing the log-in modal, it resets errors and clears all data entered. When it reopens it will be in the default state (empty inputs and disabled button).

- Feature: User Menu and Log Out
  - User Stories:
    - As an authenticated user (signed in), I want to be able to sign out from any page.
    - As an authenticated user, I want to be able to view my account information from any page.
  - Acceptance Criteria:
    - On every page of the site, I should be able to see a User Menu Button in the upper-right corner that opens a user drop down menu when clicked.
    - After a user successfully logs in, The user drop down menu contains the logged in user's first name as a greeting: "Hello, "<first name>".
    - After a user successfully logs in, The user drop down menu contains the logged in user's email: <email>.
    - After a user successfully logs in, The user drop down menu contains: a "Log out" Button as a menu option.
    - After a user successfully logs in, the user menu does NOT contain the "Log in" or "Sign up" menu options.
    - Upon clicking anywhere outside the User Menu (including on the User Menu Button), the menu drop down hides.
    - Upon clicking anywhere on the greeting or email inside the user drop down menu, the User Menu remains open.
    - Upon clicking the "Log out" menu option, it performs a log out where it will clear the session/cookie.
    - Upon clicking the "Log out" button, it performs a log out where it will close the user drop down menu.
    - Upon clicking the "Log Out" button, it performs a log out where it will navigate the user to the home page (/).

- Feature: Sign Up
  - User Stories:
    - As a site visitor, I want to quickly create an account from any page.
    - As a new user, I want to be able to automatically sign in when I create a new account.
    - As a site visitor, if I make a mistake while creating my account, I want to be able to see messages notifying me of what is wrong (could be one or more errors).
  - Acceptance Criteria
    - When logged out, I should see a "Sign up" button next to the "Log in" button (or drop down menu containing a "Sign up" menu option below a "Log in" menu option) in the top-right corner of the header on every page of the site.
    - Upon clicking "Sign up" to open the sign-up modal pop-up window, a new user account form.
    - The new user account form should show placeholders or labels and input boxes for: "First Name", "Last Name", "Email", "Username", "Password", and "Confirm Password".
    - The new user account form should show a "Sign up" button after all the input boxes.
    - The "Sign up" button should be disabled when any field is empty.
    - The "Sign up" button should be disabled when the "Username" field is less than 4 characters.
    - The "Sign up" button should be disabled when the "Password" field is less than 6 characters.
    - The "Sign up" button should be disabled when the field for "Confirm Password" does not match the field for "Password".
    - When clicking "Sign up" button on the new user account form with errors in the form, it must show all error messages returned from the backend (similar to the following): "The provided email is invalid" or "Username must be unique".
    - Upon closing and reopening sign-up modal, the errors are reset (all errors displayed before closing the modal are gone).
    - Upon closing and reopening sign-up modal, all fields are empty (all data entered before has been cleared).
    - Upon closing and reopening sign-up modal, the "Sign up" button on the new user account form is disabled.
    - After a successful sign-up is completed, the new user should automatically be logged in and see the User Menu with their information entered during sign-up with a "Log out" menu option, but not "Log in" or "Sign up" menu options.
    - After a successful sign-up is completed, if the new user refreshes the browser, they should still see the User Menu Button with the new user's information in the user drop down menu.

- Feature: MVP Styling Requirements for Auth
  - User Stories:
    - The layout and element positioning is the primary focus for the MVP. NOTE: During the portfolio phase, there will be time to revisit each project to make it prettier.
    - Follow the concepts outlined in the wireframes. Your project will NOT look the same, since the elements in the wireframe are purposefully a sketch.
    - A style guide is available as a starting point with suggestions for font sizes, colors, and other styles.

    - Acceptance Criteria:
      - The layout and element positioning is equivalent to the wireframes.
      - Buttons look like actual buttons. Form elements should look like form elements.
      - The text must be readable and colors be non-offensive.

2. **Goals CRUD**

- Description: Allow users to create, read, update, and delete goals/posts.
- Feature: Create a Goal
  - User Stories:
    - As an authenticated user, I want to create a create a goal that everyone can see.
    - As an authenticated user, if I make a mistake while creating a goal, I want useful error messages (a.k.a. validation).
    - As an authenticated user, when I successfully create a goal, I want to see it in the main feed immediately.

  - Acceptance Criteria:
    - There should be a "Goal +" button in the navigation bar as the last button in the bar.
    - There should be an input at the top of the home page for you to enter a new goal.
    - Upon clicking the "Goal +" button, a modal will appear where the user can enter the goal's details (see wireframe).
    - In the first section of the modal, there should be: a place to title the goal at the top.
    - The second section should include: a larger input area for the user to write the body of the goal.
    - Validation messages must show under each field with an error if the user tries to submit an incomplete goal. Examples: a Required Field: " is required" (e.g. "Body is required", etc.), a Body Max Length: "Body needs to be less than 500 characters".
    - When a goal is successfully created, the user should stay on the same page and the page should update with the new goal.
    - Navigating away and back to the modal resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs, button disabled).

- Feature: Landing Page - List of All Goals
  - User Stories:
    - As a site visitor or authenticated user, I want to see a list of goals from all users.
  - Acceptance Criteria:
    - On the landing page of the site, I should see each goal in a column.
    - Each spot tile in the tile list should have a tooltip with the the name of the spot as the tooltip's text.
    - Each goal in the list should have a "doit" counter where other users can toggle their support.
      - clicking on the doit counter once will increment the counter
      - clicking it again will undo your support
    - Each goal in the goal list should have a title if provided by the user.
    - Each goal in the goal list should have a body.
    - Each goal in the goal list should have a visualization of whether the goal is completed or not.
    - clicking on the avatar of the user in the goal list, I will be redirected to the user's profile, where I can see all of his goals.

- Feature: Manage Goals
  - User Stories:
    - As an authenticated user, I want to be able to view the goals I have posted in one place.
    - As an authenticated user, I want to be able to update a goal I posted.
    - As an authenticated user, I want to be able to delete a goal I posted.
  
  - Acceptance Criteria:
    - When clicking on the profile button in the navigation bar it should navigate me to my profile page.
    - My profile should be first opened on the goals tab.
    - Each goal should have a three dots button to open a dropdown menu.
    - The dropdown menu should have a buttons labeled "Delete", "Edit", "Pin", and "Mark as Complete".

- Feature: Update a Goal
  - User Stores:
    - As an authenticated user, I want to update a goal I created.

  - Acceptance Criteria:
    - Clicking "Edit" on one of the goal's dropdown menu opens a modal that looks like the same as the create a new goal modal, but pre-populated with the values stored in the database for the goal that was clicked, and with a submit button text of "Confirm".
    - The updated goal's details should display the updated information. No refresh should be necessary.

- Feature: Delete a Goal
  - User Stories:
    - As an authenticated user, I want to delete a goal I created.
    - As an authenticated user, I want to be prompted to confirm deleting a goal before it happens.

  - Acceptance Criteria:
    - Clicking "Delete" on one of the goal's dropdown menu opens a confirmation modal popup that should contain: a Title: "Delete Goal?", a Message: "This can’t be undone and it will be removed from your profile, the timeline of any accounts that follow you, and from Goal search results.", a Red button: "Delete", and another button: "Cancel".
    - After a goal is deleted, it should be removed from the goal list in the profile page and in the landing page. No refresh should be necessary.

3. **Challenges CRUD**

- Description: Provide users the ability to read, create, update, and delete Challenges.

- Feature: Post a Review
  - User Stories:
    - As an authenticated user, I want to create my own challenge for anyone on Goalie to join.
    - As an authenticated user, when posting a challenge, I want to set an icon, title, and description.
    - As an authenticated user, when posting a challenge, if I made a mistake in entering any information, I want to see a friendly error.

  - Acceptance Criteria:
    - If the current user is logged-in and they are viewing the challenge list page, a "Challenge +" button shows underneath the "Goal +" button.
    - If the current user is NOT logged-in and they are viewing the challenge list page, the "Challenge +" button should be open the login/ sign up modal.
    - Clicking "Challenge +", opens a modal popup window containing the new challenge form.
On the new challenge form, there should be a title input at the top.
    - There should be a description text area with a placeholder of "Challenge the World!".
    - There should be a dropdown input showing all available icons to put as the challenge icon with a default icon already selected.
    - The submit button should have the text of "Challenge".
    - The "Challenge" button is disabled when there are than 500 characters in the description text area and when there is no title or no description.
    - If a server error occurs, show it below the description. (But that shouldn't happen under normal circumstances).
    - When the challenge is successfully created, the newly created challenge should show up at the bottom of the challenge list (or how the user has selected sorting).
    - Closing the model resets any errors and clears all data entered. Once it reopens, it must be in the default state (no errors, empty inputs, button disabled).

- Feature: View Challenges
  - User Stories:
    - As a site visitor or authenticated user, when viewing the challenges page, I want to see each challenge with an icon, title, part of the description, and number of participants.
    - As a site visitor or authenticated user, when viewing a challenge's details, I want to see full description.
    - As an authenticated user, if there are no participants for a challenge yet. I want to see a message saying "Be the first challenger".

  - Acceptance Criteria:
    - When viewing the challenge page, each challenge in the tile list must show the number of participants for that challenge if any immediately below see wireframes
    - When viewing a challenge's detail, the challenge should be the only thing displaying (other than the header and footer) see wireframe.
    - If there are no participants for the challenge, the text, "Be the first challenger", should be under the challenge see wireframe.

- Feature: Update a Challenge
  - User Stores:
    - As an authenticated user, I want to be able to edit a challenge I created.
  
  - Acceptance Criteria:
    - On a Challenge that the logged-in user has posted, there is an three dots button to open a dropdown menu.
    - Clicking the edit button will open a modal that has the user's challenge data.
    - The user can change the title and description.
    - after editing the challenge, title, and description is updated without refreshing

- Feature: Delete a Challenge
  - User Stories:
    - As an authenticated user, I want to be able to delete a challenge I posted.

  - Acceptance Criteria:
    - On a challenge that the logged-in user has posted, there should be a "Delete" button below the challenge's dropdown menu.
    - On a challenge that the logged-in user did NOT post, the "Delete" button should be hidden.
    - Clicking the "Delete" button on a challenge will open a confirmation modal identical to delete goal modal
    - Clicking the "Delete" button in the confirmation modal should delete the challenge.
    - After a challenge is deleted, it should be removed from the challenge list, no refresh should be necessary.

4. **Profile partial CRUD**

- Description: Provide users the ability to view their own and other profiles. Along with edit your own.

- Feature: View a profile
  - User Stories:
    - As a site visitor, I want to be able to see the avatar, banner, bio, username, first name and last name in the profile header.
    - As a site visitor, I want to be able to see the follower and following count of the profile in the profile header.
    - As a site visitor, I want to be able to see tabs labeled "Goals", "Challenges", "Accomplished", and "Communities".
    - As a site visitor, I want to be able to see each list depending on which tab is toggled (goals, challenges, etc...)
    - As a an authenticated user, I want to be able to see a follow button or following button if I am following the profile or not.
    - As the profile owner, I want to be able to see a three dots button for a dropdown menu.
      - I want to be able to edit my profile information in this dropdown menu
    
  - Acceptance Criteria:
    - When clicking on the goal tab the user should see all the goals the profile has.
    - When clicking on the challenges tab the user should see all the challenges the profile is participating in.
    - When clicking on the accomplished tab the user should see all the goals and challenges the profile has completed.
    - When clicking on the communities tab the user should see all the communities the profile is in. (not required for mvp)

- Feature: Edit a profile
  - User Stories:
    - As a user that does not own the profile should not see the edit button
    - As an authorized user, the edit button, when clicked, should show a modal with a form to edit the profile

  - Acceptance Criteria: 
    - Clicking the edit button will open a form with the profile's information prepopulating the form.
    - The user can change the banner, avatar, username, first name, and last name.
    - After editing the profile will have the updated information without refreshing.

5. **Follows Partial CRUD**

- Description: Provide the user the ability to create, read, and delete follows

- Feature: View follows (read)
  - User Stories:
    - As a site visitor I want to be able to navigate to any user's follow lists by clicking on their followers/ following count.
    - As a site visitor I want to be able to switch between followers and following lists.
    - As an authorized user I want to be able to see an unfollow button
    - As an authenticated user I want to be able to see a "Follows You" tag on the each item in each list.
    
  - Acceptance Criteria:
    - Clicking on the followers/ following count navigates to a follows page.
    - The follows page has two tabs, one for followers and one for following.
    - each follow item should have an avatar on the left, a full name to the right of the avatar, username underneath the full name, and a bio underneath the three. 
    - If I own the follows lists I should be able to see a follow button in each item of the followers list if I am not already following them. 
      - If I am already following them an unfollow button should be present.
      - An unfollow button should be present in the following list.
      - If I unfollow the button should change to follow.
    - If I am an unauthenticated user there should be no follow button.
    - Clicking on a follow item should navigate you to that profile.

- Feature: Follow a user (create)
  - User Stories:
    - As an authenticated user, I should be able to follow profiles of user's I am not following.
  
  - Acceptance Criteria:
    - Clicking the follow button changes the button text to "Unfollow".
    - Clicking the follow button adds the profile you followed to your following list.
    - I should be able to follow from a follow lists and from a user's profile.

- Feature: Update follows (update)
  - User Stories:
    - As an authorized user, I should be able to unfollow profiles who I am following.

  - Acceptance Criteria:
    - Clicking the unfollow button changes the button text to "follow".
    - Clicking the unfollow button removes the profile you followed from your following list.
    - I should be able to unfollow from a follow lists and from a user's profile.

6. **Communities CRUD** (not required for mvp)

- Description: Be able to join, create, edit, and delete communities. Have a community goal feed. Have community challenges. 

- Feature: View communities
  - User Stories:
    - As a site visitor, I should be able to see a list of all communities made.

  - Acceptance Criteria:
    - I should be able to navigate to the communities page by clicking the "Communities" button in the navigation bar.
    - The communities should be in a column with A picture, name, and description of the community

- Feature: View a communities details
  - User Stories:
    - As a site visitor, I should be able to see a communities details if the community is public.
    - As an authorized user, I should be able to see a communities details if the community is private.
    - As a site visitor, I should be able to see the communities goals, challenges, and members.

  - Acceptance Criteria:
    - Clicking on any community in the community list should bring you to the community details page.
    - The community details page should have the "Goals" tab selected on initial load. (see wireframe)
    - clicking on the respective tabs shows the proper details (goals, challenges, etc... see wireframe)
 
(danibuva): will write the rest if we ever get this far