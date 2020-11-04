Welcome to the bookstore-api-tests wiki!

Reference: https://demoqa.com/swagger

***

- [ ] **Get books endpoint:** [GET /BookStore/v1/Books](https://demoqa.com/swagger/#/BookStore/BookStoreV1BooksGet)
    - [x] [+] Test retrieval of books
    - [ ] ...

***

- [ ] **Add books to user endpoint:** [POST /BookStore/v1/Books](https://demoqa.com/swagger/#/BookStore/BookStoreV1BooksPost)
    - [x] [+] Add 1 book to user
    - [ ] [+] Add several book to user
    - [ ] [+] Add all books to user
    - [ ] [-] Add 0 books to user
    - [ ] ...

***

- [ ] **Get book by ISBN endpoint:** [GET /BookStore/v1/Book?{ISBN}](https://demoqa.com/swagger/#/BookStore/BookStoreV1BookGet)
    - [x] [+] Test book retrieval success
    - [x] [-] Test book retrieval error, "ISBN supplied is not available in Books Collection!"
    - [ ] ...
