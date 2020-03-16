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

