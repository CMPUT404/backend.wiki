**Endpoints**  
**GET**  
/author/:uuid - gets the author's details.  
/author/:uuid/timeline - gets all recent posts by the author and their friends.  
/author/:uuid/profile - gets all recent posts by the author and the author details.
/author/:uuid/posts - gets the author's posts.  
/author/:uuid/friends - gets the author's friends.  
/author/:uuid/followers - gets the author's followers.   

**POST**  
/author/:uuid - potentially creates an author. This may change.  
/author/:uuid/posts - creates a new post for a given author.  
/author/:uuid/followers - follows a given author.  

**PUT**  
/author/:uuid  
No edits to posts or comments necessary.  