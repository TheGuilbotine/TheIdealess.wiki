| Table of Contents |
| ----- |
| [Sign Up](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#sign-up) | 
| [Demo User](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#demo-user) |
| [Login](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#login) |
| [Logout](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#logout) |
| [Account](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#account) |
| [Lists](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#lists) |
| [List Summary](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#list-summary) |
| [Search](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#search-) |
| [Tasks](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#tasks) |
| [Bonuses](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#bonuses) |

## Sign Up

As an _unauthorized user_, I want to be able to create an account via a signup form to have full access to all the features of **WhatsNext**.

### Questions❓ 
1. **What will be required to sign up?**
    > A user will be required to provide a username and a valid email address when signing up.

2. **Will we confirm the password during signup?**
    > Yes, the password will be verified with a confirm password field.

3. **How long should the user session last?**
    > A user session will last fro 15 minutes.

4. **What does the UX like? What does the form look like? How simple is it?**
    > The UX will be simple/modern and the form will have the fields: username, password, first name, last name, city, country, confirm password.

5. **Where should the user be redirected after signup?**
    > The new user will be redirected to the /home route.

6. **What happens if the user has signed up previously? (what makes a user unique?)**
    > An error will occur and inform that sign up was unsuccessful. An email will make a user unique.

7. **What are the password requirements?**
    > A password will require a length of at least 8 characters. It will also require at least one lower case letter, one upper case letter, one number, and one symbol.

8. **What happens if the user's password isn't strong enough?**
    > The form will render again and an error will be provided to the user, stating that the password requires certain criteria.

9. **Are we allowing sign up via OAuth?**
    > No, OAuth will not be required for sign up.

10. **Do we need a confirmation email 📬 ?**
    > No, there will not be a need for a confirmation email 📬 .

11. **What routes should we use for sign up?**
    > The route /register will be used for sign up.

### Acceptance Criteria ✅ 

#### Given that I am a user who has not signed up:

1. **When** I am at the route `/signup`  

    **Then** there will be a sign-up form with the fields _First Name_, _Last Name_, _Email Address_, _Password_, and _Confirm Password_.

2. **When** I submit and fill out the form with an email or username that already exists

    **Then** an error message will display above the form in red that the email and/or username is already in use.

3. **When** I submit and fill out the form with a password doesn't match the confirm password or if it is shorter than 8 characters and without one lowercase/uppercase alpha character, number, and symbol
    > **Then** an error message will display above the form in red, stating that the password is incorrect or not matching the confirmed password.

4. **When** I submit and fill out the form with valid fields
    > **Then** the new user account will be created and the user will be redirected to the _/home_ route.

5. **When** I click the `Begin to Explore`
    > **Then** I will be prompted to enter information to complete a user sign-up.

#### Given that I am a user who has just signed up:

1. **When** I refresh the home page

    > **Then** I will still be logged in.

## Demo User

As a _Demo User_, I would like to have partial access in order to see if **WhatsNext** fits my needs and to quickly test all of the basic features.

### Questions❓ 
1. **What can a demo user do?**
    > A _Demo User_ will have partial access to the website. They will be able to add tasks, create lists, and view user created lists.

2. **Does a demo user have to sign up?**
    > No, a _Demo User_ will not have to sign up. 

3. **What is the goal of setting up a demo user feature?**
    > To enable a _Demo User_ the ability to test and experience all of the features of **WhatsNext**. 

### Acceptance Criteria ✅ 
#### Given that I am a _Demo User_:

1. **When** I push the `Submit` button

    **Then** I will be logged into a pre-seeded account and have partial access to the **WhatsNext** website.

## Login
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


## Logout
As a logged-in user...

### Questions❓ 
> **How do I logout as a logged-in user?**

> **Where will the user be redirected after logging out?**

### Acceptance Criteria ✅ 
> **Given that I am a Logged-in User**
When
Then

## Account
As a logged-in user, I want to be able to interact and manipulate my account settings as well as my list and task. 

### Questions❓ 
> **What will be the route for this page?** 
/dashboard

> **Does the user have to be logged in to see this page?**
Yes, Demo users will see a mock-up dashboard but functionality will be limited.

> **Where will the user access this page?**
By an icon located somewhere at the top of the page. It will persist across all pages.

> **What will the account page be called?**
My Map **TBD**

> **What will the user be able to do on the Account page?**
Users will be able to view their tasks / lists and manipulate them. 

> **Will users be able to change their username?**
Yes! there will be a small settings pop-up where usernames can be edited. 

> **Will users be able to change their password here?**
Yes! Users will be able to change their passwords, email addresses will not be allowed to be changed. 


> **Will users be able to navigate to their Rewards page from here?**
TBD - Yes! Users will be able to navigate to their 

### Acceptance Criteria ✅ 
Given that I'm a **logged-out** user:
**When** the landing page is displayed it gives a brief description of the app.
**Then** I will be able to click a log-in button.

Given that I'm a **logged-in** user:
**When** I can view my dashboard.
**Then** I am able to interact with my tasks and lists. 

## Lists📝 
As a **logged-in** user, I want to be able to make a list of tasks, so that I can have reminders and suggestions for travel plans, preparation and enjoyment.

### Questions❓ 
> **How does a user create a list?**
By using a "Create" button allowing them to create a new list on their dashboard.

> **What does a list comprise of?**
a list comprised of a name describing what the tasks are based around and the tasks that the user can add.

> **Will the user be able to add existing *reminders* to a list?**
a user should be able to select a task and move it to a selected list.

> **Will the user be able to delete a list?**
using a "Delete this List" button the user should be able to remove a list from his dashboard.

> **What if a user creates a *reminder* that is not assigned to a list?**
there will be a "Yet to be assigned" list that unassigned tasks will default to.

### Acceptance Criteria
**Given** that I'm a **logged-in** user:
**When** I am on my homepage, I can click the "Create a List" button to create a new task list.
**Then** I am redirected and asked to fill out pertinent information, including a title/name for the list and a description for that list.

**When** I am reviewing a list, I can delete the task list by using the "Delete this List" button.
**Then** I am asked to confirm my decision to delete the list to avoid accidental deletion.

**When** I select a task by clicking on the task text.
**Then** I will have a dropdown menu allowing me to move this task to another list.

## List Summary
As a **logged-in user**, I want to be able to look at a summary of my complete/incomplete tasks so that I can keep track of planning, prep, and enjoyment of my travel.

### Questions❓ 
> **How will the list summary be shown?**
Each list should be displayed by name along with a number in red indicating how many tasks are left to be completed on that list.

### Acceptance Criteria ✅ 
Given that I'm a **logged-in** user:
**When** I am on my dashboard
**Then** I will see a list of all of my chores on one part of the page.

**When** I look at my lists
**Then** I will see the name of each list and the number of incomplete tasks associated with that list.

## Search 🔍 
As a user, I want to be able to search for other lists so I cannot be a boring square. 

### Questions❓ 
> **Where will the search be located on the webpage?**
TBD A search bar will be located in the middle of the page at the top.  

> **What will be the visual features indicating it is the search bar?**
the search bar will be represented by a contrasting input box with a magnifying glass icon button that will serve as the "search" button. 

> **What is the purpose of the search bar?**
The search bar will allow users to search other lists \ tasks by keyword which will return lists \ tasks that have similar tags on them. 

### Acceptance Criteria ✅ 
Given that I'm a **logged-in** user:
**When**: I will be able to find a search bar located at the top at my dashboard. 
**Then**: I will be able to search for other tasks \ lists via keywords. 

Given that I'm a **logged-out** user:
**When**: I will only be able to search lists and tasks in a demo capacity, the results will be limited to the top 5 results. 
**then**: I will covey the ability to see more lists and tasks to decide what's next for my weekend. 

## Tasks
As a **logged-in** user, I want to be able to make and view tasks on lists, so that I can have reminders and suggestions for travel plans, preparation and enjoyment.

### Questions❓ 
> **What will be the route for this page?**
This page will be found at either /dashboard or another fun path name TBD.

> **Can a user view all of their Tasks without them being sorted into individual Lists?**
Yes, a user will be able to see a main list with all incomplete tasks

> **How will a user add a new Task?**
A user will click on a list to add a Task to that list, and there will be a text bar with an "Add Task" placeholder prompt, when the user clicks into the text bar and starts typing, the "Add this Task" button will appear.

> **Will the page refresh when a user adds a new Task?**
No, the application will be using AJAX.

> **What happens if a user tries to add an empty/blank Task to a list?**
The "Add this Task" button will be disabled until the user starts to type.

> **How will the user know what Task they are editing?**
The Task will be highlighted once selected.

> **How will a user mark a Task as complete**
TBD, but perhaps there will be a select dropdown beside the task that has options to delete, edit, mark as complete. Then the task can be scratched out, crossed out, or some type of CSS property can be applied to the complete task. Alternatively, the task can be removed and sent to a completed list.

> **Will a user be able to add Notes to a Task?**
If implementation is not too difficult yes the user will be able to add notes to each task.

> **Can a user assign a Due Date to a Task?**
Perhaps, but for now the user can just write in the text of Task when they should do it by. Potential later features can have this.

> **Can a user edit a Task name?**
Yes, a user can edit a task via an edit button or drop down select. Depending on which route we use.

> **Can a user delete a Task?**
Yes, a user can delete a task via an edit button or drop down select. Depending on which route we use.

> **Can a user recover a deleted Task?**
Yes, deleted Tasks will go to a deleted tasks list. Maybe for a later feature.

> **Will a user be able to see completed Tasks?**
Yes, completed tasks will stay on the list but crossed out and be added to a completed task list. Or tasks will just go to a completed task list.

> **What will happen when a user completes a task?**
Potential css styling of the task completed, crossing it out, putting a line through it, changing the color, etc.

### Acceptance Criteria ✅ 
Given that I'm a **logged-in** user:
**When** I try to access the Tasks page
**Then** I will be sent to the /dashboard path with AJAX.

**When** I click on a list to view the Tasks on that list
**Then** I will see that list and its contents.

**When** I click on a Task
*Then** I will be redirected to /dashboard with AJAX.

**When** I click on "Add Task" and start typing in the text field
**Then** The "Add this Task" button will appear and become clickable.

**When** I attempt to add a blank Task
**Then** The "Add this Task" button will still be disabled.

**When** I click on a Task to edit it
*Then** The task becomes highlighted.

**When** I click on a Task to edit it
**Then** a select list comes up to choose delete, edit, mark complete? Choosing edit a text field then comes up with the ability to alter text.

**When** I want to save my Task edit, I click out of the text box containing the Task name,
**Then** my edit automatically saves.

**When** I want to delete a Task, I click on the Task and click the Delete button from the potential select field,
**Then** I am asked to confirm before the task is deleted

**When** I wish to see my incomplete Tasks, and I click on the "Incomplete Tasks" tab,
**Then** I can see my incomplete Tasks.

**When** I wish to see completed Tasks, and I click on the "Completed Tasks" tab,
**Then** I can see my completed Tasks.

**When** I want to see all of my Tasks at once, and I click "All Tasks",
Then I will see all of my Tasks, in one long unordered list of Tasks.


Given that I'm a **logged-out** user:
**When** I try to access the Tasks page
**then** I will be redirected to the '/' path.

## Bonuses
### Questions
### Acceptance Criteria