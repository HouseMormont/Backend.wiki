Welcome to the Backend wiki!  
  
//we need a template and see what we need to document
# API documentation
### Login:
0. URI: /login  
1. Method: POST  
2. Headers:   
Username: \<username\>    
Password: \<password\>   
//should be discussed, currently we use them as plain text, should hash/encrypt them    
3. Body:  
\<empty\>  
4. Response Header:  
Set-Cookie: JSESSIONID=\<token\>;  
5. Response Body:  
JSON   
//should have a standard format->discuss   
6. Status code:   
200 OK    
401 unauthorized     



### Check Login:
0. URI: /check_login  
1. Method: GET  
2. Headers:   
Cookie: JSESSIONID=\<token\>
3. Body:  
\<empty\>  
4. Response Header:  
Set-Cookie: JSESSIONID=\<token\>;  
5. Response Body:  
String   
6. Status code:   
200 OK    
404 Not found -> not authenticated(should be changed)        


#####Samples:  
##### I. Login:
1. URL:  
https://localhost:8443/login    
2. HEADERS:  
Username: admin
Password: admin   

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

Use this header to authenticate from now on:  
Cookie: JSESSIONID=F013E67BC630886E5E5530A806D53218;  
 
  
Links:  
Online Encoder:  
https://www.base64encode.org/  
Documentation:  
http://restcookbook.com/Basics/loggingin/  
