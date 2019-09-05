## OAuth Roles  
#### OAuth defines four roles:  

* Resource Owner
* Client
* Resource Server
* Authorization Server

## Flows  / Grant Types  
* Password  

### Notes  
* Do not expose refresh token to js client.  
* refresh tokens should be as long as a session, maybe 1/2 - 1 hour  
* access tokens should be short lived, 30 seconds  
* Do not store credential in url's, use JSON format in the body instead   
* Store access tokens in cookie or session.storage  

```
The main disadvantage of using the Password Flow directly in the front end is that we're exposing the client credentials into the public front end.

A simple alternative would be using the Implicit Flow - which has the advantage of being designed specifically for public clients. The disadvantage of this particular flow is that it provides a bad user experience, as it requires a redirect. That, coupled with the fact that it doesn't support Refresh Tokens makes it less than ideal as well.

Finally, the real solution is to use keep using the Password Flow but also use a thin proxy between the front-end and the Authorization Server. The proxy would simply add the client credentials and forward the requests - so we're no longer exposing client credentials to the front-end. 
```  
