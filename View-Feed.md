## Instructions and GUI
### Step 1: Click on either the home icon or world icon to view Feed
![image](https://user-images.githubusercontent.com/25669449/112736461-4476ce80-8f29-11eb-9478-62ee44f172ef.png)
  - Home icon brings you to a page that shows posts from users that you follow
  - World icon brings you to a page that shows posts from everybody

### Step 2: The Feed UI is populated with posts as followed
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616980626/Capture_h60t5w.png)

### Step 3: To load more posts on the Feed, scroll down to the page bottom and click "Load More" button
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616980697/Capture_lz8u3w.png)

## Architecture and Design
![](https://res.cloudinary.com/phongcloudinary/image/upload/v1616987292/Capture_r5spud.png)
#### 1.Get posts of all following user
Posts are retrieved from Posts schema with an attribute of postedBy that is included in current user's followings.
#### 2.Get posts of all users
All posts are retrieved from Posts schema
#### 3.Display posts on Feed Screen
Posts are displayed with a skip of 4, which means only 4 posts will be displayed when making the request to get posts