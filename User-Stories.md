# User Stories
**User Stories** demonstrate the functionality of a feature from the perspective of a user, while the **Acceptance Criteria** defines our boundaries for each one.

| User Stories |
| ----- |
| 1. [Sign Up](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#sign-up) | 
| 2. [Demo User](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#demo-user) |
| 3. [Login](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#login) |
| 4. [Logout](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#logout) |
| 5. [Account](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#account) |
| 6. [Lists](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#lists) |
| 7. [List Summary](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#list-summary) |
| 8. [Search](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#search-) |
| 9. [Tasks](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#tasks) |
| 10. [Bonuses](https://github.com/TheGuilbotine/TheIdealess/wiki/User-Stories#bonuses) |

## Sign Up

As an **unauthorized user**, I want to be able to create an account via a signup form to have full access to all the features of **WhatsNext**.

### Questions❓ 
1. **What will be required to sign-up?**
    > A user will be required to provide a username, full name, password, and a valid email address when signing up.

2. **Will we confirm the password during sign-up?**
    > Yes, the password will be verified with a confirm password field.

*3. **How long should the user session last?**
    > A user session will last for one week.

4. **What does the User Experience(UX) like? What does the form look like? How simple is it?**
    > The UX will be simple/modern, incorporating blue and orange color scheme with a logo. The form will have the fields: username, password, first name, last name, city, country, confirm password.

5. **Where should the user be redirected after signup?**
    > The new user will be redirected to the users `/` route.

6. **What happens if the user has signed up previously? (what makes a user unique?)**
    > An error will occur and inform that sign up was unsuccessful because that user/email is already in use. An email and username will make a user unique.

7. **What are the password requirements?**
    > A password will require a length of at least 8 characters. It will also require at least one lower case letter, one upper case letter, one number, and one symbol.

8. **What happens if the user's password isn't strong enough?**
    > The form will render again and an error will be provided to the user, stating that the password requires certain criteria.

9. **Are we allowing sign up via OAuth?**
    > No, OAuth will not be required for sign up. We will be using Session Storage Authentication. We will also be suing csurf protection.

10. **Do we need a confirmation email 📬 ?**
    > No, there will not be a need for a confirmation email 📬 .

11. **What routes should we use for sign up?**
    > The route `/register` will be used for sign up.

### Acceptance Criteria ✅ 
#### Given I am at a sign up form
* with all these mandatory fields: _First Name_, _Last Name_, _Email Address_, _Password_, and _Confirm Password_
##### Success
| Scenario: | User enters valid data |
| --- | :--- |
| **When** | I enter valid inputs for all of the required fields |
| **And** | I submit the form |
| **Then** | the new user account will be created |
| **And** | the user will be redirected to the users dashboard `/:username` route |
##### Failure 1
| Scenario | User enters existing email/username |
| --- | :--- |
| **When** | I fill out all form fields |
| **And** | I enter an existing email or username |
| **And** | I submit the form |
| **Then** | an error message should appear _"email or username field is already in use"_ |
##### Failure 2
| Scenario | User enters non-matching passwords|
| --- | :--- |
| **When** | I fill out all form fields |
| **And** | I enter a password doesn't match the confirm password |
| **And** | I submit the form |
| **Then** | an error message should appear _"password field is not matching"_ |
##### Failure 3
| Scenario | User enters a weak password |
| --- | :--- |
| **When** | I fill out all form fields |
| **And** | I enter a password that doesn't meet the criteria: 1. shorter than 8 characters, 2. without one lowercase/uppercase alpha character, 3. number, and 4. symbol, and submit the form |
| **Then** | an error message should appear _"password is not strong because of certain criteria"_ |

## Demo User

As a **Demo User**, I would like to have full access in order to see if **WhatsNext** fits my needs and to quickly test all of the features.

### Questions❓ 
1. **What can a demo user do?**
    > A _Demo User_ will have full access to the website. They will be able to add tasks, create lists, and view user created lists.

2. **Does a demo user have to sign up?**
    > No, a _Demo User_ will not have to sign up. Unless they want to save lists and tasks. Demo users have time limits.

3. **What is the goal of setting up a demo user feature?**
    > To enable a _Demo User_ the ability to test and experience all of the features of **WhatsNext**. 

### Acceptance Criteria ✅ 
#### Given that I am at the home page
##### Success
| Scenario: | User signs in as Guest |
| --- | :--- |
| **When** | I press the `Sign in as guest` button |
| **Then** | I will log in to a pre-seeded account |
| **And** | I will be redirected to the users dashboard |
| **And** | I will have full access to all features |

## Login
As a **user**, I want to be able to create tasks and lists so that I can keep track of things I want to accomplish.

### Questions❓ 
1. **Will the user enter a username or an email address to login?**
    > User will log in via email and password

2. **What routes should we use for login?**
    > User will login via `/login` route

3. **Where should the user be redirected after login?**
    > User will be redirected to the user `/username` homepage

4. **Will we allow OAuth authentication via a third party?**
    > Not yet -- maybe in a future story

5. **What happens if the user doesn't exist yet?**
    > Display the message Invalid Login 😿 please try again.

6. **What happens if the user enters the wrong password?**
    > Display the message Invalid Login 😿 please try again.

7. **Should this story include allowing a user to reset their password?**
    > Not yet -- maybe in a future story

8. **Should logging in use session-based or use token-based authentication?**
    > We will use session-based auth for now.

### Acceptance Criteria ✅ 
#### Given that I'm at the login page:
* with the mandatory fields: _Email Address_ and _Password_
##### Success
| Scenario: | User enters a valid username and password |
| --- | :--- |
| **When** | I enter valid inputs |
| **And** | I submit the form |
| **Then** | I will be redirected to the users dashboard |
##### Failure 1
| Scenario | User enters invalid email/username combination |
| --- | :--- |
| **When** | I fill out the form fields |
| **And** | I enter an invalid username and/or password |
| **And** | I submit the form |
| **Then** | an error message should appear _"Invalid Login. Please Try Again."_ |
##### Failure 2
| Scenario | User enters a non-existent username/email |
| --- | :--- |
| **When** | I fill out the form fields |
| **And** | I enter an invalid username and/or password |
| **And** | I submit the form |
| **Then** | an error message should appear _"Invalid Login. Please Try Again."_ |


1. **When** I'm on the /login route

    **Then** there will be a login form with an email and password field and a `Login` button to submit the form.

2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the `Login` button

    **Then** at the top of the form, I will see a red message Invalid Login :( please try again.

3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the `Login` button

    **Then** at the top of the form, I will see a red message Invalid Login :( please try again.

4. **When** I try to fill out the form with a valid email and password and press Enter or press the `Login` button

    **Then** I will be redirected to the homepage at the `/` route

#### Given that I am a logged-in user:
1. **When** I refresh the homepage at the `/:username` route

    **Then** I will still be logged in

#### Given that I am a logged-out user:
1. **When** I try to navigate to the homepage at the `/` route

    **Then** Display homepage with log up, sign in, or demo user capabilities.

## Logout
As a **logged-in user**, I want to be able to end my session and log out of my account to protect my privacy and information when I am not using the application. 

### Questions❓ 
1. **How do I logout as a logged-in user?**
    > User will click `Logout` button

2. **Where will the user be redirected after logging out?**
    > User will be redirected to the homepage at the `/` route

3. **What happens if the user tries to navigate back after logging out?**
    > User will be redirected to the `/login` route

### Acceptance Criteria ✅ 
#### Given that I'm logged in:
##### Success
| Scenario: | User is able to log out on any page |
| --- | :--- |
| **When** | I navigate to any page |
| **And** | I press the `Logout` button |
| **Then** | I will be redirected to the homepage |

#### Given that I am a _Logged-in_ User:
1. **When** I am viewing any page

    **Then** I will be able to locate the logout button in the navigation bar.

**When** I click the `Logout` button

    **Then** I will be logged out of my account and redirected to the homepage at the `/` route.


## Account
As a **logged-in user**, I want to be able to interact and manipulate my account settings as well as my lists and tasks. 

### Questions❓ 
1. **What will be the route for this page?** 
    > `/:username`

2. **Does the user have to be logged in to see this page?**
    > Yes, Demo users will see a mock-up dashboard.

3. **Where will the user access this page?**
    > By an icon located somewhere at the top of the page. It will persist across all pages.

4. **What will the account page be called?**
    > My Map **TBD**

5. **What will the user be able to do on the Account page?**
    > Users will be able to view their tasks / lists and manipulate them. 

6. **Will users be able to change their username?**
    > Yes! there will be a small settings pop-up where usernames can be edited. 

7. **Will users be able to change their password here?**
    > Yes! Users will be able to change their passwords, email addresses will not be allowed to be changed. 

8. **Will users be able to navigate to their Rewards page from here?**
    > TBD - Yes! Users will be able to navigate to their 

### Acceptance Criteria ✅ 
#### Given that I'm logged out:
##### Success
| Scenario: | Logged out User will see login page |
| --- | :--- |
| **When** | I navigate to any page |
| **Then** | I will see the `Login` |
| **And** | I will be able to login |

#### Given that I'm logged in:
##### Success
| Scenario: | Logged in User will use features |
| --- | :--- |
| **When** | I navigate to any page |
| **Then** | I will be in the dashboard |
| **And** | I will be able to use the features |

#### Given that I'm a _logged-out_ user:
1. **When** the landing page is displayed it gives a brief description of the app.
    
    **Then** I will be able to click a log-in button.

#### Given that I'm a _logged-in_ user:
1. **When** I can view my dashboard.

    **Then** I am able to interact with my tasks and lists. 

## Lists📝 
As a **logged-in** user, I want to be able to make a list of tasks, so that I can have reminders and suggestions for travel plans, preparation and enjoyment.

### Questions❓ 
1. **How does a user create a list?**
    > By using a `Create` button allowing them to create a new list on their dashboard.

2. **What does a list comprise of?**
    > A list is comprised of a name describing what the tasks are based around and the tasks that the user can add.

3. **Will the user be able to add existing *reminders* to a list?**
    > A user should be able to select a task and move it to a selected list.

4. **Will the user be able to delete a list?**
    > Using a `Delete this List` button the user should be able to remove a list from his dashboard.

5. **What if a user creates a *reminder* that is not assigned to a list?**
    > There will be a `Yet to be assigned` list that unassigned tasks will be set to as default.

### Acceptance Criteria ✅ 
#### Given that I'm logged in:
* And I'm at the dashboard
##### Success 1
| Scenario: | User can add a task |
| --- | :--- |
| **When** | I press the `Create a List` |
| **Then** | I will see a form with the fields: <br><ul><li>title/name</li><li>description</li></ul> |

##### Success 2
| Scenario: | User can delete a task |
| --- | :--- |
| **When** | I press the `Delete` button on a `List` |
| **Then** | the `List` will be deleted dynamically |

##### Success 3
| Scenario: | User can edit a task |
| --- | :--- |
| **When** | I press the `Edit` button on a `List` |
| **And** | Change the text |
| **And** | I press `Enter` or `Finish` |
| **Then** | the `List` will be edited dynamically |

#### Given that I'm a _logged-in_ user:
1. **When** I am on my homepage, I can click the "Create a List" button to create a new task list.

    **Then** I am redirected and asked to fill out pertinent information, including a title/name for the list and a description for that list.

2. **When** I am reviewing a list, I can delete the task list by using the `Delete this List` button.

    **Then** I am asked to confirm my decision to delete the list to avoid accidental deletion.

3. **When** I select a task by clicking on the task text.

    **Then** I will have a dropdown menu allowing me to move this task to another list.

## List Summary
As a **logged-in user**, I want to be able to look at a summary of my complete/incomplete tasks so that I can keep track of planning, prep, and enjoyment of my travel.

### Questions❓ 
1. **How will the list summary be shown?**

    > Each list should be displayed by name along with a number in red indicating how many tasks are left to be completed on that list.

### Acceptance Criteria ✅ 
#### Given that I'm a _logged-in_ user:
1. **When** I am on my dashboard

    **Then** I will see a list of all of my chores on one part of the page.

2. **When** I look at my lists

    **Then** I will see the name of each list and the number of incomplete tasks associated with that list.

## Search 🔍 
As a **user**, I want to be able to search for other lists so I cannot be a boring square. 

### Questions❓ 
1. **Where will the search be located on the webpage?**
    > TBD A search bar will be located in the middle of the page at the top.  

2. **What will be the visual features indicating it is the search bar?**
    > The search bar will be represented by a contrasting input box with a magnifying glass icon button that will serve as the `search` button. 

3. **What is the purpose of the search bar?**
    > The search bar will allow users to search other lists \ tasks by keyword which will return lists \ tasks that have similar tags on them. 

### Acceptance Criteria ✅ 
#### Given that I'm a _logged-in_ user:
1. **When**: I will be able to find a search bar located at the top at my dashboard. 

    **Then**: I will be able to search for other tasks \ lists via keywords. 

#### Given that I'm a _logged-out_ user:
1. **When**: I will only be able to search lists and tasks in a demo capacity, the results will be limited to the top 5 results. 

    **Then**: I will covey the ability to see more lists and tasks to decide what's next for my weekend. 

## Tasks
As a **logged-in** user, I want to be able to make and view tasks on lists, so that I can have reminders and suggestions for travel plans, preparation and enjoyment.

### Questions❓ 
1. **What will be the route for this page?**
    > This page will be found at either `/:username` or another fun path name TBD.

2. **Can a user view all of their Tasks without them being sorted into individual Lists?**
    > Yes, a user will be able to see a main list with all incomplete tasks

3. **How will a user add a new Task?**
    > A user will click on a list to add a Task to that list, and there will be a text bar with an `Add Task` placeholder prompt, when the user clicks into the text bar and starts typing, the `Add this Task` button will appear.

4. **Will the page refresh when a user adds a new Task?**
    > No, the application will be using AJAX.

5. **What happens if a user tries to add an empty/blank Task to a list?**
    > The `Add this Task` button will be disabled until the user starts to type.

6. **How will the user know what Task they are editing?**
    > The Task will be highlighted once selected.

7. **How will a user mark a Task as complete**
    > There will be beside the task, that will include delete, edit, mark as complete. Then the task can be scratched out, crossed out, or some type of CSS property can be applied to the completed task. Alternatively, the task can be removed and sent to a completed list.

8. **Will a user be able to add Notes to a Task?**
    > If implementation is not too difficult yes, the user will be able to add notes to each task.

9. **Can a user assign a Due Date to a Task?**
    > Perhaps, but for now the user can just write the text of the due date. Potential later features can have this.

10. **Can a user edit a Task name?**
    > Yes, a user can edit a task via an edit button.

11. **Can a user delete a Task?**
    > Yes, a user can delete a task via an edit button.

12. **Can a user recover a deleted Task?**
    > Yes, deleted Tasks will go to a deleted tasks list. Maybe for a later feature.

13. **Will a user be able to see completed Tasks?**
    > Yes, completed tasks will stay on the list but crossed out and be added to a completed task list. Or tasks will just go to a completed task list.

14. **What will happen when a user completes a task?**
    > Potential CSS styling of the task completed, crossing it out, putting a line through it, changing the color, etc.

### Acceptance Criteria ✅ 
#### Given that I'm a _logged-in_ user:
1. **When** I try to access the `Tasks` page

    **Then** I will be sent to the `/dashboard` path with AJAX.

2. **When** I click on a list to view the `Tasks` on that list

    **Then** I will see that list and its contents.

3. **When** I click on a `Task`

    **Then** I will be redirected to `/dashboard` with AJAX.

4. **When** I click on `Add Task` and start typing in the text field

    **Then** The `Add this Task` button will appear and become clickable.

5. **When** I attempt to add a blank Task

    **Then** The `Add this Task` button will still be disabled.

6. **When** I click on a Task to edit it

    **Then** The task becomes highlighted.

7. **When** I click on a Task to edit it

    **Then** a select list comes up to choose delete, edit, mark complete? Choosing edit a text field then comes up with the ability to alter text.

8. **When** I want to save my Task edit, I click out of the text box containing the Task name

    **Then** my edit automatically saves.

9. **When** I want to delete a Task, I click on the Task and click the Delete button from the potential select field

    **Then** I am asked to confirm before the task is deleted

10. **When** I wish to see my incomplete Tasks, and I click on the `Incomplete Tasks` tab

    **Then** I can see my incomplete Tasks.

11. **When** I wish to see completed Tasks, and I click on the `Completed Tasks` tab

    **Then** I can see my completed Tasks.

12. **When** I want to see all of my Tasks at once, and I click `All Tasks`

    **Then** I will see all of my Tasks, in one long unordered list of Tasks.

#### Given that I'm a _logged-out_ user:
1. **When** I try to access the Tasks page

   **Then** I will be redirected to the `/` path.

## Bonuses
### Questions❓ 
### Acceptance Criteria ✅ 