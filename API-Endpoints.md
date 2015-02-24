**Endpoints**  
**GET**  
/author/:uuid - gets an author's details.  
/author/:uuid/timeline - gets all recent posts by the author and their friends.  
/author/:uuid/profile - gets all recent posts by the author and the author details.
/author/:uuid/posts - gets an author's posts.  
/author/:uuid/friends - gets and author's friends.  
/author/:uuid/followers - gets and author's followers.   

**POST**  
/author/:uuid - potentially creates an author. This may change.  
/author/:uuid/posts - creates a new post for a given author.  
/author/:uuid/followers - follows a given author.  

**PUT**  
/author/:uuid  
No edits to posts or comments necessary.  