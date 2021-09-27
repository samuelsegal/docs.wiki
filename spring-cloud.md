## Customizing micro-service name for eureka via cmd line
### application.properties
```
server.port=${PORT:0}
spring.application.name=users-ws
eureka.client.service-url.defaultZone=${EUREKA_URI:http://localhost:8010/eureka}
eureka.instance.instance-id=${spring.application.name}:${spring.application.instance_id:${random.value}}
```
### gradle: 
build.gradle
```
bootRun {
    if (project.hasProperty('args')) {
        args project.args.split(',')
    }
}

```
gradle command
```./gradlew bootRun -Pargs=--spring.application.instance_id=micro-service-desired-name```

### maven:
```mvn spring-boot:run -Dspring-boot.run.arguments=--spring.application.instance_id=micro-service-desired-name```