This page provides documentation regarding viewing own profile.

## Instructions and GUI
### Step 1: Click on the View Own Profile Icon on the navigation bar
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616973940/Screenshot_2021-03-28_192530_fihn4m.png)
### Step 2: The UI for Own Profile is as followed
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616971646/ownprofile_i5gocb.png)

## Architecture and Design
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616976054/Capture_jk1fzb.png)
#### 1. Get posts by current user
Retrieve posts under Posts schema with postedBy attribute equals to the id of currently logged in user
#### 2. Save currently logged in user information in User Context
User information is saved under local storage upon login. Set that user information in a User Context and dispatch it using a reducer
#### 3. Retrieve user information and posts
User information is retrieved from User Context and their posts are retrieved from get request in the front end
