## User Creation
As a demo user, I want to be able to use a demo login so that I can see if *WhatsNext* fits my needs.  
> simulate create / edit task / list 

As a new user, I want to be able to create an account to have full access to all the features of *WhatsNext*. 
How long should the user session last?
What information are we collecting from the user?
What does the UX like? What does the form look like? How simple is it?
Where should the user be redirected after signup?
What happens if the user has signed up previously? (what makes a user unique?)
What are the password requirements?
What happens if the user's password isn't strong enough?
Are we allowing sign up via OAuth?
Do we need a confirmation email?
What routes should we use for sign up?



As a user, I want to be able to create tasks and lists so that I can keep track of things I want to accomplish.

### Questions
> Will the user enter a username or an email address to login?
User will login via email and password

> What routes should we use for login?
User will login via /login route

> Where should the user be redirected after login?
User will be redirected to the / homepage

> Will we allow OAuth authentication via a third party?
Not yet -- maybe in a future story

> What happens if the user doesn't exist yet?
Display the message Invalid Login :( please try again.

> What happens if the user enters the wrong password?
Display the message Invalid Login :( please try again.

> Should this story include allowing a user to reset their password?
Not yet -- maybe in a future story

> Should logging in use session-based or use token-based authentication?
We will use token-based auth for now


### Acceptance Criteria
> Given that I'm a logged-out user and
When I'm on the /login route
Then there will be a login form with an email and password field and a "Login" button to submit the form.

> When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
Then at the top of the form, I will see a red message Invalid Login :( please try again.

> When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
Then at the top of the form, I will see a red message Invalid Login :( please try again.

> When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
Then I will be redirected to the homepage at the / route

> Given that I am a logged-in user
When I refresh the homepage at the / route
Then I will still be logged in

> Given that I am a logged-out user
When I try to navigate to the homepage at the / route
Then I will be redirected to the /login route


As a user, I want to be able to look at a summary of my completed/incomplete task so that I can keep track of my existence.

As a user, I want to be able to search for other lists so I can not be a boring square. 


 