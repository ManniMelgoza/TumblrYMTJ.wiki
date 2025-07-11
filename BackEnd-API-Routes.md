BackEnd Flask API Routes

For more detailed information [BackEndAPI_Dcoumentation](https://github.com/ManniMelgoza/TumblrYMTJ/blob/main/Documentation/2.BackendAPIRoutes.md)

## 👤 Users

Sign-up a user
> POST: /singup

Log-in a user
> POST: /login

Logout
> DELETE: /logout
***

## ✉️ POST

Get all posts
> GET: /

Edit Post from an id
> POST: /username/:post_id

Create a post
> POST: /username/new_post

Delete post by id
> DELETE: /username/:post_id

***

## 🤝 Follows 

Who the users is following
> GET: /follows

Follow a user 
> POST: /:user_id

Unfollow a user 
> DELETE: /:user_id

 ***

## ❤️ Likes

Get all Liked posts
> GET: /likes

Like a post
> POST: /:postId

Delete like post 
> DELETE: :postId

 ***

## 💬 Comments

Get all comments
> GET: /blog/comments

Edit comment
> POST: /blog/:postId:/commentsId

Delete comments  
> DELETE: /blog/:postId:/commentsId

