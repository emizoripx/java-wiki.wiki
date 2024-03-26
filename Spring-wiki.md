  ## Table of Contents
  - [Spring Cloud OpenFeign](#spring-cloud-openfeign)
  - [Spring Cloud Gateway](#spring-cloud-gateway)

# Spring Cloud OpenFeign

## Caracteristicas
- Feign es un cliente REST declarativo
- Facilita la escritura de clientes de servicios web
- Tiene soporte de anotaciones conectable, incluidas anotaciones Feign y anotaciones JAX-RS
- Admite codificadores y decodificadores conectables
- Spring Cloud agrega soporte para anotaciones Spring MVC

> Una gran ventaja de usar Feign es que no tenemos que escribir ningún código para llamar al servicio, aparte de una definición de interfaz.

## Dependencias
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```
Además, necesitaremos agregar las dependencias de spring-cloud :
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

## FeignClient
- A continuación, debemos agregar `@EnableFeignClients` a nuestra clase principal:

```java
package com.mcalvaro.springcloudopenfeign;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.openfeign.EnableFeignClients;

@SpringBootApplication
@EnableFeignClients
public class SpringCloudOpenfeignApplication {

	public static void main(String[] args) {
		SpringApplication.run(SpringCloudOpenfeignApplication.class, args);
	}

}

```

Con esta anotación, habilitamos el escaneo de componentes en busca de interfaces que declaren que son clientes de Feign.
Luego declaramos un cliente Feign usando la anotación `@FeignClient` :

```java
package com.mcalvaro.springcloudopenfeign.feign;

import org.springframework.cloud.openfeign.FeignClient;

@FeignClient(value = "JsonClient", url = "ttps://my-json-server.typicode.com")
public interface IMyJsonClient {
 
}

```
- Además, dado que esta interfaz es un cliente de Feign, podemos usar las anotaciones de Spring Web para declarar las API a las que queremos comunicarnos.

```java

    @GetMapping("posts")
    public ResponseEntity<List<PostDto>> getAllPosts() {

        return ResponseEntity.ok(myJsonClient.getAllPosts());
    }
```

## Configuración
Ahora bien, es muy importante comprender que cada cliente de Feign se compone de un conjunto de componentes personalizables.

Spring Cloud crea un nuevo conjunto predeterminado bajo demanda para cada cliente nombrado utilizando la clase FeignClientsConfiguration que podemos personalizar como se explica en la siguiente sección.

- Creamos una clase con la anotación `@Configuration`

```java
package com.mcalvaro.springcloudopenfeign.feign.config;

import org.springframework.context.annotation.Configuration;

@Configuration
public class MyJsonClientConfiguration {
 
}

```

- Lo pasamos `@FeignClient`
```java
package com.mcalvaro.springcloudopenfeign.feign;

import java.util.List;

import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;

import com.mcalvaro.springcloudopenfeign.dto.PostDto;
import com.mcalvaro.springcloudopenfeign.feign.config.MyJsonClientConfiguration;

@FeignClient(value = "JsonClient", url = "https://my-json-server.typicode.com", configuration = MyJsonClientConfiguration.class)
public interface IMyJsonClient {
 
    @GetMapping("typicode/demo/posts")
    List<PostDto> getAllPosts();
}

```
**Spring Cloud OpenFeign proporciona los siguientes beans de forma predeterminada**

- `Decoder` ResponseEntityDecoder , que envuelve SpringDecoder , utilizado para decodificar la respuesta
- `Encoder` SpringEncoder  se utiliza para codificar RequestBody.
- `Logger` Slf4jLogger es el registrador predeterminado utilizado por Feign.
- `Contract` SpringMvcContract , que proporciona procesamiento de anotaciones.
- `Feign.Builder` HystrixFeign.Builder se utiliza para construir los componentes.
- `Client` LoadBalancerFeignClient o cliente Feign predeterminado.

## Configuración de Beans Personalizados
Si queremos personalizar uno o más de estos beans , podemos anularlos creando una clase de Configuración , que luego agregamos a la anotación FeignClient :

```java
package com.mcalvaro.springcloudopenfeign.feign.config;

import feign.okhttp.OkHttpClient;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MyJsonClientConfiguration {
 
    @Bean
    public OkHttpClient client() {
        return new OkHttpClient();
    }
}

```

En este ejemplo, le decimos a Feign que use OkHttpClient en lugar del predeterminado para admitir HTTP/2.

Spring Cloud OpenFeign no proporciona los siguientes beans de forma predeterminada para fingir, pero aún así busca beans de estos tipos en el contexto de la aplicación para crear el cliente fingido:
- `Logger.Level`
- `Retryer`
- `ErrorDecoder`
- `Request.Options`
- `Collection<RequestInterceptor>`
- `SetterFactory`
- `QueryMapEncoder`
- `Capability`

## Interceptores
Agregar interceptores es otra característica útil proporcionada por Feign.

Los interceptores pueden realizar una variedad de tareas implícitas, desde autenticación hasta logs, para cada solicitud/respuesta HTTP.

```java
    @Bean
    public RequestInterceptor requestInterceptor() {

        return requestTemplate -> {
            requestTemplate.header("api-key", "Sxmvjafoairiqwhrpltureancmaqyreqq");
            requestTemplate.header("Accept", "application/json");
        };
    }

```
### Usando BasicAuthRequestInterceptor
Alternativamente, podemos usar la clase BasicAuthRequestInterceptor que proporciona Spring Cloud OpenFeign:
```java
    @Bean
    public BasicAuthRequestInterceptor basicAuthRequestInterceptor() {
        return new BasicAuthRequestInterceptor("username", "password");
    }

```
 Ahora todas las solicitudes contendrán el encabezado de autenticación básico.

## Soporte Hystrix
Feign es compatible con Hystrix , por lo que si lo hemos habilitado, podemos implementar el patrón fallback
Con el patrón fallback, cuando falla una llamada de servicio remoto, en lugar de generar una excepción, el consumidor del servicio ejecutará una ruta de código alternativa para intentar llevar a cabo la acción por otros medios.
Para lograr el objetivo, necesitamos habilitar Hystrix agregando feign.hystrix.enabled=true en el archivo de propiedades.
Esto nos permite implementar métodos alternativos que se llaman cuando falla el servicio:

```java
@Component
public class MyJsonClientFallback implements IMyJsonClient {

    private final Logger logger = LoggerFactory.getLogger(MyJsonClientFallback.class);

    @Override
    public List<PostDto> getAllPosts() {

        // TODO: Habilitar hytrix
        return Collections.emptyList();
    }

}

```
## Logging
Para cada cliente de Feign, se crea un logger de forma predeterminada.

Para habilitar el log, debemos declararlo en el archivo application.propertie usando el nombre del paquete de las interfaces del cliente:
```
logging.level.com.baeldung.cloud.openfeign.client: DEBUG
```
O, si queremos habilitar el registro sólo para un cliente particular en un paquete, podemos usar el nombre completo de la clase:
```
logging.level.com.mcalvaro.cloud.openfeign.client.IMyJsonClient: DEBUG
```

Tenga en cuenta que el registro de Feign responde solo al nivel DEBUG .

El Logger.Level que podemos configurar por cliente indica cuánto registrar:
```java
    @Bean
    Logger.Level feignLoggerLevel() {
        return Logger.Level.BASIC;
    }
```
Hay cuatro niveles de registro para elegir:
- `NONE` sin registro, que es el valor predeterminado
- `BASIC` registra solo el método de solicitud, la URL y el estado de la respuesta
- `HEADERS` registra la información básica junto con los encabezados de solicitud y respuesta.
- `FULL` registre el cuerpo, los encabezados y los metadatos tanto para la solicitud como para la respuesta

## Manejo de errores
El controlador de errores predeterminado de Feign, ErrorDecoder.default , siempre arroja una FeignException .

Ahora bien, este comportamiento no siempre es el más útil. Entonces, para personalizar la excepción lanzada, podemos usar un CustomErrorDecoder :

```java
public class CustomErrorDecoder implements ErrorDecoder {

    @Override
    public Exception decode(String method, Response response) {

        switch (response.status()) {

            case 400:
                return new BadRequestException("Bad Request");
            case 404:
                return new NotFoundException("Not Found");
            case 500:
                return new Exception("Internal Server Error");
            default:
                return new Exception();

        }

    }

}

```

Luego, como hicimos anteriormente, tenemos que reemplazar el ErrorDecoder predeterminado agregando un bean a la clase de Configuración :
```java
    @Bean
    public ErrorDecoder errorDecoder() {
        return new CustomErrorDecoder();
    }

```

# Spring Cloud Gateway

Spring Gateway es un componente esencial en la arquitectura de microservicios, diseñado para proporcionar una capa de enrutamiento y filtrado en una aplicación basada en Spring. Actúa como un punto de entrada único para las solicitudes externas y permite dirigir el tráfico a servicios específicos en función de criterios predefinidos. Veamos en detalle cómo funciona Spring Gateway y los conceptos clave asociados a él.

En primer lugar, Spring Gateway actúa como un enrutador inverso, lo que significa que recibe todas las solicitudes de los clientes y las dirige a los servicios correspondientes basándose en reglas de enrutamiento configuradas. Esto permite una mayor flexibilidad y modularidad en la arquitectura de microservicios, ya que se pueden agregar, eliminar o actualizar servicios sin afectar directamente a los clientes.

Los componentes principales de Spring Cloud Gateway son:

**- Route**: es un componente importante en Spring Cloud Gateway. Consiste en el ID, URI de destino, predicados y filtros.

**- Predicate**: es lo mismo que el predicado de función de Java 8. Un Predicate simplemente evalúa la entrada frente a una condición definida por el Predicate y devuelve `true` si se cumple la condición. Aquí el predicate se utiliza para hacer coincidir las solicitudes HTTP. Un Route coincide si el predicate devuelve verdadero.

**- Filter Chain**: es una serie de filtros que se aplican a las solicitudes y respuestas entrantes. Se puede utilizar para diversos fines, como autenticación, solicitudes o transformación de respuestas, y muchos más.

![https://media.geeksforgeeks.org/wp-content/uploads/20230515200450/Android-amia-client-API-gateway-microservice-01.webp](https://media.geeksforgeeks.org/wp-content/uploads/20230515200450/Android-amia-client-API-gateway-microservice-01.webp)

A continuación, vamos a explorar tres conceptos fundamentales en Spring Gateway: rutas (routes), predicados (predicates) y filtros (filters).

## Routes

**Rutas (Routes):**
Las rutas definen cómo se debe enrutar una solicitud entrante hacia un servicio específico. Cada ruta está asociada a un servicio de backend y puede incluir condiciones y transformaciones. Puedes configurar múltiples rutas en Spring Gateway para manejar diferentes tipos de solicitudes. A continuación, se muestra un ejemplo de configuración de ruta en el archivo `application.yml` para redirigir las solicitudes `/api/users` a un servicio de backend en `https://jsonplaceholder.typicode.com/users`:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: users_route
          uri: https://jsonplaceholder.typicode.com/users
          predicates:
            - Path=/api/users/**
```

En este ejemplo, hemos definido una ruta llamada `users_route` que redirige todas las solicitudes que coincidan con el patrón `/api/users/**` al servicio de backend en `https://jsonplaceholder.typicode.com/users`. El predicado `Path` se utiliza para evaluar si la solicitud coincide con la ruta especificada.

### Configuración de Routes en Java:


```java
@Configuration
public class GatewayConfig {

  @Bean
  public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
    return builder.routes()
      .route("json_placeholder", r -> r.path("/api/users/**")
        .uri("https://jsonplaceholder.typicode.com/users"))
      .route("api_route", r -> r.path("/api/**")
        .filters(f -> f.stripPrefix(1))
        .uri("lb://api-service"))
      .build();
  }
}
```

En este ejemplo, se utiliza la clase `RouteLocatorBuilder` para crear un `RouteLocator` personalizado. Las rutas se definen utilizando el método `route()`. Puedes especificar un predicado utilizando el método `path()` y luego configurar el destino o servicio backend utilizando el método `uri()`. También puedes agregar filters utilizando el método `filters()`.

## Predicates

**Predicados (Predicates):**
Los predicados son condiciones lógicas que se aplican a una solicitud entrante para determinar si debe ser enrutada a una ruta específica. Spring Gateway proporciona una variedad de predicados de fábrica listos para usar que se pueden combinar para crear reglas de enrutamiento más complejas. A continuación, se muestra un ejemplo de configuración de predicado en el archivo `application.yml` para enrutar las solicitudes solo si el encabezado `X-Custom-Header` está presente:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: custom_header_route
          uri: https://jsonplaceholder.typicode.com
          predicates:
            - Header=X-Custom-Header, \w+
```

En este ejemplo, hemos definido una ruta sin una ruta específica (`uri` está configurado a nivel de ruta) y hemos aplicado un predicado `Header` para verificar si el encabezado `X-Custom-Header` contiene un valor alfanumérico. Solo si el predicado se cumple, la solicitud se enruta a la ruta correspondiente.

Estos son ejemplos adicionales de los predicates disponibles en Spring Gateway.

1. Predicate: `Before`

Este predicate permite enrutar solicitudes que ocurran antes de una fecha y hora específica. A continuación, se muestra un ejemplo de configuración para enrutar solicitudes que ocurran antes del 1 de enero de 2025 a una ruta específica:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: before_predicate_route
          uri: https://jsonplaceholder.typicode.com
          predicates:
            - Before=2025-01-01T00:00:00+00:00
```

2. Predicate: `After`

Este predicate permite enrutar solicitudes que ocurran después de una fecha y hora específica. A continuación, se muestra un ejemplo de configuración para enrutar solicitudes que ocurran después del 1 de enero de 2025 a una ruta específica:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: after_predicate_route
          uri: https://jsonplaceholder.typicode.com
          predicates:
            - After=2025-01-01T00:00:00+00:00
```

3. Predicate: `Between`

Este predicate permite enrutar solicitudes que ocurran dentro de un rango de fechas y horas específico. A continuación, se muestra un ejemplo de configuración para enrutar solicitudes que ocurran entre el 1 de enero de 2025 y el 31 de diciembre de 2025 a una ruta específica:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: between_predicate_route
          uri: https://jsonplaceholder.typicode.com
          predicates:
            - Between=2025-01-01T00:00:00+00:00, 2025-12-31T23:59:59+00:00
```

4. Predicate: `Method`

Este predicate permite enrutar solicitudes basándose en el método HTTP utilizado, como GET, POST, PUT, DELETE, etc. A continuación, se muestra un ejemplo de configuración para enrutar solicitudes GET a una ruta específica:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: method_predicate_route
          uri: https://jsonplaceholder.typicode.com
          predicates:
            - Method=GET
```

5. Predicate: `Header`

Este predicate permite enrutar solicitudes basándose en el contenido de un encabezado HTTP específico. A continuación, se muestra un ejemplo de configuración para enrutar solicitudes que contengan el encabezado `Content-Type` con el valor `application/json`:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: header_predicate_route
          uri: https://jsonplaceholder.typicode.com
          predicates:
            - Header=Content-Type, application/json
```

6. Predicate: `Path`

Este predicate permite enrutar solicitudes basándose en la ruta de la URL. A continuación, se muestra un ejemplo de configuración para enrutar solicitudes que coincidan con el patrón `/api/users/**` a una ruta específica:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: path_predicate_route
          uri: https://jsonplaceholder.typicode.com
          predicates:
            - Path=/api/users/**
```

7. Predicate: `Host`

Este predicate permite enrutar solicitudes basándose en el nombre de host de la URL. A continuación, se muestra un ejemplo de configuración para enrutar solicitudes que se dirijan a `example.com` a una ruta específica:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: host_predicate_route
          uri: https://jsonplaceholder.typicode.com
          predicates:
            - Host=example.com
```

8. Predicate: `Query`

Este predicate permite enrutar solicitudes basándose en los parámetros de consulta (query parameters) de la URL. A continuación, se muestra un ejemplo de configuración para enrutar solicitudes que contengan el parámetro de consulta `category` con el valor `books`:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: query_predicate_route
          uri: https://jsonplaceholder.typicode.com
          predicates:
            - Query=category, books
```

Estos ejemplos amplían la variedad de predicates disponibles en Spring Gateway. 

### Configuración de Predicates en Java:

```java
@Configuration
public class GatewayConfig {

  @Bean
  public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
    return builder.routes()
      .route("example_route", r -> r.path("/api/users")
        .and().method(HttpMethod.GET)
        .filters(f -> f.stripPrefix(1))
        .uri("https://jsonplaceholder.typicode.com"))
      .build();
  }
}
```

En este ejemplo, se utiliza el método `and()` para combinar múltiples predicados. En este caso, se utiliza el predicado `path()` para que la ruta coincida con `/api/users` y el predicado `method()` para que solo coincida con solicitudes GET.

## Filters

**Filtros (Filters):**
Los filtros permiten realizar transformaciones o aplicar lógica adicional a una solicitud o respuesta antes o después de que se enrute a un servicio backend. Spring Gateway ofrece una variedad de filtros de fábrica que se pueden utilizar para modificar o inspeccionar las solicitudes y respuestas. A continuación, se muestra un ejemplo de configuración de filtro en el archivo `application.yml` para agregar un encabezado personalizado a la solicitud antes de que se enrute al servicio backend:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: custom_header_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - AddRequestHeader=X-Custom-Header, Custom-Value
```

En este ejemplo, hemos definido una ruta sin una ruta específica y hemos aplicado un filtro `AddRequestHeader` para agregar el encabezado `X-Custom-Header` con el valor `Custom-Value` a la solicitud antes de que se envíe al servicio backend.

Estos son ejemplos adicionales de los filters disponibles en Spring Gateway:

1. Filter: `AddRequestHeader`

Este filter permite agregar un encabezado personalizado a una solicitud antes de que se enrute al servicio backend. A continuación, se muestra un ejemplo de configuración para agregar el encabezado `X-Custom-Header` con el valor `Custom-Value` a la solicitud:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: add_request_header_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - AddRequestHeader=X-Custom-Header, Custom-Value
```

2. Filter: `AddRequestParameter`

Este filter permite agregar un parámetro de solicitud personalizado a una solicitud antes de que se enrute al servicio backend. A continuación, se muestra un ejemplo de configuración para agregar el parámetro `token` con el valor `abc123` a la solicitud:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: add_request_parameter_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - AddRequestParameter=token, abc123
```

3. Filter: `AddResponseHeader`

Este filter permite agregar un encabezado personalizado a la respuesta del servicio backend antes de que se envíe al cliente. A continuación, se muestra un ejemplo de configuración para agregar el encabezado `X-Custom-Header` con el valor `Custom-Value` a la respuesta:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: add_response_header_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - AddResponseHeader=X-Custom-Header, Custom-Value
```

4. Filter: `MapRequestHeader`

Este filter permite mapear un encabezado de solicitud existente a un nuevo valor antes de que se enrute al servicio backend. A continuación, se muestra un ejemplo de configuración para mapear el encabezado `Authorization` al encabezado `X-Auth-Token`:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: map_request_header_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - MapRequestHeader=Authorization, X-Auth-Token
```

5. Filter: `PrefixPath`

Este filter permite agregar un prefijo a la ruta de la solicitud antes de que se enrute al servicio backend. A continuación, se muestra un ejemplo de configuración para agregar el prefijo `/api` a la ruta de la solicitud:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: prefix_path_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - PrefixPath=/api
```

6. Filter: `RedirectTo`

Este filter permite redirigir una solicitud a una nueva ubicación o URL. A continuación, se muestra un ejemplo de configuración para redirigir la solicitud a `https://example.com`:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: redirect_to_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - RedirectTo=https://example.com
```

7. Filter: `RemoveRequestHeader`

Este filter permite eliminar un encabezado de la solicitud antes de que se enrute al servicio backend. A continuación, se muestra un ejemplo de configuración para eliminar el encabezado `X-Custom-Header` de la solicitud:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: remove_request_header_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - RemoveRequestHeader=X-Custom-Header
```

8. Filter: `RemoveRequestParameter`

Este filter permite eliminar un parámetro de la solicitud antes de que se enrute al servicio backend. A continuación, se muestra un ejemplo de configuración para eliminar el parámetro `token` de la solicitud:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: remove_request_parameter_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - RemoveRequestParameter=token
```

9. Filter: `RemoveResponseHeader`

Este filter permite eliminar un encabezado de la respuesta del servicio backend antes de que se envíe al cliente. A continuación, se muestra un ejemplo de configuración para eliminar el encabezado `X-Custom-Header` de la respuesta:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: remove_response_header_filter_route
          uri: https://jsonplaceholder.typicode.com
          filters:
            - RemoveResponseHeader=X-Custom-Header
```

Estos ejemplos amplían la variedad de filters disponibles en Spring Gateway. Puedes combinar y personalizar estos filters según tus necesidades para manipular y transformar solicitudes y respuestas en tu microservicio gateway.

### Implementación de Filters en Java:

```java
@Component
public class CustomFilter implements GlobalFilter, Ordered {

  @Override
  public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
    // Lógica del filtro aquí
    return chain.filter(exchange);
  }

  @Override
  public int getOrder() {
    return Ordered.LOWEST_PRECEDENCE;
  }
}
```

En este ejemplo, se crea una clase de filtro personalizado que implementa la interfaz `GlobalFilter` y `Ordered`. Puedes implementar tu lógica de filtro dentro del método `filter()`. El método `getOrder()` especifica la prioridad del filtro.

### Global Filter

Un filtro global en Spring Gateway es un filtro que se aplica a todas las rutas o rutas seleccionadas en tu configuración de gateway. Puedes utilizar los filtros globales para aplicar lógica común a todas las solicitudes que pasan a través del gateway, como autenticación, logging, manipulación de encabezados, etc.

Para agregar un filtro global en Spring Gateway, puedes seguir estos pasos:

1. Crea una clase que implemente la interfaz `GlobalFilter` de Spring Cloud Gateway. Esta interfaz proporciona un método llamado `filter()` que se ejecuta para cada solicitud entrante.

```java
import org.springframework.cloud.gateway.filter.GlobalFilter;
import org.springframework.stereotype.Component;
import reactor.core.publisher.Mono;

@Component
public class CustomGlobalFilter implements GlobalFilter {
  
  @Override
  public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
    // Lógica del filtro global
    return chain.filter(exchange);
  }
}
```

2. Implementa la lógica del filtro dentro del método `filter()`. Puedes acceder a la solicitud entrante y la respuesta saliente a través del parámetro `ServerWebExchange`. Puedes realizar diversas operaciones, como modificar encabezados, autenticar la solicitud, agregar información de logging, etc.

3. Utiliza la instancia `GatewayFilterChain` para continuar con el procesamiento de la solicitud. Llamar a `chain.filter(exchange)` permite que la solicitud continúe su flujo normal a través de los demás filtros y finalmente se enrute al servicio backend correspondiente.

4. Registra la clase del filtro global en el contexto de Spring. Esto se puede hacer mediante la anotación `@Component` o utilizando las capacidades de configuración de Spring, como la clase `@Configuration`.

Una vez que hayas agregado el filtro global, se aplicará a todas las solicitudes que pasen a través del gateway. Puedes agregar múltiples filtros globales para implementar diferentes lógicas en tu aplicación.

Aquí hay un ejemplo adicional de un filtro global que agrega un encabezado personalizado a todas las solicitudes:

```java
import org.springframework.cloud.gateway.filter.GlobalFilter;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.web.server.ServerWebExchange;
import reactor.core.publisher.Mono;

@Component
@Order(1)
public class CustomGlobalFilter implements GlobalFilter, Ordered {

  @Override
  public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
    exchange.getRequest().mutate().headers(httpHeaders -> httpHeaders.add("X-Custom-Header", "Custom-Value"));
    return chain.filter(exchange);
  }

  @Override
  public int getOrder() {
    return Ordered.HIGHEST_PRECEDENCE;
  }
}
```

En este ejemplo, el filtro global implementa la interfaz `Ordered` y anota la clase con `@Order(1)` para establecer un orden específico de ejecución. El método `getOrder()` especifica la prioridad del filtro global. En este caso, se utiliza `Ordered.HIGHEST_PRECEDENCE` para que el filtro se ejecute antes que otros filtros.

## Conclusión

Con el uso de Routes, Predicates y Filters se puede gestionar el enrutamiento de peticiones para redireccionarlos a diferentes servicios externos. Aquí un ejemplo  de un archivo `application.yml` que incluye combinaciones de predicados y filtros:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: users_route
          uri: https://example.com/users
          predicates:
            - Path=/api/users/**
            - Method=GET
          filters:
            - RewritePath=/api/users/(?<segment>.*), /$\{segment}
        - id: clients_route
          uri: https://example3.com/api/clients
          predicates:
            - Path=/api/clients/**
            - Host=example3.com
            - Header=X-Custom-Header, SomeValue
          filters:
            - RewritePath=/api/clients/(?<segment>.*), /$\{segment}
            - AddRequestHeader=X-Another-Header, AnotherValue
        - id: reports_route
          uri: https://example3.com/reports
          predicates:
            - Path=/reports/**
            - Method=POST
          filters:
            - AddRequestHeader=X-Custom-Header, CustomValue
            - SetPath=/new-path
```

En este ejemplo, se agregaron predicados de combinación como `Path`, `Method`, `Host` y `Header` en las rutas. También se agregó un filtros adicionales como `SetPath`:

1. La ruta `users_route` coincide con el predicado `Path=/api/users/**` y `Method=GET`. Redirige las solicitudes a `https://example.com/users`. El filtro `RewritePath` se utiliza para modificar la ruta de la solicitud.

2. La ruta `clients_route` coincide con los predicados `Path=/api/clients/**`, `Host=example3.com` y `Header=X-Custom-Header, SomeValue`. Redirige las solicitudes a `https://example3.com/api/clients`. Los filtros `RewritePath` y `AddRequestHeader` se utilizan para modificar la ruta de la solicitud y agregar una cabecera adicional.

3. La ruta `reports_route` coincide con los predicados `Path=/reports/**` y `Method=POST`. Redirige las solicitudes a `https://example3.com/reports`. El filtro `AddRequestHeader` se utiliza para agregar una cabecera personalizada a la solicitud. Además, se utiliza el filtro `SetPath` para establecer una nueva ruta en la solicitud.

