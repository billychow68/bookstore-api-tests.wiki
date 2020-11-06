Welcome to the bookstore-api-tests wiki!

Reference: https://demoqa.com/swagger

***

- [ ] **Get books endpoint:** [GET /BookStore/v1/Books](https://demoqa.com/swagger/#/BookStore/BookStoreV1BooksGet)
    - [x] [+] Test retrieval of books
    - [ ] ...

***

- [ ] **Add books to user endpoint:** [POST /BookStore/v1/Books](https://demoqa.com/swagger/#/BookStore/BookStoreV1BooksPost)
    - [x] [+] Add 1 book to user collection
    - [ ] [+] Add several books to user collection
    - [ ] [+] Add all books to user collection
    - [ ] [-] Add 0 books (none specified) to user collection
    - [x] [-] Attempt to add a book (invalid ISBN) to user collection
    - [ ] ...

***

- [ ] **Delete books from user collection endpoint:** [DELETE /BookStore/v1/Books](https://demoqa.com/swagger/#/BookStore/BookStoreV1BooksPost)
    - [x] [+] Test book deletion from user collection success
    - [ ] [-] Test book deletion failure due to "User Id not correct!"
    - [ ] [-] Test book deletion failure due to "User not authorized!"
    - [ ] [+] Test repeated book deletion from user collection success
    - [ ] ...

***

- [ ] **Delete a book from user collection endpoint:** [DELETE /BookStore/v1/Book](https://demoqa.com/swagger/#/BookStore/BookStoreV1BookDelete)
    - [x] [+] Test book deletion from user collection success
    - [ ] [-] Test book deletion failure due to "User Id not correct!"
    - [ ] [-] Test book deletion failure due to "User not authorized!"
    - [x] [-] Test book deletion failure due to "ISBN supplied is not available in User's Collection!"
    - [ ] [+] Test repeated book deletion from user collection success
    - [ ] ...

***

- [ ] **Get book by ISBN endpoint:** [GET /BookStore/v1/Book?{ISBN}](https://demoqa.com/swagger/#/BookStore/BookStoreV1BookGet)
    - [x] [+] Test book retrieval success
    - [x] [-] Test book retrieval error, "ISBN supplied is not available in Books Collection!"
    - [ ] ...

***

- [ ] **Replace a book by ISBN endpoint:** [PUT /BookStore/v1/Books?{ISBN}](https://demoqa.com/swagger/#/BookStore/BookStoreV1BooksByISBNPut)
    - [x] [+] Test book replacement success
    - [x] [-] Test book replacement failure due to "ISBN supplied is not available in User\'s Collection!"
    - [ ] [-] Test book replacement failure due to "ISBN supplied is not available in Books Collection!"
    - [ ] ...
