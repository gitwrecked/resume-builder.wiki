### Resume API
**POST** `/resume/upload`  
**Accepts** resumeSchema  
**Response Type** application/json  
```
{
   success: true,
   msg: 'resume upload successful'
}
```  
### Auth API
**POST** `/auth/register`  
**Accepts** userSchema  
**Response Type** application/json  
**Example Response** 
```
{
   success: true,
   msg: 'registered user!',
   token: 'token',
   email: 'email@test.com'
}
```  
  
**POST** `/auth/login`  
**Accepts** userSchema  
**Response Type** application/json  
**Example Response** 
```
{
   success: true,
   msg: 'logged in email@test.com!',
   token: 'token',
   email: 'email@test.com'
}
```  
### Message API
**POST** `/message/save`  
**Accepts** messageSchema  
**Response Type** application/json  
```
{
   success: true,
   msg: 'message sent successfully!'
}
``` 
