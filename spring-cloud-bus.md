## Broadcast spring config changes to all registered micro services
* Gateway must have actuator
* registered micro services must have actuator and spring-cloud-starter-bus-amqp included in dependencies
* after changing a property in you git hosted property file just call localhost:8082/actuator/busrefresh
* that broadcasts changes to all microservices properly registered

references: 
* https://docs.spring.io/spring-cloud-bus/docs/current/reference/html