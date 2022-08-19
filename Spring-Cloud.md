- [Overview](#overview)
- [Notes & Learning materials](#notes--learning-materials)
  - [Eureka](#eureka)
  - [Zuul](#zuul)
    - [Reading materials](#reading-materials)
    - [How to execute requests through Zuul API gateway](#how-to-execute-requests-through-zuul-api-gateway)
    - [ZuulProxy & ZuulServer](#zuulproxy--zuulserver)
    - [Sensitive headers & ignored headers](#sensitive-headers--ignored-headers)
    - [Management Endpoints](#management-endpoints)

## Overview

Challenges of microservice arthitecture and Spring Cloud solutions.

* Centralized configuration management  
  * Spring Cloud Config Server
* Dynamic scaling
  * Eureka naming server: service registration and discorvery
  * Ribbon: client-side load balancing
  * Feign: declarative web service client
* "Shared" component of microservices (authentication, rate limits, fault tolerance, etc.)
  * Zuul: API gateway
* Visibility and monitoring (when error occurs, need to know which part goes wrong)
  * Zipkin distributed tracing
* Fault tolerance
  * Hystrix

Architecture diagram  

<img src="assets/diagram.png" alt="diagram" width="500">  
<br>
<img src="assets/load_balancing.png" alt="loading balancing" width="500">  

## Notes & Learning materials  

### Eureka

* [Eureka official wiki](https://github.com/Netflix/eureka/wiki)  
* [Spring Cloud Netflix Eureka - The Hidden Manual](https://blog.asarkar.com/technical/netflix-eureka/)  

### Zuul

#### Reading materials  

* [Zull official doc](https://docs.spring.io/spring-cloud-netflix/docs/2.2.5.RELEASE/reference/html/#router-and-filter-zuul)  
* [Official tutorial - Routing and Filtering](https://spring.io/guides/gs/routing-and-filtering/)  

#### How to execute requests through Zuul API gateway  

Option 1: 

Suppose the Zuul service runs at `http://localhost:8765`; the normal request to the service `<APP_NAME>` is `http://localhost:8080/<REQUEST_URI>`  

The request endpoint for executing through API gateway is  

```
http://localhost:8765/<APP_NAME>/<REQUEST_URI>
```

Option 2:

In application.properties of Zuul service:

```
zuul.routes.<APP_NAME>=/<SOME_PATH>/**
```

This means that all calls to `http://localhost:8765/<SOME_PATH>` will be routed to service `<APP_NAME>`. Note that "/**" is required in the above config.

#### ZuulProxy & ZuulServer  

[Official doc](https://docs.spring.io/spring-cloud-netflix/docs/2.2.5.RELEASE/reference/html/#enablezuulproxy-vs-enablezuulserver)  

> Spring Cloud Netflix installs a number of filters, depending on which annotation was used to enable Zuul. `@EnableZuulProxy` is a superset of `@EnableZuulServer`. In other words, `@EnableZuulProxy` contains all the filters installed by `@EnableZuulServer`. The additional filters in the “proxy” enable routing functionality. If you want a “blank” Zuul, you should use `@EnableZuulServer`.  

#### Sensitive headers & ignored headers  

Sensitive headers: [official doc](https://docs.spring.io/spring-cloud-netflix/docs/2.2.5.RELEASE/reference/html/#cookies-and-sensitive-headers)  
Ignored headers: [official doc](https://docs.spring.io/spring-cloud-netflix/docs/2.2.5.RELEASE/reference/html/#ignored-headers)  

[What's the difference?](https://stackoverflow.com/questions/52969115/whats-the-difference-between-zuul-ignoredheaders-and-zuul-sensitiveheaders)  

> Sensitive headers refer to the headers that are too sensitive to be passed on to the downstream applications. By default, Zuul considers Cookie,Set-Cookie,Authorization to be sensitive and doesn't pass those around. You can add/remove headers to this as per the security requirements.
>
> * Usage: The principal idea is to prevent data leakage.
> * Possible Application: When Zuul connects to an external downstream application, sensitive headers such as Authorization token should not be sent to external services.
>
> Ignored headers are the headers that are totally ignored once traffic reaches Zuul. In other words, Zuul ignores such headers when sending traffic to downstream and ignores such headers from the response of the downstream services too.
>
> * Usage: The principal idea is to remove specific headers.
> * Possible Application: Zuul can function as an anonymizer between 2 parties and totally ignore headers that might give away data about a system.

#### Management Endpoints  

By default, if you use `@EnableZuulProxy` with the Spring Boot Actuator, you enable two additional endpoints: routes, filters