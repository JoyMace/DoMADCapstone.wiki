# Backend Resources
Here is all the information required to understand and interact with the backend components.

## API
To use an internal API you will make REST requests to `/api/[category]/[request]`.
The input for each API will give the HTML input name and type. For specific information about return status code and message see: `/code/config/resCode.js`

### Authentication
***

**login**: POST - `/api/user/auth/login` <br>
<u>input</u>
 - username: String
 - password: String

<u>result</u>
 - If successful it logs a user in and creates a passport session for them to keep them logged in
<br><br>

**logout**: POST - `/api/user/auth/logout` <br>
<u>input</u>
 - none

<u>result</u>
 - logs user out of local session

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

### Profile
***

<strong>profile</strong>: GET - <code>/api/user/profile</code>

<ins>input</ins>

- req.body: UserID
 
<ins>result</ins>

- on success, User profile data is retrieved from the database that consists of:
    - firstName: user.firstName 
    - lastName: user.lastName
    - signupDate: user.signupDate 
    - locationID: user.locationID
    - tripsCount: tripsCount
    - donationsCount: donationsCount

- on failure, 'Could not find user profile'

### Trip
***

**all trips**: GET - `/api/user/trip/all-trips` <br>
<u>input</u>
 - onlyPublic: boolean ( optional )
 - limit: Int ( optional default=50 )
 - offset: Int ( optional default=0 )

<u>result</u>
 - returns all trips in database
    - If specified will return only public trips

**delete trip**: POST - `/api/user/trip/delete` <br>
<u>input</u>
 - tripID: String

<u>result</u>
 - deletes the given trip from database

**report trip**: POST - `/api/user/trip/report` <br>
<u>input</u>
 - userID: String
 - tripDate: Date
 - country: String
 - city: String
 - donations: String[] // These will probably be changed to fix the front end
 - ratings: Number[] // ^^^^^^
 - notes: String
 - isPrivate: boolean

<u>result</u>
 - checks if location exists, if not creates new location (TODO)
 - creates entries for each new donation (TODO)
 - saves new trip

**toggle privacy**: POST - `/api/user/trip/toggle-privacy` <br>
<u>input</u>
 - tripID: String

<u>result</u>
 - finds given trip and toggles the privacy setting
<br><br>

**user trips**: GET - `/api/user/trip/user-trips` <br>
<u>input</u>
 - userID: String ( optional if user is logged in with passport session )
 - onlyPublic: boolean ( optional )
 - limit: Int ( optional default=50 )
 - offset: Int ( optional default=0 )

<u>result</u>
 - returns the trips of a given user
    - If specified will return only public trips
<br><br>

**notes**
- [Email confirmation/Reset info](https://github.com/JoyMace/DoMADCapstone/wiki/Login-Email-Support)
- [Unit Tests](https://github.com/JoyMace/DoMADCapstone/wiki/Unit-Test)