## [Sign Up](https://github.com/SeregaKuznetsov/RoomServiceOnDemand/blob/master/docs/Uses%20Cases.md#sign-up) process
1. Go to service [website](https://whispering-scrubland-01815.herokuapp.com/signUp)
2. Click on "Sign Up" in the right top corner
3. Enter all required data:
* email in correct format
* your name
* phone number in international format starting with "+"
* password that contains at least one digit and 8 symbols length
4. Press "Sign Up" button
5. User was successfully registered and redirected to login page

***
Alternative flows:
1. If at least one of the fields in the form is incorrect, the user will get a message of what was exactly was incorrect. (f.e. "Password length should be at least 8 symbols!" or "Phone number should be in correct international format, starting with '+' !")
2. If user with entered email is already exists in system, the user will get a message about it: "User with provided login already exists!"
***

## [Sign In](https://github.com/SeregaKuznetsov/RoomServiceOnDemand/blob/master/docs/Uses%20Cases.md#sign-in)
1. Go to service [website](https://whispering-scrubland-01815.herokuapp.com/signUp) (or if you are already on page SignUp click on "Login" in right top corner)
2. Enter all required data: email and password
3. User was successfully logged in and redirected to user web-panel

***
Alternative flow: If at least one of the fields in the form is incorrect, the user will get a message "User not found!"
***

## [Create request](https://github.com/SeregaKuznetsov/RoomServiceOnDemand/blob/master/docs/Uses%20Cases.md#request-for-cleaning-creation)
1. Sign in with already registered account
2. Press "Create new" button
3. In appeared pop-up window in the right side enter following data:
* room number (only digits)
* date (click on calendar, select date or enter manually)
* time (click on calendar, click on clock icon and choose time or enter manually)
4. Press "Create" button
5. Request with the specified date, time and room number was successfully created in system
6. Message about request was sent to administrator's gmail account 
(log: `roomserviceondemand@gmail.com` pas: `Qazxswedc!`  )
***
Alternative flow: If the user has specified the time NOT in the range from 10 am to 6 pm, the request will be not created and the user will get a message "Error: Time bounds for requests should be between 10:00 and 18:00"
***

