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

### 2.4 Install OpenTelemetry Appender in Spring Boot

Create file `InstallOpenTelemetryAppender.java`
```
import io.opentelemetry.api.OpenTelemetry;
import org.springframework.beans.factory.InitializingBean;
import io.opentelemetry.instrumentation.logback.appender.v1_0.OpenTelemetryAppender;

class InstallOpenTelemetryAppender implements InitializingBean {

    private final OpenTelemetry openTelemetry;

    InstallOpenTelemetryAppender(OpenTelemetry openTelemetry) {
        this.openTelemetry = openTelemetry;
    }

    @Override
    public void afterPropertiesSet() {
        OpenTelemetryAppender.install(this.openTelemetry);
    }

}
```

Create file `OpenTelemetryConfiguration.java`
```
import io.opentelemetry.api.OpenTelemetry;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.server.observation.OpenTelemetryServerRequestObservationConvention;

@Configuration(proxyBeanMethods = false)
public class OpenTelemetryConfiguration {

    @Bean
    InstallOpenTelemetryAppender installOpenTelemetryAppender(OpenTelemetry openTelemetry) {
        return new InstallOpenTelemetryAppender(openTelemetry);
    }

    @Bean
    OpenTelemetryServerRequestObservationConvention openTelemetryServerRequestObservationConvention() {
        return new OpenTelemetryServerRequestObservationConvention();
    }
}
```

## 3. Write log in Controller
```
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    private static final Logger LOGGER = LoggerFactory.getLogger(HelloController.class);

    @GetMapping(value = "/hello", version = "1", produces = "application/json")
    public Message sayHi(){
        LOGGER.info("Called sayHi() of v1");
        return new Message("Hello Testing with Spring Boot 4.0.0 v1");
    }

    @GetMapping(value = "/hello", version = "2", produces = "application/json")
    public Message sayHi2(){
        LOGGER.info("Called sayHi() of v2");
        return new Message("Hello Testing with Spring Boot 4.0.0 v2");
    }
}
```



### Reference websites
* https://www.baeldung.com/spring-boot-structured-logging
* https://spring.io/blog/2025/11/18/opentelemetry-with-spring-boot