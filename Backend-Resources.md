# Backend Resources
Here is all the information required to understand and interact with the backend components.

## API
To use an internal API you will make REST requests to `/api/[category]/[request]`.
The input for each API will give the HTML input name and type. For specific information about return status code and message see: `/code/config/resCode.js`

### <u>User</u>

**login**: POST - `/api/user/auth/login` <br>
<u>input</u>
 - username: String
 - password: String

<u>result</u>
 - If successful it logs a user in and creates a passport session for them to keep them logged in
<br><br>


**signup**: POST - `/api/user/auth/signup` <br>
<u>input</u>
 - username: String
 - firstName: String
 - lastName: String
 - email: String
 - password: String
 - verifyPassword: String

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

### <u>Trip</u>

**report trip**: POST - `/api/user/trip/report` <br>
<u>input</u>
 - userID: String
 - tripDate: Date
 - tripLoc: String
 - donations: String[]
 - ratings: Number[]
 - notes: String
 - isPrivate: boolean

<u>result</u>
 - checks if location exists, if not creates new location
 - creates donations for each new donation
 - saves new trip
 - locates user and saves this their list of tripIDs
<br><br>

**toggle privacy**: POST - `/api/user/trip/toggle-privacy` <br>
<u>input</u>
 - tripID: String

<u>result</u>
 - finds given trip and toggles the privacy setting
<br><br>

**delete trip**: POST - `/api/user/trip/delete` <br>
<u>input</u>
 - tripID: String

<u>result</u>
 - deletes the given trip from database
<br><br>

**user trips**: POST - `/api/user/trip/user-trips` <br>
<u>input</u>
 - userID: String

<u>result</u>
 - returns the trips of a given user
<br><br>

**all trips**: POST - `/api/user/trip/all-trips` <br>
<u>input</u>

<u>result</u>
 - returns all trips in database
<br><br>

**notes**
- [Email confirmation/Reset info](https://github.com/JoyMace/DoMADCapstone/wiki/Login-Email-Support)
- [Unit Tests](https://github.com/JoyMace/DoMADCapstone/wiki/Unit-Test)