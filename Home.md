Welcome to the Assignment2---MobileApp wiki!

### Abstract:

The project involves the development of both front and back end of a mobile application. The application is a messaging app utilizing the power of beacons. The app allows the user to send and receive messages when they are in proximity of a beacon. The user can see messages in his inbox sorted on the basis of proximity with different beacons and then on the basis of message sent date and time. The user can view messages sent by other users when he is in the same region from where the message was sent. Also, he can reply to the received messages. 

### Introduction: 
Develop a messaging application based on beacons. User can send and receive messages through the application. Users can view messages send by other users to him in his inbox.User can unlock the received messages only he is the proximity of a particular beacon for 10 seconds.The front end has been developed in android and the back end has been developed using Node JS and Mongo DB.The back end API have been deployed on amazon EC2.

### Description of Features:
### Sign In: 
 1) User should enter username and password.
 2) User should click on login button.
 3) If username and password are invalid error message will be displayed.
 4) On successful login user will be redirected to inbox page.

### Sign Up:
 1) The user should enter first name, last name, username, password, and confirm password.
 2) The user should click on sign up button.
 3) If username is not available error message will be displayed.
 4) If password and confirm password do not match error message will be displayed.
 5) On successful sign up user will be redirected to inbox page.

### Inbox: 
 1) All the messages will be listed.
 2) If user does not have any message an alert will be displayed saying no messages available.
 3) User can read an unlocked message.
 4) To unlock a new message user should be present in the proximity of a beacon for more than 10 seconds.
 5) User can compose a message by clicking on compose button.

### Read message:
 1) User can read an unlocked message.
 2) User can reply to the message.
 3) User can delete the message.

### Compose message:
###  A) Replying to message:
      1) "To" will be auto populated and user cannot edit it.
      2) "Region" will be auto populated and user cannot edit it.
      3) User can enter the content of the message and click on send button.
      4) Confirmation message will be displayed "Message sent successfully" or "Message sending failed".
      5) User will be redirected to inbox page.
  
### B) Composing new message:
      1) User can select the recipient by clicking on contact icon.
      2) User can select the region by clicking on location icon.
      3) User can enter the content of the message and click on send button.
      4) Confirmation message will be displayed "Message sent successfully" or "Message sending failed".
      5) User will be redirected to inbox page.

### Server End:

 API: The APIs are developed using Node JS.
 Database: The database is developed using MongoDB

### DB schema: 

 Following is the db schema:

 Collection name: 'region'
 Columns: 
 Majorminor - type:String,required:true
 Category - type:String,unique:true,required:true

        2. Collection name:'users'
 	Columns:
 Name - type:String,required:true
 emailID - type:String,unique:true,required:true
 password- type:String,required:true
       3. Collection name: 'messages'
 	Columns:
 Sender - type:String
 Receiver -  type:String
 Date - type:Date
 isRead - {type:Boolean
 isLocked - type:Boolean
 Msg - type:String
 Region - type:String
 Majorminor - type:String


### API Description: 

 We created the following services. 

###  sendMsg: this API passes the major, minor, sender ID, receiver ID, and message to the server. Its used to post a message.
### ### getAllMsgs: This API is called to retrieve all messages for the user.
### ### /getAllRegions/token/emailID: This API is called to retrieve all regions in proximity to the user.
### ### getAllUsers/token/emailID: This API is called to retrieve the list of all user while the user is composing a message.
### ### /getMessages/receiver/token: This API is called to retrieve the list of all messages for the logged in user.
### ### /updateMsgs/receiver/majorminor/token: This API is called to update the status of a message as unlocked.
### ### /updateMsgRead/msgid/token/emailID: This API is called to update the status of a message as read.
### ### /deleteMsg/msgid/token/emailID: This API is called to delete a message.

### Front End:
### 1) Front end is developed in android.
### 2) The user can sign-in and register/sign up.
### 3) Once the user is signed in he/she can view the messages that have been posted by other users from different regions.
### 4) The user can reply to those messages or create a new message and post it for any region.
### 5) The user can also delete unnecessary messages.
### 6) Once the user stays in a region for more than 10 seconds all the messages for that region are unlocked.

### Tasks Completed:
### 1) User Sign Up and login.
### 2) Loading and parsing messages(Inbox Activity).
### 3) Read message activity.
### 4) Compose message activity.
### 5) EC2 deployment.
### 6) JWT token authentication.


### Youtube:https://www.youtube.com/watch?v=idXRhM1NBj8&feature=youtu.be