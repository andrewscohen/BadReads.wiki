## `Database Schema Visual`
![Database schema](https://user-images.githubusercontent.com/67562159/100524977-ead4e200-318a-11eb-8b68-af9982f2a8a0.png)

---
`Books`
---

| **Name**      | **DataType** 	| **Details**  	|
|-------------------|-------------|-------------|
| `id`           	| integer  	| not null, primary key       	|
| `name`         	| string   	| not null 	|
| `description`  	| text     	|          	|
| `releaseDate`  	| date     	| not null 	|
| `pageCount`    	| integer  	| not null 	|
| `publisherId`  	| integer  	| not null    |
| `bookAuthorId` 	| integer  	| not null    |
| `bookGenreId`  	| integer  	| not null    |
| `createdAt`  	  | datetime  	| not null    |
| `updatedAt`       | datetime  	| not null    |

- `publisherId` references `Publishers` table.
- `bookAuthorId` references `BookAuthors` table.
- `bookGenreId`references `BookGenres` table.
- Sequelize `belongsTo` `Publishers` association.
- Sequelize  `belongsToMany` `BookAuthors` association.
- Sequelize `belongsToMany` `BookGenres` association.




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
| `createdAt`  	| datetime  	| not null |
| `updatedAt`  	| datetime  	| not null |

---
`Users`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| PK       	|
| `name`  	| string     	| not null, unique |
| `email`    	| string(email?)| not null, unique |
| `password`  	| bytea | not null	|
| `createdAt`  	| datetime  	| not null |
| `updatedAt`  	| datetime  	| not null |

---
`Authors`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key        	|
| `name`  	| string     	| not null      |
| `createdAt`  	| datetime  	| not null |
| `updatedAt`  	| datetime  	| not null |

---
`Genres`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| PK       	|
| `name`  	| String     	| not null      |
| `createdAt`  	| datetime  	| not null |
| `updatedAt`  	| datetime  	| not null |

---
`AuthorGenres`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key       	|
| `authorId`  	| integer     	| not null, ref: (author(id))     |
| `genreId`       | integer       | not null, ref: (genre(id))      |
| `createdAt`  	| datetime  	| not null |
| `updatedAt`  	| datetime  	| not null |

---
`BookGenres`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key        	|
| `bookId`  	| integer     	| not null, ref: (book(id))      |
| `genreId`       | integer       | not null, ref: (genre(id))     |
| `createdAt`  	| datetime  	| not null |
| `updatedAt`  	| datetime  	| not null |

---
`BookAuthors`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key        	|
| `bookId`  	| integer     	| not null, ref: (book(id))      |
| `authorId`      | integer       | not null, ref: (author(id))    |
| `createdAt`  	| datetime  	| not null |
| `updatedAt`  	| datetime  	| not null |

---
`Publishers`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	| not null, primary key        	|
| `name` 	        | string     	| not null, unique |
| `location`      | string        | not null         |
| `createdAt`  	| datetime  	| not null |
| `updatedAt`  	| datetime  	| not null |

---
`Friends`
---

| **Name**      | **DataType** 	| **Details**  	|
|--------------	|----------	|----------	|
| `id`           	| integer  	|  not null, primary key       	|
| `userId`  	| integer     	| not null, ref: (user(id))     |
| `friendId`      | integer       | not null, ref: (user(id))     |
| `createdAt`  	| datetime  	| not null |
| `updatedAt`  	| datetime  	| not null |
