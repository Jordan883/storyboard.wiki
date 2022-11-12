* Articles
  * Content: string
  * Comments: [Comment]
  * Poster: id<User>
  * Time: time
  * Content_Rating: [float]
  * Access: int
* Family
  * Parent: [id<User>]
  * Children: [id<User>]
  * Article Write History: [[id<User>, id<Article>]]
  * Article View History: [[id<User>, id<Article>]]
  * Comment History: [[id<User>, id<Comment>]]
* User
  * Type: Child/Parent
  * Email: string
  * Name: string
  * Username: string
  * Password: string
  * Family: id
  * Content_Restrict: [float]
    * Only for Child-type users.
* Comment
  * Article: id<Article>
  * Content: string
  * Poster: User
  * Time: time

# Possible Alternate User-Only Structure
* User
  * Type: Child/Parent
  * Parent: User
    * Only for Child-type users. 
  * Children: [User]
    * Only for Parent-type users. 
  * Email: string
  * Username: string
  * Password: string
  * Content_Restrict: [float]
    * Only for Child-type users.
  * Article Write History: [id<Article>]
  * Article View History: [id<Article>]
  * Comment History: [id<Comment>]