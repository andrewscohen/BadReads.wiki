---
*Books Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| name         	| String   	| not null 	|
| description  	| Text     	|          	|
| releaseDate  	| Date     	| not null 	|
| pageCount    	| integer  	| not null 	|
| publisherId  	| integer  	| not null, ref: (publisher(id)) 	|
| bookAuthorId 	| integer  	| not null, ref: (bookAuthor(id))	|
| bookGenreId  	| integer  	| not null , ref: (bookGenre(id))	|

---
*UserBooks Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| review  	| Text     	|  	|
| rating    	| integer  	|  	|
| status  	| isIn : [haveRead, reading, wantToRead], maybe 2 states  | not null	|
| userId        | Integer   	| not null, ref: (user(id)) 	|
| bookId  	| Integer     	| not null, ref: (book(id))   	|

---
*Users Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| name  	| String     	| not null, unique |
| email    	| String(email?)| not null, unique |
| password  	| bytea | not null	|

---
*Authors Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| name  	| String     	| not null      |

---
*Genres Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| name  	| String     	| not null      |

---
*AuthorGenres Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| authorId  	| Integer     	| not null, ref: (author(id))     |
| genreId       | Integer       | not null, ref: (genre(id))      |

---
*BookGenres Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| bookId  	| Integer     	| not null, ref: (book(id))      |
| genreId       | Integer       | not null, ref: (genre(id))     |

---
*BookAuthors Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| bookId  	| Integer     	| not null, ref: (book(id))      |
| authorId      | Integer       | not null, ref: (author(id))    |

---
*Publishers Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| name 	        | String     	| not null, unique |
| location      | String        | not null         |

---
*Friends Table*
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| id           	| Integer  	| PK       	|
| userId  	| Integer     	| not null, ref: (user(id))     |
| friendId      | Integer       | not null, ref: (user(id))     |