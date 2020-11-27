EXAMPLE: 
"As a (INSERT ROLE HERE), 
I want to (INSERT ACTION HERE), 
so that I can (INSERT REASON HERE)".

"As a reader who likes bad books, 
I want to follow bad authors , 
so that I can read more bad books".

"As a computer user,
I want to be able to log into an account on this website, 
so that I can save the bad books I've read and the bad books I want to read."


"As a bad book reader
I want to be able to display my favorite worst books, 
so that I can share with all my friends"

"As someone that enjoys comically bad things, like Nicolas Cage Films, 
I want to be able to find the most ridiculous books available, 
so that I can mock and make memes out of them."

"As a bad reads reviewer, 
I want to be able to discuss bad books in a genre, bad authors and individual bad books, 
so that I can satisfy my need to mock things publicly."

"As a bad book reader, 
I want to be able to find kindred spirits who hate similar things,
so that I can start to fill the bottomless pit of emptiness that occupies the place where my heart should be."

"As someone who is an active reader, 
I want to be able to track what I'm reading and what I want to read, 
so I can engage with reading"

---
* Login
---
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

** Questions
Will the user enter a username or an email address to login?
User will login via email and password
What routes should we use for login?
User will login via /login route
Where should the user be redirected after login?
User will be redirected to the / homepage
Will we allow OAuth authentication via a third party?
Not yet -- maybe in a future story
What happens if the user doesn't exist yet?
Display the message Invalid Login :( please try again.
What happens if the user enters the wrong password?
Display the message Invalid Login :( please try again.
Should this story include allowing a user to reset their password?
Not yet -- maybe in a future story
Should logging in use session-based or use token-based authentication?
We will use token-based auth for now

** Acceptance Criteria

Given that I'm a logged-out user and
When I'm on the /login route
Then there will be a login form with an email and password field and a "Login" button to submit the form.
When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
Then at the top of the form, I will see a red message Invalid Login :( please try again.
When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
Then at the top of the form, I will see a red message Invalid Login :( please try again.
When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
Then I will be redirected to the homepage at the / route.
Given that I am a logged-in user
When I refresh the homepage at the / route
Then I will still be logged in
Given that I am a logged-out user
When I try to navigate to the homepage at the / route
Then I will be redirected to the /login route
* Signup
---
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Bluebird.

** Questions
Will the user enter a username and an email address to signup?
Will we confirm their password during signup?
What routes should we use for signup?
Where should the user be redirected after signup?
Will we allow OAuth authentication via a third party?
What happens if the user with the username or email already exists?
What happens if the user enters the wrong password confirmation?

** Acceptance Criteria

Given that I'm a user who has not signed up yet and
When I'm on the /signup route
Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
Then at the top of the form, I will see a red message User with that email or username already exists.
When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
Then at the top of the form, I will see a red message Password must be at least 6 characters long.
When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
Then I will be redirected to the homepage at the / route.
Given that I am a user that just signed up
When I refresh the homepage at the / route
Then I will still be logged in
* Demo User
---

As a first-time user who just wants to demo Bluebird, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access Bluebird without having to go through the trouble of creating a new account.

** Questions

** Acceptance Criteria

* Logout
As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

** Questions

** Acceptance Criteria