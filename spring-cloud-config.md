## Encrypt / Decrypt

### Symmetric
* set encrypt key in application.properties ```encrypt.key=whateveryourkeywillbe```
* restart config server. Using Postman visit http://localhost:8083/encrypt || http://localhost:8083/decrypt to test. of course replace port host with what your config server is deployed to.
* for properties you want to encrypt in property file simply prefix with {cipher}: ```token.key={cipher}sdfsdfsydf087g08G08SDFVB08g8ssdbfgb```

### Asymmetric
```
keytool -genkeypair -alias apiEncryptionKey -keyalg RSA \
>  -dname "CN=Samuel Segal,OU=API Development,O=localhost.com,L=Savannah,S=GA,C=US" \
>  -keypass samosamo -keystore apiEncryptionKey.jks -storepass samosamo
```