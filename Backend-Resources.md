# Backend Resources
Here is all the information required to understand and interact with the backend components.

## API
To use an internal API you will make REST requests to `/api/[category]/[request]`.
The input for each API will give the HTML input name and type. For specific information about return status code and message see: `/code/config/resCode.js`

### <u>User</u>

**login**: POST - `/api/user/auth/login` <br>
<u>input</u>
 - username: text
 - password: text (password)

<u>result</u>
 - If successful it logs a user in and creates a passport session for them to keep them logged in
<br><br>


**signup**: POST - `/api/user/auth/signup` <br>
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


**logout**: POST - `/api/user/auth/logout` <br>
<u>input</u>
 - none

<u>result</u>
 - logs user out of local session

**notes**
- [Email confirmation/Reset info](https://github.com/JoyMace/DoMADCapstone/wiki/Login-Email-Support)
- [Unit Tests](https://github.com/JoyMace/DoMADCapstone/wiki/Unit-Test)