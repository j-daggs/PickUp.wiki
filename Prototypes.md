<img width="641" alt="flowDiagram" src="https://user-images.githubusercontent.com/111794484/215351608-9b011daa-c8e1-4c15-9b19-b083b2b33020.png">



## Create account page
Created by:
- Everyone

Features Covered
- Account Creation
<img width="305" alt="Screen Shot 2023-01-29 at 1 57 38 PM" src="https://user-images.githubusercontent.com/114176693/215349850-00f71535-6225-481f-b158-49ef8c7dcfe9.png">



Scenarios
- Scenario 1: The user successfully enters a valid email and creates a new account
- Scenario 2: The user re-enters their password unsuccessfully

Data Required
- Email and password from user

User Actions
- Action 1: The user submits email and password 

System Actions/Reactions
- Action 1: Notification of successful account creation, redirect to login screen
- Action 2: Notification of unsuccessful account creation, notification to re-enter valid information



## Login Page

Created by:
- Everyone

<img width="197" alt="loginScreen" src="https://user-images.githubusercontent.com/111794484/215350615-b34a682a-b120-4f82-b64a-eed37e5454db.png">

Features Covered:
- User Login

Scenarios
- Scenario 1: The user successfully logs in and is redirected to main page
- Scenario 2: The user submits invalid email or password and is prompted to re-enter information

Data Required
- User information

User Actions
- User submits email and password and hits login button

System Actions/Reaction
- System checks database for correct login information, and if there is a match, user is successfully logged in and taken to main page
- If invalid information is entered, user is prompted to re-enter valid information

## Home Page

Created by:
- Everyone

<img width="218" alt="homeScreen" src="https://user-images.githubusercontent.com/111794484/215351629-066ea4f3-404d-45a4-b704-f18c2f4360df.png">

Features Covered:
- Users creating pickup events, viewing other people's pickup events. 
- Filtering events based on sport type, skill level, if the user has show interest, date

Scenarios:
- Scenario 1: The user clicks to filter events, create an event, or view an event
- Scenario 2: The user clicks to log out from the home page and is taken back to login screen 
- Scenario 3: The users connection fails or is disconnected

Data Required:
- All necessary events and corresponding event information which includes sport type, skill level, location, time, date, description


User Actions:
- Action 1: The user clicks to view an event
- Action 2: The user clicks to filter event feed
- Action 3: The user clicks profile icon to submit logout request

System Actions/Reactions
- Action 1: System pulls up event page with information
- Action 2: System filters current events and displays event corresponding with filter user has selected
- Action 3: System logs out current user and redirects to login page
- Action 4: System displays connection lost notification and asks user to refresh

## View Event Page

Created by:
- Everyone

<img width="165" alt="viewEvent" src="https://user-images.githubusercontent.com/111794484/215352339-66e00388-e2a4-4af2-9a9c-d83bd1632ac0.png">

Features Covered:
- Users can show interest in selected event, can comment on selected event, view event in more detail than home page

Scenarios:
- Scenario 1: The user shows clicks to show interest in attending an event
- Scenario 2: The user accidentally brings up the comment feature on an event

Data Required:
- Selected event details, User's name for comments

User Actions:
- User clicks show interest button to notify other users of potential interest
- User comments on selected post

System Actions/Reactions
- Action 1: System increments interest counter by 1
- Action 2: System displays users comment

## Create Event Page

Created by:
- Everyone

<img width="173" alt="newEvent" src="https://user-images.githubusercontent.com/111794484/215833034-4db2c6c3-b5cc-408e-8142-052ed325879f.png">

Features Covered
- Users can create different pickup events

Scenarios:
- Scenario 1: User submits all information and waits for event confirmation
- Scenario 2: User forgets to submit required information such as event location or date/time

Data Required
- Location of event, user selected sport, description of event, data and time of event

User Actions:
- Action 1: User enters relevant information and confirms event
- Action 2: User cancels event creation and is directed back to home page

System Actions/Reactions
- Action 1: System creates event, notifies user of creation and displays event in users home feed
- Action 2: System cancels event creation and redirects user back to home page
- Action 3: System will detect missing information, prevent user from submitting event, and prompt user to enter all required information
