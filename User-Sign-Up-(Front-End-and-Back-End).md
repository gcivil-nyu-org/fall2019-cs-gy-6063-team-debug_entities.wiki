The user signup page is a simple html form that takes in a user basic information fields such as their First Name, Last Name, Date of Birth, Gender, Email and Password. All the user input is then saved on a database which allows user to login using their username and password the next time.

The sign up page is rendered directly from the user model, keeping in line with DRY principles. The registration page also includes verification of user email, which is explained as a separate topic. 

The two additional checks 'is_verified' and 'is_loggedin' in the 'user' model keep a track if the user's email is verified and if the user is already logged in. Those two checks will be used during user login process and avoid unauthorized sign in attempts.

User Sign Up page will be remodeled to include the login and sign up on a single page.