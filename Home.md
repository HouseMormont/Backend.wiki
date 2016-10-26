Welcome to the Backend wiki!

//we need a template and see what we need to document
# API documentation
### Login:
0. URI: /demo
//should use POST
1. Method: GET
2. Headers:
Authorization: Basic <base64cred>
3. Body:
<empty>
4. Response Header:
Set-Cookie: JSESSIONID=<token>;
5. Response Body:
//Should return only json</br>
string or json
6. Status code: 
200 OK</br>
401 unauthorized</br>
404 user unauthenticated</br>

#####Sample call:
URL: http://localhost:8080/demo </br>
HEADERS: Authorization: Basic YWRtaW46YWRtaW4=

#####Sample result:
1. Body: Welcome admin</br>
2. Headers:
X-Content-Type-Options: nosniff</br>
X-XSS-Protection: 1; mode=block</br>
Pragma: no-cache</br>
X-Frame-Options: DENY</br>
Cache-Control: no-store, must-revalidate, no-cache, max-age=0</br>
Date: Wed, 26 Oct 2016 11:29:46 GMT</br>
Set-Cookie: **JSESSIONID=F013E67BC630886E5E5530A806D53218**;path=/;HttpOnly</br>
Content-Length: 13</br>
Content-Type: text/plain; charset=UTF-8</br>
Expires: 0</br></br>

After authentication the header should have:</br>
Cookie: JSESSIONID=F013E67BC630886E5E5530A806D53218;</br></br></br>


<base64cred> have this format: </br>
username:password</br>
Sample:</br>
plain test cred: admin:admin</br>
base64cred: YWRtaW46YWRtaW4=</br></br>

Links:</br>
Online Encoder:</br>
https://www.base64encode.org/ </br>
Documentation:</br>
http://restcookbook.com/Basics/loggingin/ </br>
