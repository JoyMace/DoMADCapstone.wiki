# Backend Resources
Here is all the information required to understand and interact with the backend components.

## API
To use an internal API you will make REST requests to `/api/[category]/[request]`.
The input for each API will give the HTML input name and type.

### <u>User</u>

**login**: POST - `/api/user/login` <br>
<u>input</u>
 - username: text
 - password: text (password)

<u>result</u>
 - on success, it redirects to `/success` and creates local session for user
 - on failure, it redirects to `/failure`
<br><br>


**signup**: POST - `/api/user/signup` <br>
<u>input</u>
 - username: text
 - firstName: text
 - lastName: text
 - email: text
 - password: text (password)
 - verifyPassword: text (password)

<u>result</u>
 - checks for:
   - all required fields
   - password and verifyPassword are the same
   - password requirements met
     - contains lowercase and uppercase letters
     - is at least 8 characters long
   - if user doesn't already exist with given username or email
 - if all above pass, creates new user un database
<br><br>


**logout**: POST - `/api/user/logout` <br>
<u>input</u>
 - none

<u>result</u>
 - logs user out of local session

**notes**
- [Email confirmation/Reset info](https://github.com/JoyMace/DoMADCapstone/wiki/Login-Email-Support)

## Testing

For testing the backend we are using the following frameworks:

**[Mocha](https://mochajs.org/)**: This is the underlying framework being used to structure and run unit-tests

**[Chai](https://www.chaijs.com/)**: Chai is a BDD / TDD assertion library for Nodejs

**[Supertest](https://github.com/visionmedia/supertest)**: HTTP requests and assertions for testing api calls

**[Sinon](https://sinonjs.org/)**: Standalone test spies, stubs and mocks for JavaScript.
