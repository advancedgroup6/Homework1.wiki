# Report
# Homework 1
# Group 6
# (Rumit Singh Tuteja, Swati Jha, Sakshi Shrivastava)

### Description:

### The project involves development of both front and back end of a mobile application. The application is a messaging app utilizing the power of beacons. The app allows the user to send and receive messages when they are in proximity of a beacon. The user can see messages in his inbox sorted on the basis of proximity with different beacons and then on the basis of message sent date and time. The user can view messages sent by other users when he is in the same region from where the message was sent. Also, he can reply to the received messages. 

### Server End:

### API: The APIs are developed using Node JS.
### Database: The database is developed using MongoDB

### DB schema: 

### Following is the db schema:

### Collection name: 'region'
### Columns: 
### Majorminor - type:String,required:true
### Category - type:String,unique:true,required:true

###        2. Collection name:'users'
### 	Columns:
### Name - type:String,required:true
### emailID - type:String,unique:true,required:true
### password- type:String,required:true
###       3. Collection name: 'messages'
### 	Columns:
### Sender - type:String
### Receiver -  type:String
### Date - type:Date
### isRead - {type:Boolean
### isLocked - type:Boolean
### Msg - type:String
### Region - type:String
### Majorminor - type:String


### API Description: 

### We created the following services. 

### sendMsg: this API passes the major, minor, sender ID, receiver ID, and message to the server. Its used to post a message.
### getAllMsgs: This API is called to retrieve all messages for the user.
### getAllRegions: This API is called to retrieve all regions in proximity to the user.
### getAllRegions: This API is called to retrieve all regions in proximity to the user.
### getAllUsers: This API is called to retrieve the list of all user while the user is composing a message.
### /getMessages/:receiverID: This API is called to retrieve the list of all messages for the logged in user.
### /updateMsgLock/:msgid: This API is called to update the status of a message as unlocked.
### updateMsgRead/:msgid: This API is called to update the status of a message as read.
### deleteMsg/:msgid: This API is called to delete a message.