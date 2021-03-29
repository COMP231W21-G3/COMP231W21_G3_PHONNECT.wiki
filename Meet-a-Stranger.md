This page provides documentation for Meet a Stranger.

## Overview
* Phonnect's Meet A Stranger allows user to match with other users on the system
* The matching algorithm is based on the user's selection of hobbies

## Instructions and GUI

### Step 1: Click on Chatroom icon on the Navbar. Select the Meet A Stranger button located on the top of the page
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616919454/step1_ckdux1.png)

### Step 2: Select at least one hobby from the list of predefined hobbies. Once selection is finished, click on "Update Hobbies & Find Match" button
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616919532/step2_adafgy.png)

### Step 3: A list of all possible matches is displayed, sorted by most to least hobbies in common. Click "Match" on the user you would like to connnect with
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616919644/step3_ejdxyc.png)

### Step 4: Upon matching, a chatroom will be created between you and the matched user. You can use this chatroom to send chats and video call
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616919742/step4_yhbkxw.png)

## Limitations
For the current iteration, the user will continue seeing the "strangers" they already matched with in the match selection list. These matched users should ideally be stored in backend database. 

## Architecture and Design
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616976470/Capture_ja9wvy.png)

#### 1.Update User Hobbies
After hobbies input are selected, the hobbies attribute of currently logged in user will be updated in the database under Users schema
#### 2.Find Matching User
All users are sorted by most hobbies in common with currently logged in user. Users with no hobby in common are not included
#### 3.Create chatroom with Matched User 
Create a live chatroom with participants consisting of currently logged in user and the user matched. This chatroom is saved in the database under Chatrooms schema
#### 4.Send updated hobbies and get matches in front end
Hobbies array are sent to the backend route after user has selected at least one hobby. A get request will retrieve the matches passed back from the backend route