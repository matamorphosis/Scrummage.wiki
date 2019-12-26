A new API has been developed for Scrummage (Effective Version 2) which currently allows users to read information. The API doesn't currently permit write functionality. This API currently uses JSON Web Tokens (JWTs) for authorisation for the API.

The endpoints are as follows:

* /api/v1/auth (Used to retrieve either an existing or new JSON Web Token.)
To authenticate to this the following data needs to be supplied in the body of the POST request:  
```
{
  "Username": "YOUR USERNAME GOES HERE",
  "Password": "YOUR PASSWORD GOES HERE"
}
```  
You can also get your JWT by logging into Scrummage, going to the Account page, and selecting the copy to clipboard icon at the top of the screen, next to "Your API Key".  
Following the /api/v1/auth endpoint method, if the authentication is successful, you will receive a JWT in a format similar to below:  
```
{
  "API Key": "YOUR.JWT.TOKEN", 
  "Message": "Registration successful. Welcome [YOUR USERNAME]."
}
```  

For the rest of the endpoints, you will need to supply your JWT using the "Authorization" header in the request as per the following:
```
Authorization: bearer YOUR.JWT.TOKEN
```
* /api/v1/dashboard
* /api/v1/verify_output (**_Admin users only._**)
* /api/v1/task_details
* /api/v1/event_details
* /api/v1/result_details
* /api/v1/account_details (**_Admin users only._**)