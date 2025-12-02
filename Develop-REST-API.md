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