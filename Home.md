Welcome to the Backend wiki!  
  
//we need a template and see what we need to document
# API documentation
### Login:
0. URI: /demo  
//should use POST
1. Method: GET  
2. Headers:  
Authorization: Basic \<base64cred\>   
3. Body:  
<empty>  
4. Response Header:  
Set-Cookie: JSESSIONID=\<token\>;  
5. Response Body:  
//Should return only json   
string or json  
6. Status code:   
200 OK    
401 unauthorized    
404 user unauthenticated    

#####Sample call:  
1. URL:  
http://localhost:8080/demo    
2. HEADERS:  
Authorization: Basic YWRtaW46YWRtaW4=   

#####Sample result:  
1. Body: Welcome admin    
2. Headers:  
X-Content-Type-Options: nosniff    
X-XSS-Protection: 1; mode=block    
Pragma: no-cache    
X-Frame-Options: DENY   
Cache-Control: no-store, must-revalidate, no-cache, max-age=0  
Date: Wed, 26 Oct 2016 11:29:46 GMT  
Set-Cookie: **JSESSIONID=F013E67BC630886E5E5530A806D53218**;path=/;HttpOnly  
Content-Length: 13  
Content-Type: text/plain; charset=UTF-8  
Expires: 0  
  
After authentication the header should have:  
Cookie: JSESSIONID=F013E67BC630886E5E5530A806D53218;  


\<base64cred\> has this format:  
username:password  
Sample:  
_plain test cred:_ `admin:admin`  
_base64cred:_ `YWRtaW46YWRtaW4=`  
  
Links:  
Online Encoder:  
https://www.base64encode.org/  
Documentation:  
http://restcookbook.com/Basics/loggingin/  
