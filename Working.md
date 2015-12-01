# PepperMail

basically **PepperMail** consists of the following pages.
* Login Page
* Inbox


## Login Page

The login page comes with 2 features.
1. Registration Page
2. Login Page

### Registration Page
The registration page consists of all the user details to sign up for the **PepperMail**. It validates the username from the back-end database and shows an error if the _username_ is not found in the database, and redirects to the login page if the _username_ is present in the database.

### Login Page
The login page consists of username and password. It matches the _username_ and _password_ from the database and logs the user in if correct match is found.
____
____

## Inbox
The inbox contains all the features like
* Compose Mail
* Inbox
* Sent Mail

### Compose Mail
When you click on compose mail, a pop up will open and there will be **To field**, **subject field**, **Message field**. Also there is a **send** button. When you send a mail to someone, it will validate the to field i.e. checks whether the user exists in the database or not. If the user is present in the database, it will send an email to that person. Otherwise, it will ignore.

### Inbox
Inside inbox, all the emails that are present in the user's mail box can be seen.

### Sent Mail
Inside Sent Mail, all the emails the user has sent can be seen.