**Endpoints**  
**GET**  
/author/:uuid - gets an author's info.  
/author/timeline/:uuid - gets an author's timeline.  
/author/posts/:uuid - gets an author's posts.  
/author/friends/:uuid - gets and author's friends.  
/author/followers/:uuid - gets and author's followers.   

**POST**  
/author/:uuid - potentially creates an author. This will likely change.  
/author/posts/:uuid - creates a new post for a given author.  
/author/followers/:uuid - follows a given author.  

**PUT**  
/author/:uuid  
No edits to posts or comments necessary.  
