## Instructions and GUI

### Step 1: Go to Feed and click on Username in other users' post
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616975332/Screenshot_2021-03-28_194841_ox27g6.png)
### Step 2: Others' Profile is displayed accordingly as followed
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616971694/othersprofile_mixynp.png)

## Architecture and Design
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616975677/Capture_qzyx22.png)
#### 1.Find user and their post
Retrieve user from Users schema with username equals to the specified username. Retrieve all posts from Posts schema with createdBy attribute equals to the id of that user.
#### 2.Pass username in frontend
Username is passed as a parameter when clicking on username. A get request will be called with that username to retrieve the user information and their posts. Those make up the user profile