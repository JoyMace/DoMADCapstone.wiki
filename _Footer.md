<strong>forgot</strong>: POST - <code>/api/user/forgot</code>

<ins>input</ins>

- email: text
 
<ins>result</ins>

- on success, email with password reset link token will be sent to user

- on failure, 'No account with that email address exists.'


<strong>token</strong>: POST - <code>/api/user/:token</code>

<ins>input</ins>

- password: text
- confirm: text
 
<ins>result</ins>

- on success, password will be reset and redirects to login page

- on failure, 'Password reset token is invalid or has expired'


