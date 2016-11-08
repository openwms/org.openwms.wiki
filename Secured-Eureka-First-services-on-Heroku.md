The deployment and composition of microservices need to have some additional infrastructure services, like a service registry or a config server around. Each deployed microservice is getting its application configuration from a central config service (CS) and registers itself with a service registry (SR) that is also deployed as a microservice. Basically this guide is based on the Spring Cloud reference documentation [[SCRef](SCRef)] and describes in more detail how infrastructure services are setup in a secured and [Eureka First](http://projects.spring.io/spring-cloud/spring-cloud.html#eureka-first-bootstrap) way on Heroku. Most examples provided by the Spring team, are based on CloudFoundry - here we deploy to Heroku.

![Scenario](https://github.com/openwms/org.openwms/blob/master/src/docs/res/wiki/post1-scenario.png)

(1) In the scenario described here an Arduino device is sending string messages to a tcp/ip driver component (based on Spring Messaging). (2) The driver transforms and routes the message to the TMS Routing Service. This services calls the Location Service (3) and the Transportation Service (4) to enhance the context information needed to handle the origin message. (5) With all context information available, a decision matrix is called to lookup the correct business flow. The flow is then loaded and processed by the Activiti engine.

# Secured

All services in all stages (IT, PTA & PROD) must be protected with BASIC authentication as described in the Spring manuals. BASIC auth is sufficient for service-to-service communication whereas OAuth2 with JWT tokens is the preferred way to use with web applications.

For BASIC authentication, each microservice has default credentials set that are overridden by those that are loaded from the config server.

The [default configuration](https://github.com/openwms/org.openwms.common.service/blob/master/src/main/resources/bootstrap.yml) of the common-service looks like

```
security:
  user:
    password: sa
```

whereas the config server serves the following [configuration](https://github.com/spring-labs/org.openwms.projects.config/blob/ZILE/common-service.yml) to the common-service at startup:

```
security:
  user:
    password: '{cipher}AQCBEJQaBHFtllY7nn......VoAKLic='
```


# Eureka First Bootstrap

![Access Eureka](https://github.com/openwms/org.openwms/blob/master/src/docs/res/wiki/post1-access_eureka.png)

The term [Eureka First Bootstrap](http://projects.spring.io/spring-cloud/spring-cloud.html#eureka-first-bootstrap) is taken from the Spring Cloud reference manual [[SCRef](SCRef)] and describes the scenario where a microservice (MSx) accesses the service registry first to get a reference to the config server. After the actual deployed CS instance has been resolved the microservice uses that reference to fetch the application configuration. This chapter describes how to setup all three components MSx, SR and CS locally (stage DEV) as well as on the Heroku Platform.

## Configure a Eureka First Service Registry

To make the SR aware of [Eureka First Bootstrap](http://projects.spring.io/spring-cloud/spring-cloud.html#eureka-first-bootstrap) we need to enable CS discovery in the SR bootstrap configuration (i.e. `bootstrap.yml`). This is not clearly described in the [docs](http://projects.spring.io/spring-cloud/spring-cloud.html#eureka-first-bootstrap). It took me some time to figure out that CS discovery needs to be enabled in SR and not in the MSx configuration. However the following must be enabled in SR bootstrap configuration:

```
spring:
  cloud:
    config:
      discovery:
        enabled: true
        serviceId: openwms-config
      username: user
      password: sa
```

Beside enabling the service discovery we define the CS serviceId. This must match the `spring.application.name` of the CS service and provide credentials to access the CS. These credentials are overridden in the environment properties of the Heroku application:

![Eureka Properties](https://github.com/openwms/org.openwms/blob/master/src/docs/res/wiki/post1-eureka-props.png)

Find the complete bootstrap configuration of the OpenWMS.org service registry [here](https://github.com/spring-labs/org.openwms.services/blob/master/src/main/resources/bootstrap.yml).

## Configure a Eureka First Config Server

The CS does not need any special configuration to get Eureka First working. It's just the `spring.application.name` that must be configured and need to match the `serviceId` as configured in SR. We consequently use `openwms-config` as name for CS. Like other services that use the SR, the Eureka `serviceUrl` must be configured to register CS with SR.

```
spring:
  application:
    name: openwms-config
eureka:
  client:
    serviceUrl:
      defaultZone: ${owms.eureka.url:https://user:sa@127.0.0.1}:${owms.eureka.port:8761}/eureka/
```

The complete boostrap configuration of the CS can be found [here](https://github.com/spring-labs/org.openwms.configuration/blob/master/src/main/resources/bootstrap.yml).

## Configure a Eureka First Microservice

All OpenWMS.org microservices use the [Eureka First Bootstrap](http://projects.spring.io/spring-cloud/spring-cloud.html#eureka-first-bootstrap) approach to get the configuration from a CS resolved by the SR. Therefor the SR location must be known by a MSx. This piece of bootstrap configuration is necessary for all microservices to lookup the SR:

```
eureka:
  client:
    serviceUrl:
      defaultZone: ${owms.eureka.url:https://user:sa@127.0.0.1}:${owms.eureka.port:8761}/eureka/
```
We now expand this configuration to looks like this:
```
eureka:
  client:
    serviceUrl:
      defaultZone: https://user:sa@openwms-services.herokuapp.com/eureka/
  instance:
    hostname: openwms-services.herokuapp.com
    secure-port-enabled: true
    non-secure-port-enabled: false
    statusPageUrl: https://${eureka.instance.hostName}:80/info
    healthCheckUrl: https://${eureka.instance.hostName}:80/health
    homePageUrl: https://${eureka.instance.hostName}:80/
    metadataMap:
      username: ${owms.eureka.username}
      password: ${owms.eureka.password}
```
We added some `eureka.instance.*` properties to access the CS from a MSx through the SR. Notice that some of them were used because ssl is enabled for all services. All properties of the `metadataMap` are passed-through to the CS by the SR.

Finally we add the CS properties to define what tenant to use (property `label`), that the application should fail when the CS is not available and the uri to ??? 
```
spring:
  cloud:
    config:
      label: ${owms.tenant:master}
      fail-fast: true
      uri: https://user:sa@openwms-configuration.herokuapp.com:443
```
# Heroku

# References

RefId | Link
----- | -----
SCRef | [Spring Cloud Reference Manual](http://projects.spring.io/spring-cloud/spring-cloud.html)