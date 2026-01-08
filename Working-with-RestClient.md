# RestClient

## Dependencies in file `pom.xml`
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-restclient</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-restclient-test</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.apache.httpcomponents.client5</groupId>
    <artifactId>httpclient5</artifactId>
</dependency>
```

## Config RestClient
* Timeout
RestClientConfig.java
```
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.HttpComponentsClientHttpRequestFactory;
import org.springframework.web.client.RestClient;

@Configuration
public class RestClientConfig {

    @Bean
    public RestClient restClient()
    {
        HttpComponentsClientHttpRequestFactory factory = new HttpComponentsClientHttpRequestFactory();
        factory.setConnectionRequestTimeout(3_000);
        factory.setReadTimeout(3_000);

        return RestClient.builder()
                .requestFactory(factory)
                .build();
    }
}
```

## Create gateway

HttpBinGateway.java
```
import org.springframework.http.HttpStatusCode;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

import java.util.Optional;

@Component
public class HttpBinGateway {

    private final RestClient restClient;

    public HttpBinGateway(RestClient restClient) {
        this.restClient = restClient;
    }

    public Optional<DataResponse> callWithDelay(int delay) {
        DataResponse result = restClient
                .get()
                .uri("https://httpbin.org/delay/5")
                .retrieve()
                .onStatus(HttpStatusCode::isError, (request, response) -> {
                    throw new RuntimeException("Error");
                }).body(DataResponse.class);
        return Optional.of(result);
    }

}
```