BackEnd Flask API Routes

For more detailed information [BackEndAPI_Dcoumentation](https://github.com/ManniMelgoza/TumblrYMTJ/blob/main/Documentation/2.BackendAPIRoutes.md)

## 👤 Users

Sign-up a user
> POST: /api/users/

Log-in a user
> POST: /api/session/

Logout
> DELETE: /api/session/
***

## ✉️ POST

Get all posts
> GET: /blog/username

Edit Post from an id
> POST: /blog/username/:id

Create a post
> POST: /blog/username/new_post

Delete post by id
> DELETE: /blog/username/:id

***

## 🤝 Follows 

Who the users is following
> GET: /blog/follows

Follow a user 
> POST: /blog/:postId

Unfollow a user 
> DELETE: /blog/:postId

 ***

## ❤️ Likes

Get all Liked posts
> GET: /blog/likes

Like a post
> POST: /blog/:postId/like

Delete like post 
> DELETE: /blog/:postId/like

 ***

## 💬 Comments

Get all comments
> GET: /blog/comments

Edit comment
> POST: /blog/:postId:/commentsId

Delete comments  
> DELETE: /blog/:postId:/commentsId

