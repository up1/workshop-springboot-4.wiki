# Develop REST API


## 0. Design API
```
GET /hello

Response code =200
{
  "message": "Hello Testing with Spring Boot 4.0.0"
}
```

## 1. Create REST Controller
* Controller class = HelloController.java
* Model class = Message.java

### 1.1 HelloController.java
```
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public Message sayHi(){
        return new Message("Hello Testing with Spring Boot 4.0.0");
    }

}
```

### 1.2 Create model class
* POJO class
* [Lombok](https://projectlombok.org/)
* [Java Record](https://docs.oracle.com/en/java/javase/17/language/records.html)
* Plugin in IntelliJ IDEA
  * RoboPOJOGenerator

Example with Java Record
```
record Message(String message){}
```

## 2. API Documentation with Swagger or OpenAPI
* [Spring Doc](https://springdoc.org/)

### 2.1 Add dependency in file `pom.xml`
```
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.0.0</version>
</dependency>
```

### 2.2 URL of Swagger UI
* http://localhost:8080/swagger-ui/index.html


## 3. How to test REST Controller ?
* API testing with Postman and [newman](https://www.npmjs.com/package/newman)
* [Spring Boot Test](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html)
  * @SpringBootTest
  * @WebMVCTest

HelloControllerTest.java
```
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.resttestclient.TestRestTemplate;
import org.springframework.boot.resttestclient.autoconfigure.AutoConfigureRestTestClient;
import org.springframework.boot.resttestclient.autoconfigure.AutoConfigureTestRestTemplate;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.context.SpringBootTest.WebEnvironment;
import org.springframework.test.web.servlet.client.RestTestClient;

import static org.junit.jupiter.api.Assertions.assertEquals;

@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@AutoConfigureTestRestTemplate
@AutoConfigureRestTestClient
class HelloControllerTest {


    @Autowired
    private TestRestTemplate testRestTemplate;

    @Autowired
    private RestTestClient restTestClient;

    @Test
    void sayHiWithTestRestTemplate() {
        var response = testRestTemplate.getForObject("/hello", Message.class);
        assertEquals("Hello Testing with Spring Boot 4.0.0", response.message());
    }

    @Test
    void sayHiWithRestTestClient() {
        restTestClient
                .get()
                .uri("/hello")
                .exchange()
                .expectStatus().is2xxSuccessful()
                .expectBody(Message.class)
                .isEqualTo(new Message("Hello Testing with Spring Boot 4.0.0"));
    }
}
```

## 4. Working with [Virtual Thread in Java 21+](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
* Reduce number of threads
* Reduce memory usage

### 4.1 Config in file `application.properties`
```
spring.threads.virtual.enabled=true
```

### 4.2 Load testing
```
$wrk -t 5 -c 100 -d 10s http://localhost:8080/hello
```

Try to Monitoring with [VisualVM](https://visualvm.github.io/)

## 5. [API Versioning](https://docs.spring.io/spring-framework/reference/web/webmvc-versioning.html)
* [First-Class API Versioning in Spring Boot 4](https://www.danvega.dev/blog/spring-boot-4-api-versioning)

### ApiVersionStrategy ?
1. path-based mapping (e.g. /api/v1/hello vs. /api/v2/hello)
2. query-parameter-based (e.g. /hello?version=1 vs. /hello?version=2)
3. request-header-based (e.g. X-API-Version: 1 vs. X-API-Version: 2)
4. mediatype-header-based (e.g. Accept: application/json; version=1 vs. Accept: application/json; version=2)


### 5.1 Path-based mapping 
* GET /api/v1/hello
* GET /api/v2/hello

HelloController.java
```
@RestController
public class HelloController {

    @GetMapping(value = "/hello", version = "1")
    public Message sayHi(){
        return new Message("Hello Testing with Spring Boot 4.0.0 v1");
    }

    @GetMapping(value = "/hello", version = "2")
    public Message sayHi2(){
        return new Message("Hello Testing with Spring Boot 4.0.0 v2 ");
    }
}
```

Create config for API Versioning in file `ApiConfig.java`
```
import org.springframework.context.annotation.Configuration;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.method.HandlerTypePredicate;
import org.springframework.web.servlet.config.annotation.ApiVersionConfigurer;
import org.springframework.web.servlet.config.annotation.PathMatchConfigurer;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class ApiConfig implements WebMvcConfigurer {

    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer.usePathSegment(1);
    }

    @Override
    public void configurePathMatch(PathMatchConfigurer configurer) {
        configurer.addPathPrefix("/api/v{version}", HandlerTypePredicate.forAnnotation(RestController.class));
    }

}
```

### 5.2 Query-parameter-based
* GET /hello/version=1
* GET /hello/version=2

Edit file `ApiConfig.java`
```
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.ApiVersionConfigurer;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class ApiConfig implements WebMvcConfigurer {

    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer.useQueryParam("version");
    }

}
```

### 5.3 Request-header-based
* GET /hello 
  * X-API-Version: 1
* GET /hello 
  * X-API-Version: 2

Edit file `ApiConfig.java`
```
@Configuration
public class ApiConfig implements WebMvcConfigurer {

    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer.useRequestHeader("X-API-Version");
    }

}
```

Testing
```
$curl --location 'http://localhost:8080/hello' --header 'X-API-Version: 1'

$curl --location 'http://localhost:8080/hello' --header 'X-API-Version: 2'
```

### 5.4 Mediatype-header-based
* GET /hello 
  * Accept: application/json;version=1
* GET /hello 
  * Accept: application/json;version=1

Edit file `ApiConfig.java`
```
@Configuration
public class ApiConfig implements WebMvcConfigurer {

    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer.useMediaTypeParameter(MediaType.APPLICATION_JSON, "version")
                .addSupportedVersions("1", "2")
                .setDefaultVersion("1");
    }

}
```

Edit file `HelloController.java`
```
@RestController
public class HelloController {

    @GetMapping(value = "/hello", version = "1", produces = "application/json")
    public Message sayHi(){
        return new Message("Hello Testing with Spring Boot 4.0.0 v1");
    }

    @GetMapping(value = "/hello", version = "2", produces = "application/json")
    public Message sayHi2(){
        return new Message("Hello Testing with Spring Boot 4.0.0 v2");
    }
}
```

Testing
```
$curl --location 'http://localhost:8080/hello' --header 'Accept: application/json;version=1'

$curl --location 'http://localhost:8080/hello' --header 'Accept: application/json;version=2'
```




