# **MINIMUM VIABLE PRODUCT FEATURES (MVP)**

## Start: Create the Database
---


## 1. Books Home Page

---

#### Client
    - a page to display the books on
    - request to the server to send the books to that page
    - each book should have a clickable title to launch Book Info Page

#### Server
    - / GET request that queries the database for all books
    - Render that list of books to the page

#### Database
    - Receive a query from the server and send the results of that query back to the server



## 2. Book Info Page

---

#### Client
    - a page to display the information about a book when that book is clicked on the book homepage
    - should display all book information

#### Server
    - / GET request that queries the database for a book by id
    - Render that information to the page

#### Database
    - Create the models
      - Define constraints and associations
    - Migrate the models
    - Seed them
      - Gather data and format it to enter the database.



##  3. New Account Creation

---

#### Client
    - form that will take username, email, password, confirm password
    - send this form information to the server
    - also takes a hidden csrf value

#### Server
    - route that sends a GET request that renders the view page
    - route that sends a POST request to add the form data to the database
    - send a query to the database to check if the email provided is unique and valid
    - encrypt and salt the user password
    - add csurfProtection

#### Database
    - receive information from the server checks if information is unique when needed
    - adds a new entry to the User table



## 4. Login

---

#### Client

  - view page
    - will have form that takes in email and password
    - send this info to the server
    - also take a hidden csrf value

#### Server

  - route that sends a GET request to render the view page
  - route that sends a POST request to see if submitted email and password combo is in database
    - if it isn't, renders a new layout to view page displaying rejection message
  - add csurfProtection
  - session cookie expire false

#### Database

    - receive information from server
    - check to see if the information matches any of the users stored in the database

- demo user

    - add a button to page for default login info
    - session cookie expires when they exit the site

- Users can use a demo login to try the site
- User Authentication So user don't get logged out page to page



## 5. Log Out

---

#### Client

    - a logout button that persists through every page
    - send a request to delete user cookie

#### Server
    - send a response to confirm cookie deletion


## 6. Bookshelves

---

#### Client

#### Server

#### Database

- Ability to collect Books per user account
- Ability to categorize books by read state (i.e read, currently reading or want to read)



## 7. Reviews

---

#### Client

#### Server

#### Database

- On your review in "comments section", your rating is displayed
- Would display text that each user writes
- Order by most recent



## 8. Ratings

---

#### Client

#### Server

#### Database

- Can exist on multiple pages where the bookId is referenced as an average score
- Displays your personal rating of each book you rated on your Bookshelf



## 9. Read Status (will read, have read, etc.)

---

#### Client

#### Server

#### Database

_read status_



## 10. Hosting on Heroku

---

- Hosted on a live link that never sleeps

## POSSIBLE FEATURES

---

- **Bonus:** Review Would display user profile picture (?)
- **Bonus:** Sorting into Genre Lists
- **Bonus:** Search across multiple models
- **Bonus:** Tags
- **Bonus:** Filter options for reviews (createdAt, rating)


- Link to page about the book / GET from Book Table
- Shows Reviews (only place that shows reviews)
- An aggregate rating is displayed on the books page
