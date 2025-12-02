# Observability of Services
* Logging
* Application Metric
* Distributed Tracing


## 1. [Logging](https://docs.spring.io/spring-boot/reference/features/logging.html) with Structured log
* JSON format with ...
  * Elastic Common Schema = `ecs`
  * Graylog Extended Log Format = `gelf`
  * Logstash Format = `logstash`

Edit file `application.properties`
```
logging.structured.format.console=ecs

logging.structured.ecs.service.name=HelloService
logging.structured.ecs.service.version=1
logging.structured.ecs.service.environment=Production
logging.structured.ecs.service.node-name=Primary
```





### Reference websites
* https://www.baeldung.com/spring-boot-structured-logging