# User Creation 

As a new user, I want to be able to create an account to have full access to all the features of *WhatsNext*.

### Questions❓ 
> **How long should the user session last?**

> **What information are we collecting from the user?**

> **What does the UX like? What does the form look like? How simple is it?**

> **Where should the user be redirected after signup?**

> **What happens if the user has signed up previously? (what makes a user unique?)**

> **What are the password requirements?**

> **What happens if the user's password isn't strong enough?**

> **Are we allowing sign up via OAuth?**

> **Do we need a confirmation email?**

> **What routes should we use for sign up?**

# Demo User

As a demo user, I want to be able to use a demo login so that I can see if *WhatsNext* fits my needs.  
> simulate create / edit task / list

### Questions❓ 
> **What can a demo user do?**

> **Does a demo user have to sign up?**

> **What is the goal of setting up a demo user feature?**

### Acceptance Criteria ✅ 
> Given the I am a Demo User
When
Then

# Login
As a user, I want to be able to create tasks and lists so that I can keep track of things I want to accomplish.

### Questions❓ 
> **Will the user enter a username or an email address to login?**
User will login via email and password

> **What routes should we use for login?**
User will login via /login route

> **Where should the user be redirected after login?**
User will be redirected to the / homepage

> **Will we allow OAuth authentication via a third party?**
Not yet -- maybe in a future story

> **What happens if the user doesn't exist yet?**
Display the message Invalid Login 😿  please try again.

> **What happens if the user enters the wrong password?**
Display the message Invalid Login 😿  please try again.

> **Should this story include allowing a user to reset their password?**
Not yet -- maybe in a future story

> **Should logging in use session-based or use token-based authentication?**
We will use token-based auth for now


### Acceptance Criteria ✅ 
> **Given that I'm a logged-out user and when I'm on the /login route**
Then there will be a login form with an email and password field and a "Login" button to submit the form.

> **When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button**
Then at the top of the form, I will see a red message Invalid Login :( please try again.

> **When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button**
Then at the top of the form, I will see a red message Invalid Login :( please try again.

> **When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button**
Then I will be redirected to the homepage at the / route

> **Given that I am a logged-in user**
When I refresh the homepage at the / route
Then I will still be logged in

> **Given that I am a logged-out user**
When I try to navigate to the homepage at the / route
Then I will be redirected to the /login route


# Logout
As a logged-in user...

### Questions❓ 
> **How do I logout as a logged-in user?**

> **Where will the user be redirected after logging out?**

### Acceptance Criteria ✅ 
> **Given that I am a Logged-in User**
When
Then

# Account
As a logged-in user, ...

### Questions❓ 
> **What will be the route for this page?** 
/Dashboard

> **Does the user have to be logged in to see this page?**
Yes

> **Where will the user access this page?**
Icon located somewhere at the top will persist across all pages. 

> **Will the user have a separate Account page?**

> **What will the account page be called?**
My Map **TBD**

> **What will the user be able to do on the Account page?**
Users will be able to view their task / list and miniplate them. 

> **Will users be able to change their username?**
Yes! there will be a small settings pop-up where user name can be edited. 

> **Will users be able to change their password here?**
Yes! Users will be able to change their passwords, email addresses will not be allowed changed. 


> **Will users be able to navigate to their Rewards page from here?**
TBD - Yes! Users will be able to navigate to their 

### Acceptance Criteria ✅ 
Given that I'm a logged-out user:
When the landing page is displayed that gives a brief description of the app.
Then I will be able to click a log-in button.

Given that I'm a logged-in user:
When I can view my dashboard.
Then I am able to interact with my task and list. 

# Lists
As a logged-in user...

### Questions❓ 
> **How does a user create a list?**

> **What does a list comprise of?**

> **Will the user be able to add existing *reminders* to a list?**

> **Will the user be able to delete a list?**

> **What if a user creates a *reminder* that is not assigned to a list?**

### Acceptance Criteria
Given that I'm a logged-in user
When
Then

# List Summary
As a user, I want to be able to look at a summary of my completed/incomplete task so that I can keep track of my existence.

### Questions
> **How will the list summary be shown?**

### Acceptance Criteria
Given that I'm a logged-in user
**When**
**Then**

# Search
As a user, I want to be able to search for other lists so I cannot be a boring square. 

### Questions
> **Where will the search be located on the webpage?**
TBD A search bar will be located at in the middle of the page at the top.  

> **What will be the visual features indicating it is the search bar?**
the search bar will be represented by a contrasting input box with a magnifying glass icon button that will serve as the "search" button. 

> **What is the purpose of the search bar?**
The search bar will allow users to search other list \ task by keyword which will return list \ task that have similar tags on them. 

### Acceptance Criteria ✅ 
Given that I'm a logged-in user:
**When**: I will be able to find a search bar located at the top at my dashboard. 
**Then**: I will be able to search for other task \ list via keyword. 

Given that I'm a logged-out user:
**When**: I will only be able to search list in task in a demo capacity but the results will be limited to the top 5 results. 
**then**: I will covet the ability to see more list and task to decide what's next for my weekend. 

# Tasks
As a logged-in user...

### Questions❓ 
> **What will be the route for this page?**

> **Can a user view all of their Tasks without them being sorted into individual Lists?**

> **Will the page refresh when a user adds a new Task?**

> **What happens if a user tries to add an empty/blank Task to a list?**

> **How will the user know what Task they are editing?**

> **How will a user mark a Task as complete**

> **Will a user be able to add Notes to a Task?**

> **Can a user assign a Due Date to a Task?**

> **Can a user edit a Task name?**

> **Can a user delete a task Name?**

> **Can a user recover a deleted Task?**

> **Will a user be able to see completed Tasks?**

> **What will happen when a user completes a task?**

### Acceptance Criteria
Given that I'm a logged-in user/
**When**
**Then**
Given that I'm a logged-out user/
**When**
**then**

# Bonuses
### Questions
### Acceptance Criteria