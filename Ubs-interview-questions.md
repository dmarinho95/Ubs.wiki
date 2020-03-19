
Say there are 100 users for an Application and 3 groups
Groups: Admin, Vendor, User
Each user has a username and a password.
Each user can be part of one or more groups.
How and where would you store this data?

I would store this data in a database. My database will contain three tables, (users , groups, user_groups).
The user table will have columns id(Auto Increment,Unique,Primary Key)username [varchar 255 (sql datatype)] and password[varchar 255 (sql datatype)]. 
The user_group table will be used to connect many users to many roles . It will contain user user_id , and group_id.
The groups table contains id  and name. 
 
Eg:
John Doe -> Admin, Vendor
Jason Bowers -> User

*/

List all the components of a HTTP Request and Response ? 
Get (Getting something from server ) Post(Sending something to server) Put(Update something from server) Delete (Delete something from server)

The anatomy of an HTTP request consists of the request line , header , and body of the request.
The request line is the first line in the request message, it consists of three items a method (the method is  a one word command that tells the server what it should do with the resource, such as get, post ,put.) The path component is the url in which the method is acting on and the http version number .
The header consists of the timestamp , locale eg. en,us,fr, ng , authorization (such as api key). Header allows the server to understand the request.
The body of the request contains what you are trying to give to the server normally reserved for post put and patch.

Components of http response are the code (successful codes are in the 200 range and unsuccessful codes are in 400 if error is from client, if codes are from the server the codes are in 500 region) , header and the body. 
