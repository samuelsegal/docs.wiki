## Attacks  
* Passive attack -  Wire sniffing, man in the middle, replay attacks
* Active Online attack - attacker encounters with user account
* Offline attacks - cracking passwords in database direct
* non technical attack - social engineering, dumpster diving, keystroke spying

## Encryption vs. Hash vs. Salt  
* Encryption - use same algorithm to encrypt and decrypt  
* Hash - unable to decode. Use same algorithm, so we can check if the encrypted subject (password, privately shared secret) is the same as the one stored. However there is know way to decrypt back to plain text.  
  * Message Authentication Code or Hash Based Message Authentication Code  
  * Hashed values will require some kind of brute force / dictionary / or rainbow table attack to solve the hashed encryption.  
* Salt - adding an extra secret value to the end of the password, extending the length of the original password. If password = howdy and salt = #$@%th then the salted pw is  howdy#$@%th. This helps protect against people who use simple word passwords and dictionary attacks.    
  * To make this more difficult you can use random salts, one for each password. It obviously needs to be stored in the database somewhere matched up with the user account, but it does make brute force attacking much more difficult. Finally, you can create a salt from multiple parts, you can use the current date-time, the username, a secret phrase, a random value, or a combination of all of these.  

### Key stretching 
* slow down the hash process, usually to around 500 milliseconds. this helps protect against brute force.  
* be careful for DoS as this extra processing can hog system.  

### Bcryt  -   $2a$10$(22 character salt)(31 character hash value)
* uses random salt 
* uses key stretching
* bcrypt hashes start with $2a$  
* the following number$ represents the strength used for key stretching. default for spring is 10$  
  * $2a$10$ - bcrypt has with key stretch strength of 10
* this is followed by a 22 character salt  
* followed by 31 character hash value 
  -- numbers may very?  

## Salt 
* do not use single system-wide value - hashes for duplicated pw's will be same  
* do not use very short value such as username  
  * opens up possibility to construct lookup table for a salt 
  * also as for username -0 not enough randomness in username  
* use standard algorithms, non standard does not make it more difficult.
* do not use own custom cryto algorithms  
* regenerate salt when credentials are updated
* use (CSPRNG) Cryptographically Secure Pseudo-Random Number Generator 

#### Recommended Salt  
* unique per credentials . 
* fixed-length . 
* cryptographically-strong . 
* random value . 

#### Storing salt
* public storage is fine  
* should be store next to has , along with user info  


## Adding Custom Filter to filter chain.
* Create a class implementing Filter
* in configure method of WebSecurityConfigurerAdapter implementation add filter to the HttpSecurity security parameter http. Examples: 
  * http.addFilterBefore(newFilter, AnonymousAuthenticationFilter.class)
  * http.addFilterAfter(newFilter, HeaderWriterFilter.class)
  * to view spring securities full filter chain - add a breakpoint to FilterSecurityInterceptor.doFilter(ServletRequest request, ServletResponse response,FilterChain chain)

# Authorization  

### Access decision manager  
* AffirmativeBased - any affirmative role grants access
* ConsensusBased - a majority of affirmative vote will grant access  
* UnanimousBase - all 1affirmative votes are required to grant access

Default is affirmative based. Works with RoleVoter and AuthenticatedVoter  

### Voters
* Base class AccessDecisionVoter  
* Implementations: 
   * Role  ( also hierarchical roles)  
   * Authenticated  
   * Web expressions  
   * ACL (access control list)  
   
## Role / Privilege Topology  
* Many User to many Roles  
* Many Roles to many Privileges  


## Important Classes: 
* org.springframework.security.web.access.intercept.FilterSecurityInterceptor
  * begins filter chain  
* org.springframework.security.authentication.ProviderManager  
  * configures Auth providers to use  
* org.springframework.security.access.intercept.AbstractSecurityInterceptor  
  

#### Reference:  
* https://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/  
* https://spring.io/projects/spring-security  
* https://projects.spring.io/spring-security-oauth/docs/oauth2.html  
* https://spring.io/guides/topicals/spring-security-architecture/  
