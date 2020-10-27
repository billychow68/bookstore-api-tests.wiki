Welcome to the bookstore-api-tests wiki!

Reference: https://demoqa.com/swagger

***

- [ ] **Create user endpoint:** [Account/Account/v1/User](https://demoqa.com/swagger/#/Account/AccountV1UserPost)
    - [ ] {"userName": "", "password": ""}
    - [ ] {"userName": <VALID>, "password": ""}
    - [ ] {"userName": "", "password": <VALID>}
    - [ ] {}
    - [ ] {"userName": <VALID>}
    - [ ] {"password": <VALID>}
    - [ ] {"userName": <VALID>, "password": <VALID>}
    - [ ] {"userName": <VALID>, "password": <MISSING_DIGIT>}
    - [ ] {"userName": <VALID>, "password": <MISSING_UPPER_CASE_LETTER>}
    - [ ] {"userName": <VALID>, "password": <MISSING_LOWER_CASE_LETTER>}
    - [ ] {"userName": <VALID>, "password": <MISSING_SPEC_CHAR>}
    - [ ] {"userName": <VALID>, "password": <LESS_THAN_8_CHARS_LONG>}
    - [ ] {"userName": <VALID>, "password": <8_CHARS_LONG>}
    - [ ] {"userName": <VALID>, "password": <GREATER_THAN_8_CHARS_LONG>}
    * Note: No info on userName policy.
***
