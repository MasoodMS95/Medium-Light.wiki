# User Stories

## Feature: User

### User Registration:

1. As a new user, I want to be able to register for an account with a valid email address and password.
2. Once confirmed, I should be able to log in with my registered credentials.

### Profile Management:

1. As a registered user, I want to customize my profile by adding a profile picture and a brief bio.
2. I should have the option to edit my profile details, including my picture and bio, at any time.

## Feature: Posts

### Creating a New Post:
*  As a registered user, I want to create a new post by providing a title and content.
   * When I'm logged in as a user on any page, I want to be able to click a button and post a new article:
      * I want to be able to write the title and content for the post, and have it generated when I hit submit
         * So that I can share my articles/writing with the community.

### Editing a Post:
* As a registered user, I want to edit a post by providing a title and content.
   * When I'm logged in as a user on the <code>/article/:id</code> page:
        * I want to be able to write the title and content for the post I want to edit, and have it update when I hit submit.
           * So that I can share my updated articles/writing with the community.

### Deleting a Post:
* As a registered user, I want to delete a post by navigating to its page and clicking delete.
   * When I'm logged in as a user on the <code>/article/:id</code> page:
        * I want to be able to press a red delete button to delete the article.
           * So that I can stop sharing my articles/writing with the community.

## Feature: Comments
### Creating a New Comment:
*  As a registered user, I want to create a new comment to a post.
   * When I'm logged in as a user on the <code>/article/:id</code> page:
      * I want to be able to write a new comment for an article and for it to appear when I press submit
         * So that I can share my thoughts on an article with the community.

### Editing a Comment:
* As a registered user, I want to edit a comment I have previously submitted.
   * When I'm logged in as a user on the <code>/comment/:id</code> page:
        * I want to be able to click on the comment I want to edit, and have it update when I hit submit.
           * So that I can share my updated thoughts on an article with the community.

### Deleting a Comment:
* As a registered user, I want to delete a comment by navigating to its associated article.
   * When I'm logged in as a user on the <code>/article/:id</code> page:
        * I want to be able to press a red delete button under my comment to delete the article.
           * So that I can stop sharing my articles/writing with the community.

## Future Features:

### Followers
1. As a logged-in user, I want to be able to follow users.
2. I want to be able to see posts related to who I follow.
3. I want to be able to unfollow users.

### Voting
1. As a logged-in user, I want to be able to upvote/downvote posts I like/dislike.
2. I want to be able to upvote/downvote comments I like/dislike.

## Bonus Features:

### AWS
1. As a logged-in user, I want to be able to upload an image directly instead of linking an image. 
2. As a logged-in user, I want to see my uploaded image persist on my account.

### Search
1. As a logged-in user, I want to be able to search for articles by name.
2. As a logged-in user, I want to be able to filter articles by topics.
