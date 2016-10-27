The deployment and composition of microservices need to have some additional infrastructure services, like a service registry or a config server around. Each deployed microservice is getting its application configuration from a central config service (CS) and registers itself at the service registry (SR) that is although deployed as a microservice. Basically this guide is based on the Spring Cloud reference documentation and describes in more detail how the infrastructure services have been setup in a secured and [Config First Bootstrap](http://projects.spring.io/spring-cloud/spring-cloud.html#config-first-bootstrap) on Heroku. Most examples provided by the Spring team, are based on CloudFoundry.

# Secured

All services in all stages (IT, PTA & PROD) must be protected with BASIC authentication as described in the Spring manuals. BASIC auth is sufficient for service-to-service communication whereas OAuth2 with JWT tokens is the preferred way to use with web applications.

A microserver first tries to 

# Config First Bootstrap

The term [Config First Bootstrap](http://projects.spring.io/spring-cloud/spring-cloud.html#config-first-bootstrap) is taken from the Spring Cloud reference manual [[SCRef](SCRef)] and means that a microservice (MS1) first accesses the service registry to get a reference to the config server. After the current deployed config server instance has been resolved the microservice uses that reference to get the application configuration from the config server. This chapter describes how to setup all three components MS1, SR and CS locally (stage DEV) and on Heroku.

# Heroku

# References

RefId | Link
----- | -----
SCRef | [Spring Cloud Reference Manual](http://projects.spring.io/spring-cloud/spring-cloud.html)