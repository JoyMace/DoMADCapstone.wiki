# Backend Resources
Here is all the information required to understand and interact with the backend.

## API

### How To Use

The following examples are for making GET and POST requests in react. Note that for the example of calling react REST function this is for calling it when a component mounts, but this is just one example of calling the custom REST functions.

**Calling react REST function**
```
  componentDidMount() {
    // Call our fetch function below once the component mounts
    this.getExample()
      .then(res => console.log(res))
      .catch(err => console.log(err));

    this.postExample()
      .then(res => console.log(res))
      .catch(err => console.log(err));
  }
```
**GET**
```
  getExample = async () => {

    const response = await fetch('/api/user/trip/all-trips');
    const data = await response.json();
    if (response.status !== 200) {
      throw Error(response.message)
    }
    
    return data;
  };
```
**POST**
```
  postExample = async () => {

    const reqBody = {
      "username": "JohnnyD",
      "firstName": "John",
      "lastName": "Doe",
      "email": "JohnnyD@me.com",
      "password": "Password",
      "verifyPassword": "Password",
      "country": "brazil",
      "city": "Rio De Janeiro"
    }
    
    const requestOptions = {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(reqBody)
    };

    const response = await fetch('/api/user/auth/signup', requestOptions);
    const data = await response.json();
    if (response.status !== 200) {
      throw Error(data.message)
    }

    return data;
  };
```
### Authentication
***

**login**: POST - `/api/user/auth/login` <br>
<u>input</u>
 - username: String
 - password: String

<u>result</u>
 - If successful it logs a user in and creates a passport session for them to keep them logged in
<br><br>

**check login**: GET - `/api/user/auth/check-login` <br>
<u>input</u>
 - none

<u>result</u>
 - will either return:
    - user is logged in (200)
    - there is no user session found (this will mean that the user is not logged in) (500)

**logout**: POST - `/api/user/auth/logout` <br>
<u>input</u>
 - none

<u>result</u>
 - logs user out of local session
 - will return with either 
    - success (200)
    - no user session found (500)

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
 - donations: DONATIONJSON[] // see bellow
 - notes: String
 - isPrivate: boolean
```
DONATIONJSON = {
  "itemName": "TEST",
  "category": "Health",
  "rating": 5,
  "suggestion": false,
  "organization": false
}
```
This can contain any information that a donation might have. see [donation model](https://github.com/JoyMace/DoMADCapstone/blob/master/code/models/donation.js)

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

### Country
***

<strong>insert country</strong>: POST - <code>/api/user/country-page/country/insert-country-info</code>

<ins>input</ins>

- name: String
- abbreviation: String
- generalInformation: Collection
- statistics: Collection
 
<ins>result</ins>

- on success, country data is inserted into the database that consists of:
    - name: newCountry.name 
    - abbreviation: newCountry.abbreviation
    - generalInformation: newCountry.generalInformation
    - statistics: newCountry.statistics

- on failure, 'Failed to add country'


<strong>get country</strong>: GET - <code>/api/user/country-page/country/get-country-info</code>

<ins>input</ins>

- countryName: String
 
<ins>result</ins>

- on success, gets country info from the database that consists of:
    - name: newCountry.name 
    - abbreviation: newCountry.abbreviation
    - generalInformation: newCountry.generalInformation
    - statistics: newCountry.statistics

- on failure, 'Could not find country'

<strong>get organizations</strong>: GET - <code>/api/country-page/country/get-organizations</code>

<ins>input</ins>

- name: String
 
<ins>example call</ins>

- /api/country-page/country/get-organizations?name=Germany

<ins>result</ins>

- on success, 'List of organizations returned successfully', and returns list of organizations pertaining to the specified country's organizationIDs (country is found with input variable 'name'):
    - organizations: [organization]

- on failure, either 'Could not find country' or 'Specified country has no organizations'

<strong>insert organizations</strong>: POST- <code>/api/country-page/country/insert-organizations</code>

<ins>General Information:</ins>
  - Loops through every country that was given and attempts to insert the organizationID associated with 'orgName'
  - Due to dealing with multiple database calls, the message back may be different from other APIs

<ins>Input</ins> (Can be array of JSON, but orgName is expected to be the same)

- orgName: String,
- countryName: String

<ins>Result</ins>

- Checks for:
  - If body is a list, gets multiple countries to insert organization to

- Failure, 3 Ways to fail:
1) Organization not found -> Status: 404, Message: 'Could not find specified organization'
2) Countries not found -> Status: 404, Message: 'Could not find specified countries'
3) Not all countries successfully updated -> Status: 500, Message: Dictionary of country names as keys and short messages describing if the corresponding country was successfully updated as values:
    - 'Success', or
    - 'Failed, Error saving updated country'

- On success,
    - Status: 200, Message: 'Successfully inserted organization to all specified countries'

<ins>Future work</ins>

- Allow for multiple countries and multiple organizations at the same time

<strong>remove organizations</strong>: POST- <code>/api/country-page/country/remove-organizations</code>

<ins>General Information:</ins>
  - Loops through every country that was given and attempts to remove the organizationID associated with 'orgName'
  - Due to dealing with multiple database calls, the message back may be different from other APIs

<ins>Input</ins> (Can be array of JSON, but orgName is expected to be the same)

- orgName: String,
- countryName: String

<ins>Result</ins>

- Checks for:
  - If body is a list, gets multiple countries to remove the organization from

- Failure, 3 Ways to fail:
1) Organization not found -> Status: 404, Message: 'Could not find specified organization'
2) Countries not found -> Status: 404, Message: 'Could not find specified countries'
3) Not all countries successfully updated -> Status: 500, Message: Dictionary of country names as keys and short messages describing if the corresponding country was successfully updated as values:
    - 'Success', or
    - 'Failed, Error saving updated country', or
    - 'Failed, No Organizations to remove'

- On success,
    - Status: 200, Message: 'Successfully remove organization from all specified countries'

<ins>Future work</ins>

- Allow for multiple countries and multiple organizations at the same time

**Other**
- [Email confirmation/Reset info](https://github.com/JoyMace/DoMADCapstone/wiki/Login-Email-Support)
- [Unit Tests](https://github.com/JoyMace/DoMADCapstone/wiki/Unit-Test)
- [Country Data](https://github.com/JoyMace/DoMADCapstone/wiki/Country-Data)