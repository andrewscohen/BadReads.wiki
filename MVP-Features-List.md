# **MINIMUM VIABLE PRODUCT FEATURES (MVP)**

## 1. Hosting on Heroku

---

- [X] Hosted on a live link that never sleeps
- [ ] a task list item
- [ ] list syntax required
- [ ] normal **formatting**, @mentions, #1234 refs
- [ ] incomplete
- [x] completed

## 2. New account creation

---

#### Client Side
    - form that will take username, email, password, confirm password
    - send this form information to the server
    - also takes a hidden csrf value

#### Server Side
   - route that sends a GET request that renders the view page
   - route that sends a POST request to add the form data to the database
   - send a query to the database to check if the email provided is unique and valid
   - encrypt and salt the user password
   - add csurfProtection

#### Database Side
  - receive information from the server checks if information is unique when needed
  - adds a new entry to the User table

## 3. login, and guest/demo login

---

- client side

  - view page
    - will have form that takes in email and password
    - send this info to the server
    - also take a hidden csrf value

- server side

  - route that sends a GET request to render the view page
  - route that sends a POST request to see if submitted email and password combo is in database
    - if it isn't, renders a new layout to view page displaying rejection message
  - add csurfProtection
  - session cookie expire false

- database side

  - receive information from server
  - check to see if the information matches any of the users stored in the database

- demo user

  - add a button to page for default login info
  - session cookie expires when they exit the site

- Users can use a demo login to try the site
- User Authentication So user don't get logged out page to page

## 4. log out

---

- client side

  - a logout button that persists through every page
  - send a request to delete user cookie

- server side
  - send a response to confirm cookie deletion

## 5. Books

---

- client side

- server side

- database side

- Link to page about the book / GET from Book Table
- Shows Reviews (only place that shows reviews)
- An aggregate rating is displayed on the books page

## 6. Bookshelves

---

- client side

- server side

- database side

- Ability to collect Books per user account
- Ability to categorize books by read state (i.e read, currently reading or want to read)

## 7. Ratings

---

- client side

- server side

- database side

- Can exist on multiple pages where the bookId is referenced as an average score
- Displays your personal rating of each book you rated on your Bookshelf

## 8. Reviews

---

- client side

- server side

- database side

- On your review in "comments section", your rating is displayed
- Would display text that each user writes
- Order by most recent

## 9. Read Status (will read, have read, etc.)

---

- client side

- server side

- database side

_read status_

## POSSIBLE FEATURES

---

- **Bonus:** Review Would display user profile picture (?)
- **Bonus:** Sorting into Genre Lists
- **Bonus:** Search across multiple models
- **Bonus:** Tags
- **Bonus:** Filter options for reviews (createdAt, rating)
