The deployment and composition of microservices needs to have some additional infrastructure services, like a service registry or a config server around. Each deployed microservice is getting its application configuration from a central config service and registers itself at the service registry that is although a microservice. Basically this guide is based on the Spring Cloud reference docs and describes in more detail how the infrastructure services have been setup in a secured, Config First way on Heroku.

Secured

Config First

Heroku