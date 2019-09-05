## OAuth Roles  
#### OAuth defines four roles:  

* Resource Owner
* Client
* Resource Server
* Authorization Server

## Flows  
* Password  

### Notes  
* Do not expose refresh token to js client.  
* refresh tokens should be as long as a session, maybe 1/2 - 1 hour  
* access tokens should be short lived, 30 seconds  