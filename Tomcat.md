**HTTPS Config for Spring Boot**   
***  
1. Generate a certificate, either self signed or obtain one via verisign or SSLMate.  
    * Dev -  Generate a self-signed certificate  
For a PKCS12 keystore called keystore.p12 with your newly generate certificate in it, with certificate alias tomcat:  
```  
keytool -genkey -alias tomcat
 -storetype PKCS12 -keyalg RSA -keysize 2048
 -keystore keystore.p12 -validity 3650  
```  
2. Configure application.properties  

```  
server.port: 8443
server.ssl.key-store: keystore.p12
server.ssl.key-store-password: mypassword
server.ssl.keyStoreType: PKCS12
server.ssl.keyAlias: tomcat
```  
3. Redirect http to https (optional)  
```
  @Bean
  public EmbeddedServletContainerFactory servletContainer() {
    TomcatEmbeddedServletContainerFactory tomcat = new TomcatEmbeddedServletContainerFactory() {
        @Override
        protected void postProcessContext(Context context) {
          SecurityConstraint securityConstraint = new SecurityConstraint();
          securityConstraint.setUserConstraint("CONFIDENTIAL");
          SecurityCollection collection = new SecurityCollection();
          collection.addPattern("/*");
          securityConstraint.addCollection(collection);
          context.addConstraint(securityConstraint);
        }
      };
    
    tomcat.addAdditionalTomcatConnectors(initiateHttpConnector());
    return tomcat;
  }
  
  private Connector initiateHttpConnector() {
    Connector connector = new Connector("org.apache.coyote.http11.Http11NioProtocol");
    connector.setScheme("http");
    connector.setPort(8080);
    connector.setSecure(false);
    connector.setRedirectPort(8443);
    
    return connector;
  }
```  
***  

**MANY DOMAINS -> ONE TOMCAT INSTANCE**   
***  
* Define each domain as a host that points to a directory under $TOMCAT_HOME/webapps/. Deploy the war file for that domain as ROOT.war under that directory.  
* Use Alias to add virtual domains, so if godaddy or ($NAME_SERVER) point xtalhouse.com to this server, in order to also cover www.xtalhouse.com, define that as Alias under host.  
**$TOMCAT_HOME/conf/server.xml**  
```  
    <Engine name="Catalina" defaultHost="localhost">

      <Realm className="org.apache.catalina.realm.LockOutRealm">

        <Realm className="org.apache.catalina.realm.UserDatabaseRealm"
               resourceName="UserDatabase"/>
      </Realm>

      <Host name="localhost"  appBase="webapps"
            unpackWARs="true" autoDeploy="true">
       <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log" suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />

      </Host>
      <Host name="xtalhouse.com"  appBase="webapps/xtalhouse"
            unpackWARs="true" autoDeploy="true">
        <Alias>www.xtalhouse.com</Alias>

        <!-- Access log processes all example.
             Documentation at: /docs/config/valve.html
             Note: The pattern used is equivalent to using pattern="common" -->
        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log" suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />
        <Valve className="org.apache.catalina.valves.StuckThreadDetectionValve" threshold="90"/>

      </Host>
    </Engine>
```  

* AWS Ec2 Certificate process  
  * [[aws cert doc|http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/https-singleinstance.html#create-cert]]  