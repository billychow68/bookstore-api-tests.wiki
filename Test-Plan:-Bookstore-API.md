Welcome to the bookstore-api-tests wiki!

Reference: https://demoqa.com/swagger

***

- [ ] **Create user endpoint:** [POST /Account/v1/User](https://demoqa.com/swagger/#/Account/AccountV1UserPost)
    - [x] [+] Test user creation with valid payload (status_code: 201)
    - [x] [-] Test duplicate user creation ("User exists!")
    - [ ] [-] Test ? (status code: 406 Not Acceptable)
    - [x] [-] Test user creation with invalid payload: {"userName": "", "password": ""}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>, "password": ""}
    - [x] [-] Test user creation with invalid payload: {"userName": "", "password": <VALID>}
    - [x] [-] Test user creation with invalid payload: {}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>}
    - [x] [-] Test user creation with invalid payload: {"password": <VALID>}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>, "password": <VALID>}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>, "password": <MISSING_DIGIT>}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>, "password": <MISSING_UPPER_CASE_LETTER>}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>, "password": <MISSING_LOWER_CASE_LETTER>}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>, "password": <MISSING_SPEC_CHAR>}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>, "password": <LESS_THAN_8_CHARS_LONG>}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>, "password": <8_CHARS_LONG>}
    - [x] [-] Test user creation with invalid payload: {"userName": <VALID>, "password": <GREATER_THAN_8_CHARS_LONG>}

***

- [x] **Generate token endpoint:** [POST /Account/v1/GenerateToken](https://demoqa.com/swagger/#/Account/AccountV1GenerateTokenPost)
    - [x] Body: {"userName": "", "password": ""}
    - [x] Body: {"userName": <VALID>, "password": ""}
    - [x] Body: {"userName": "", "password": <VALID>}
    - [x] Body: {}
    - [x] Body: {"userName": <VALID>}
    - [x] Body: {"password": <VALID>}
    - [x] Body: {"userName": <VALID>, "password": <VALID>}
    - [x] Body: {"userName": <VALID>, "password": <MISSING_DIGIT>}
    - [x] Body: {"userName": <VALID>, "password": <MISSING_UPPER_CASE_LETTER>}
    - [x] Body: {"userName": <VALID>, "password": <MISSING_LOWER_CASE_LETTER>}
    - [x] Body: {"userName": <VALID>, "password": <MISSING_SPEC_CHAR>}
    - [x] Body: {"userName": <VALID>, "password": <LESS_THAN_8_CHARS_LONG>}
    - [x] Body: {"userName": <VALID>, "password": <8_CHARS_LONG>}
    - [x] Body: {"userName": <VALID>, "password": <GREATER_THAN_8_CHARS_LONG>}
    - [x] Response code: 400 error
    - [x] Generate multiple tokens for the same user
***

- [ ] **Authorized endpoint:** [POST /Account/v1/Authorized](https://demoqa.com/swagger/#/Account/AccountV1AuthorizedPost)
    - [ ] User is authorized (have generated the token)
    - [ ] User it not authorized (haven't generated the token)
    - [ ] Body: {"userName": "", "password": ""}
    - [ ] Body: {"userName": <VALID>, "password": ""}
    - [ ] Body: {"userName": "", "password": <VALID>}
    - [ ] Body: {}
    - [ ] Body: {"userName": <VALID>}
    - [ ] Body: {"password": <VALID>}
    - [ ] Body: {"userName": <VALID>, "password": <VALID>}
    - [ ] Body: {"userName": <VALID>, "password": <MISSING_DIGIT>}
    - [ ] Body: {"userName": <VALID>, "password": <MISSING_UPPER_CASE_LETTER>}
    - [ ] Body: {"userName": <VALID>, "password": <MISSING_LOWER_CASE_LETTER>}
    - [ ] Body: {"userName": <VALID>, "password": <MISSING_SPEC_CHAR>}
    - [ ] Body: {"userName": <VALID>, "password": <LESS_THAN_8_CHARS_LONG>}
    - [ ] Body: {"userName": <VALID>, "password": <8_CHARS_LONG>}
    - [ ] Body: {"userName": <VALID>, "password": <GREATER_THAN_8_CHARS_LONG>}
    - [ ] Response code: 200 success
    - [ ] Response code: 400 error
    - [ ] Response code: 404 error
    - [ ] Authorize a user that is already authorized
    - [ ] Authorize that doesn't exist
***

- [ ] **Get user endpoint:** [GET /Account/v1/User/{UUID}](https://demoqa.com/swagger/#/Account/AccountV1UserByUserIdGet)
    - [x] [+] Test getting user with valid input using basic auth
    - [ ] [+] Test getting user with valid input using token
    - [x] [-] Test _user not found_ using basic auth (invalid UUID, valid username/password)
    - [ ] [-] Test _user not found_ using token (invalid UUID, valid token)
    - [ ] [-] Test _user not authorized_ using basic auth (valid UUID, invalid username/password)
    - [ ] [-] Test _user not authorized_ using token (valid UUID, invalid token)
    - [ ] [-] 
    - [ ] ...
***

- [ ] **Delete user endpoint:** [DELETE /Account/v1/User/{UUID}](https://demoqa.com/swagger/#/Account/AccountV1UserByUserIdDelete)
    - [x] [+] Test deleting user with valid input using basic auth
    - [x] [+] Test deleting user with valid input using token
    - [x] [-] Test _User Id not correct!_ using basic auth (invalid UUID, valid username/password)
    - [ ] [-] Test _User Id not correct!_ using token (invalid UUID, valid token)
    - [ ] [-] Test _user not authorized_ using basic auth (valid UUID, invalid username/password)
    - [ ] [-] Test _user not authorized_ using token (valid UUID, invalid token)
    - [ ] [-] 
    - [ ] ...
***