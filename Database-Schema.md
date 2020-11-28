---
`Books`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key       	|
| `name`         	| string   	| not null 	|
| `description`  	| text     	|          	|
| `releaseDate`  	| date     	| not null 	|
| `pageCount`    	| integer  	| not null 	|
| `publisherId`  	| integer  	| not null, ref: (publisher(id)) 	|
| `bookAuthorId` 	| integer  	| not null, ref: (bookAuthor(id))	|
| `bookGenreId`  	| integer  	| not null , ref: (bookGenre(id))	|

---
`UserBooks`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key       	|
| `review`  	| text     	|  	|
| `rating`    	| integer  	|  	|
| `status`  	| isIn : [haveRead, reading, wantToRead], maybe 2 states  | not null	|
| `userId`        | integer   	| not null, ref: (user(id)) 	|
| `bookId`  	| integer     	| not null, ref: (book(id))   	|

---
`Users`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| PK       	|
| `name`  	| string     	| not null, unique |
| `email`    	| string(email?)| not null, unique |
| `password`  	| bytea | not null	|

---
`Authors`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key        	|
| `name`  	| string     	| not null      |

---
`Genres`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| PK       	|
| `name`  	| String     	| not null      |

---
`AuthorGenres`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key       	|
| `authorId`  	| integer     	| not null, ref: (author(id))     |
| `genreId`       | integer       | not null, ref: (genre(id))      |

---
`BookGenres`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key        	|
| `bookId`  	| integer     	| not null, ref: (book(id))      |
| `genreId`       | integer       | not null, ref: (genre(id))     |

---
`BookAuthors`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key        	|
| `bookId`  	| integer     	| not null, ref: (book(id))      |
| `authorId`      | integer       | not null, ref: (author(id))    |

---
`Publishers`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key        	|
| `name` 	        | string     	| not null, unique |
| `location`      | string        | not null         |

---
`Friends`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	|  not null, primary key       	|
| `userId`  	| integer     	| not null, ref: (user(id))     |
| `friendId`      | integer       | not null, ref: (user(id))     |