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

### 2.2 Config logging with logback

Create file `resources/logback-spring.xml`
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/base.xml"/>

    <appender name="OTEL" class="io.opentelemetry.instrumentation.logback.appender.v1_0.OpenTelemetryAppender">
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="OTEL"/>
    </root>
</configuration>
```

### 2.3 Config file `application.properties`

```
# For demo only
management.tracing.sampling.probability=1.0
management.otlp.metrics.export.step=10s

# Add OTEL Collector server
management.observations.annotations.enabled=true
management.otlp.metrics.export.url=http://localhost:4318/v1/metrics
management.opentelemetry.tracing.export.otlp.endpoint=http://localhost:4318/v1/traces
management.opentelemetry.logging.export.otlp.endpoint=http://localhost:4318/v1/logs
```





### Reference websites
* https://www.baeldung.com/spring-boot-structured-logging
* https://spring.io/blog/2025/11/18/opentelemetry-with-spring-boot