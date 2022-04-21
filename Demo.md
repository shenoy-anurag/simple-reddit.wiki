# Sprint 1

## Sprint 1 Back-end Demo
The demo video for the back-end can be found here: [Backend Demo](https://drive.google.com/file/d/1lOtJu3LItfgb6REQZAWKcP5RrU8jvT0-/view?usp=sharing)

We cover three APIs in the video:
- signup
- login
- check-username

Take a look at the [API Reference](https://github.com/shenoy-anurag/simple-reddit/wiki/API-Reference) to know more about the APIs.

The API Overview is covered [here](https://github.com/shenoy-anurag/simple-reddit/wiki/API-Overview).

If you want to try it out in your local, the setup instructions can be found [here](https://github.com/shenoy-anurag/simple-reddit/wiki/Setting-Up-Back-end).

## Sprint 1 Front-end Demo
The demo video for the front-end can be found here: [Frontend Demo](https://drive.google.com/file/d/1svFoIKg8okls_Xlgh6VWYPFFX9jlco2a/view?usp=sharing)

We cover 6 functionalities in the video:
- Navbar
- Home page
- Login
- Signup
- Posts
- Subreddits
- User Profile

# Sprint 2

## Sprint 2 Back-end Demo
The demo video for the back-end can be found here: [Backend Demo](https://drive.google.com/file/d/1eXH7SheuWwSaLg-Q1mmAUs7l9f5ipfCA/view?usp=sharing)

We cover the following APIs in the video:
- Create Community
- Get Community Details
- Edit Community Details
- Delete Community Details
- Create Post
- Get Post
- Get All Posts
- Edit Post
- Delete Post
- Create Profile
- Get Profile Details
- Signup
- Login
- Check-Username

Other features:
- Added testing and unit-testing (using testing, testify, and net/http packages)
- Testing: User module (Signup, Login), Posts (Create, Delete, Edit, Get)

Bugs:
- Signup allows duplicate users
- Community creation allows duplicates

#### Testing
![Tests Screenshot](https://bnz05pap002files.storage.live.com/y4mbLsGPXWcP2U8IbWOt-xehGIVgu1sBRe62niKZcDoypc2Evle-m7ZQcT9ay4vOcKhRynf7qNNM5A0K_js2GKST85hn1zfK6aRpPGHZFodRanahPmR464B-r8bIu9CHZOGIcKLfbFnq5g7sv3gOZTa3_OgFMWsXkbYY7QNx5bvBJf_o5YRWMHeluJAMQb62CQv?width=2240&height=1382&cropmode=none)

## Sprint 2 Frontend Testing using Cypress
The test can be viewed [here](https://drive.google.com/file/d/16yHyO7vL0mWQ0T81pTiDotTDZmmMSJiQ/view?usp=sharing)

New Features
- Dynamic Form Validation
- Create communities
- View Communities
- Delete Communities
- Create Posts
- View Posts
- Delete Posts
- Backend integrated with Frontend
- Unit testing
- Cypress Testing

This video covers:
- Navigation Menu Routing
- Proper New User SignUp
- Proper User Login
- Proper User Logout

# Sprint 3

## Sprint 3 Back-end Demo
The demo video for the back-end can be found here:  [here](https://drive.google.com/file/d/1D8096wCBtAdYmNt3IhpkjkEYbiOqUnV0/view?usp=sharing)

We cover the following APIs in the video:
##### Comments
- Create Comment
- Get Comments for Post
- Vote Comment Up/Down
- Delete Comment

##### Communities
- Get All Communities

##### Feed
- Feed/Homepage Latest
- Feed/Homepage Hot

#### Bugs:
- Voting on Comments doesn't change score #202
- Feed API allows 0 posts on a page, and negative pages are allowed #156

#### Go Tests:
- Create Post
- Get Post

## Sprint 3 Frontend Demo
The demo video for the frontend can be found here: [here](https://drive.google.com/file/d/1rCyusi0c1ifSggTy2rOT8Nuno0RSXOPN/view?usp=sharing)

We cover the following in the video:

- View, Create, Delete Posts
- Post connected with Database
- View, Create, Delete Communities
- Communities connected with Database
- Posts are now connected with attached Communities
- User logged in session management
- Users can view up-to-date communities
- User can now create a new post with the community
- Snackbar notifications for every action
- Delete User
- Visual UI update, Colors

# Sprint 4

## Sprint 4 Back-end Demo
https://user-images.githubusercontent.com/19914954/164345268-cbf9c181-1c5f-47f8-8940-ffdb18aefb9d.mp4

We cover the following APIs in the video:
##### Saved Items
- Save a comment
- Save a post
- Get saved posts
- Get saved comments

##### Communities
- Get subscribers
- Update subscribers

##### Users
- Get Subscriptions
- Update Subscriptions

#### Bugs:
- request body validation error for getting communities #292
- Update Subscription isn't reflecting the updated community subscribers #288
- security risk, the saved Posts APIs are returning DBModels #340
- Saved Comments API are returning DB Models, security risk #341
- No limit on number of votes on a Post by a single User #346
- Only user who created post could vote on it #352

#### Go Tests:
- Saved Posts
- Saved Comments
- Community Subscribers
- Profile Subscriptions

## Sprint 4 Frontend Demo

### Tasks
User Stories for Frontend
- View Posts
- Edit Posts
- Rate Posts
- Save Posts
- Add Comments
- Delete Comments
- Users can subscribe to a community
- Users can now only create a post or community only while logged in
- Dynamic pages for each post and each community
- Support
- Terms and Conditions
- Privacy Policy
- Content Policy
- Mod Policy

### Testing
- Updated Cypress testing for new system changes

https://user-images.githubusercontent.com/34638485/164417641-874e2a2b-11a7-4438-a956-ce75595941c6.mp4



# Overall

Take a look at the [API Reference](https://github.com/shenoy-anurag/simple-reddit/wiki/API-Reference) to know more about the APIs.

The API Overview is covered [here](https://github.com/shenoy-anurag/simple-reddit/wiki/API-Overview).
We have added different common error types to API Overview.

If you want to try it out in your local, the setup instructions for the backend can be found [here](https://github.com/shenoy-anurag/simple-reddit/wiki/Setting-Up-Back-end).
Details on how to set up the front can be found [here](https://github.com/shenoy-anurag/simple-reddit/wiki/Setup:-Front-end).