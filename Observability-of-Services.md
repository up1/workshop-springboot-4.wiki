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

## 2. Working with [OpenTelemetry](https://opentelemetry.io/)

### 2.1 Add dependencies to project
* Spring Boot Actuator
* OpenTelemetry
* [Appender Instrumentation for Logback](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/main/instrumentation/logback/logback-appender-1.0/library/README.md)

Edit file `pom.xml`
```
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
<dependency>
  <groupId>io.opentelemetry.instrumentation</groupId>
  <artifactId>opentelemetry-logback-appender-1.0</artifactId>
  <version>2.22.0-alpha</version>
</dependency>
```





### Reference websites
* https://www.baeldung.com/spring-boot-structured-logging
* https://spring.io/blog/2025/11/18/opentelemetry-with-spring-boot