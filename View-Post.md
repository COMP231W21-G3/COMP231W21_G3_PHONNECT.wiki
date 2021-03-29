## Instructions and GUI
### Step 1: Click on the Profile Icon to move to Own Profile. Click on one of the posts displayed in your Profile
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616976966/Screenshot_2021-03-28_201406_a0y6t9.png)
### Step 2: The UI for viewing post is as followed
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616977377/Screenshot_2021-03-28_201406_wbhvdo.png)

## Architecture and Design
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616977768/Capture_olxenx.png)
#### 1.Get post
Retrieve a post under Posts schema with post id equals to the given id in the request parameters
#### 2.Display post in frontend
The post id is passed in upon click a post. That post id is sent along with the get request to get the post details