## Attacks  
* Passive attack -  Wire sniffing, man in the middle, replay attacks
* Active Online attack - attacker encounters with user account
* Offline attacks - cracking passwords in database direct
* non technical attack - social engineering, dumpster diving, keystroke spying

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


## SPEL  


#### Reference:  
* https://docs.spring.io/spring-security/site/docs/current/reference/htmlsingle/  
* https://spring.io/projects/spring-security  
* https://projects.spring.io/spring-security-oauth/docs/oauth2.html  
* https://spring.io/guides/topicals/spring-security-architecture/  
