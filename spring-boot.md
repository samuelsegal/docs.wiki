### What is a Spring Boot?
***
[[Spring Boot Reference | http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/]]   
[[https://github.com/spring-projects/spring-boot | https://github.com/spring-projects/spring-boot]]  
[[Getting Started guide | http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#getting-started-first-application]]  
[[Using Spring Boot | http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#using-boot]]  
[[How To Guides - Common Tasks| http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#howto]]  
[[Configure dev /test/ prod environemnts via profile | http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#boot-features-external-config-profile-specific-properties]]  
[[Spring Boot Features - good to know | http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#boot-features]]  
***

* Auto Configures application through build process. Gradle or Maven are used in build process. dependencies are configured in pom.xml or gradle.build respectively.  
***  

* @SpringBootApplication is a convenience annotation that adds all of the following:
    * @Configuration tags the class as a source of bean definitions for the application context.
    * @EnableAutoConfiguration tells Spring Boot to start adding beans based on classpath settings, other beans, and various property settings.
    * Normally you would add @EnableWebMvc for a Spring MVC app, but Spring Boot adds it automatically when it sees spring-webmvc on the classpath. This flags the application as a web application and activates key behaviors such as setting up a DispatcherServlet.
    * @ComponentScan tells Spring to look for other components, configurations, and services in the the hello package, allowing it to find the HelloController.

## Notes:
* Run with gradlew command line  
  * ```./gradlew bootRun --stacktrace``` . 