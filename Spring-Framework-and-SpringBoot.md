- [0. Reference](#0-reference)
- [1. Dependency Injection](#1-dependency-injection)
  - [1.0 Concepts](#10-concepts)
  - [1.1 Three steps to configure DI](#11-three-steps-to-configure-di)
  - [1.2 Autowiring](#12-autowiring)
  - [1.3 Field, constructor, and setter injection](#13-field-constructor-and-setter-injection)
  - [1.4 Bean Scopes](#14-bean-scopes)
  - [1.5 Bean lifecycle](#15-bean-lifecycle)
  - [1.6 Component, Repository, Service, Controller](#16-component-repository-service-controller)
- [2. Unit testing](#2-unit-testing)
- [3. Spring Boot](#3-spring-boot)
  - [3.1 What is Spring Boot](#31-what-is-spring-boot)
  - [3.2 Auto configuration](#32-auto-configuration)
  - [3.3 Spring Boot starters](#33-spring-boot-starters)
  - [3.4 Spring Boot Actuator](#34-spring-boot-actuator)
  - [3.5 Spring Boot developer tools](#35-spring-boot-developer-tools)
- [4. AOP](#4-aop)
  - [4.1 Terminologies](#41-terminologies)
  - [4.2 Declaring pointcut](#42-declaring-pointcut)
  - [4.3 Declaring advice](#43-declaring-advice)
  - [4.4 Behind the scenes](#44-behind-the-scenes)
  - [4.5 Advanced topics](#45-advanced-topics)
- [5. Spring JDBC & JPA](#5-spring-jdbc--jpa)
- [6. RESTful service](#6-restful-service)

## 0. Reference  

* About Spring...   
  * [Spring Framework Documentation](https://spring.io/projects/spring-framework#learn)  
  * [Spring framework architecture](https://www.tutorialspoint.com/spring/spring_architecture.htm)  
  * [A Spring online tutorial](https://www.tutorialspoint.com/spring/index.htm)  
* About web dev...
  * [REST API tutorial](https://restfulapi.net/) - probably everything to know as a beginner   
* Code content  
  * tutorialspoint: Spring demo following [this online tutorial](https://www.tutorialspoint.com/spring/index.htm), using only Spring Core, Spring Context, etc (NO Spring Boot)  
  * level1: Spring basis - DI, autowiring, bean scope, proxy, etc.  
  * level2: Unit tesing with JUnit and Mockito  
  * level3: Spring Boot Actuator and Spring Boot Developers Tools  
  * level4: Spring AOP  
  * level5: Spring JPA, JDBC, Spring Data  
  * level6: A RESTful service demo  

## 1. Dependency Injection  

### 1.0 Concepts  

1. [IOC and IOC container](https://www.liaoxuefeng.com/wiki/1252599548343744/1282381977747489)  
Spring Framework implements two types of IOC containers: BeanFactory and ApplicationContext  
[BeanFactory vs ApplicationContext](https://stackoverflow.com/a/34890503/11402486)  

2. CDI (Contexts and Dependency Injection): CDI is a standard dependency injection framework included in Java EE. [Is CDI a replacement of Spring?](https://stackoverflow.com/a/5974145/11402486)  

### 1.1 Three steps to configure DI  

* Declaring beans using the annotation `@Component` (or `@Repository`, `@Service`, `@Controller`).
* Declaring dependencies using the annotation `@Autowired`.
* Tell Spring where to scan beans: Spring Boot automatically scans the package where the main application class belongs to. To specify packages to scan, use `@ComponentScan`.  

### 1.2 Autowiring  

* [Spring autowiring](https://www.baeldung.com/spring-autowire)  
* [Autowiring byName, byType, constructor](https://www.concretepage.com/spring/spring-bean-autowire-byname-bytype-constructor-and-default-example)  
* [`@Primary`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/Primary.html) and [`@Qualifier`](https://www.baeldung.com/spring-autowire#1-autowiring-by-qualifier)  

### 1.3 Field, constructor, and setter injection  

[Spring Dependency Injection – Field vs Setter vs Constructor Injection](https://www.amitph.com/spring-field-setter-constructor-injection/)  

### 1.4 Bean Scopes  

**Bean Scopes**  

* [Spring doc: Bean scopes](https://docs.spring.io/spring/docs/3.0.0.M3/reference/html/ch04s04.html)  
* [Quick Guide to Spring Bean Scopes](https://www.baeldung.com/spring-bean-scopes)  
* [`@Scope` annotation](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/Scope.html)  

**Scoped proxy**  

* [Scoped proxy mode](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/ScopedProxyMode.html)  
* Diving deep  
  * [Java reflection](https://www.liaoxuefeng.com/wiki/1252599548343744/1264799402020448)  
  * [Java dynamic proxy](https://www.liaoxuefeng.com/wiki/1252599548343744/1264804593397984)  
  * [JDK dynamic proxy vs CGLib](https://stackoverflow.com/questions/10664182/what-is-the-difference-between-jdk-dynamic-proxy-and-cglib)  
  * [INTERFACES vs TARGET_CLASS scoped proxy mode](https://stackoverflow.com/a/21762454/11402486)  

### 1.5 Bean lifecycle  

* [Spring - bean lifecycle](https://www.tutorialspoint.com/spring/spring_bean_life_cycle.htm)  
* [Spring `PostConstruct` and `PreDestroy` annotations](https://www.baeldung.com/spring-postconstruct-predestroy)  

### 1.6 Component, Repository, Service, Controller  

[What is the difference between these four annotations?](https://stackoverflow.com/questions/6827752/whats-the-difference-between-component-repository-service-annotations-in)  

## 2. Unit testing  

[JUnit](https://junit.org/junit5/) is the tool for writing Java unit tests.  

Regarding testing Spring applications, there are two typical scenarios:  

1. Launching the application context and test beans. Example: [testing the web layer](https://spring.io/guides/gs/testing-web/)  
2. Completely discarding the Spring context and test the code as a usual class; mocking dependencies using [Mockito](https://site.mockito.org)  

## 3. Spring Boot  

### 3.1 What is Spring Boot  

Spring Boot enables:  

1. Building production-ready applicatiosn quickly  
   * starter
   * auto configuration (Web, JPA, validation, logging, ...)
2. Providing common non-functional features:  
   * embedded servers (Tomcat, Jetty, Undertow)
   * metrics
   * health checks
   * externalized configuration

Spring Boot is NOT:  

* code generstion
* an application server
* a web server

What problems do Spring and Spring Boot solve?  
Read this: [Spring Boot vs Spring MVC vs Spring - How do they compare?](https://www.springboottutorial.com/spring-boot-vs-spring-mvc-vs-spring)  

### 3.2 Auto configuration  

[What is auto configuration](https://www.springboottutorial.com/spring-boot-auto-configuration)  

### 3.3 Spring Boot starters  

[List of Spring Boot starters](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#using-boot-starter)  

### 3.4 Spring Boot Actuator  

[Spring Boot Actuator: Production-ready Features](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#production-ready)  

[Spring Boot Actuator Web API](https://docs.spring.io/spring-boot/docs/current/actuator-api/html/)  

### 3.5 Spring Boot developer tools  

[doc: Spring Boot developer tools](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#using-boot-devtools)  

## 4. AOP  

[Spring AOP brief summary](https://www.tutorialspoint.com/spring/aop_with_spring.htm)  
[Spring AOP official doc](https://docs.spring.io/spring/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html)  

### 4.1 Terminologies  

```
@Aspect
@Configuration
public class BeforeAspect {

    private Logger logger = LoggerFactory.getLogger(this.getClass());

    @Before("execution(* learn.spring.level3.business.*.*(..))")
    public void before(JoinPoint joinePoint) {
        this.logger.info("beforeAnyBusinessLogic: {}", joinePoint.getSignature());
    }
}
```

* The class `BeforeAspect` is an **aspect**.  
* The kind of methods to be intercepted are called **pointcut** (i.e. "execution(* learn.spring.level3.business.*.*(..))")  
* One specific point where the aspect is plugged-in is a **join point**. Pointcut is a set of join points.  
* The action to take (i.e. the `before()` method) is an **advice**  
* The Spring framework performs **weaving** to ensure the advices are executed at the right points.  
> Weaving is the process of linking aspects with other application types or objects to create an advised object. This can be done at compile time, load time, or at runtime.

### 4.2 Declaring pointcut  

* `within(com.learn.spring.aop..*)`: all methods within package `com.learn.spring.aop` (sub-packages included).  
* `execution(* com.learn.spring.aop.*.*(..))`: any return type, within package `com.learn.spring.aop`, any class, any method, any args  
* `execution(* com.learn.spring..*.*(..))`: any return type, **within any sub-packages of** `com.learn.spring`, any class, any method, any args  
* `execution(String com.learn.spring.aop.*.*(..))`: **returning String**, within package `com.learn.spring.aop`, any class, any method, any args  
* `execution(* com.learn.spring.aop.*.*(String))`: any return type, within package `com.learn.spring.aop`, any class, any method, **with one String arg**  
* `execution(* com.learn.spring.aop.*.*(String, ..))`: any return type, within package `com.learn.spring.aop`, any class, any method, **with the first arg as String and any other args**  
* `bean(*dao*)`: any method called on beans whose name matchs "\*dao\*".  
* `@annotation(com.learn.spring.aop.someAnnotationName)`  

For a complete syntax guide, read [The AspectJ Language - Join Points and Pointcuts](https://www.eclipse.org/aspectj/doc/released/progguide/language-joinPoints.html) and [AspectJ Quick Reference - Pointcuts](https://www.eclipse.org/aspectj/doc/released/progguide/quick.html). However, note that [not all pointcut designators in AspectJ are supported by Spring](https://docs.spring.io/spring/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html#aop-pointcuts-designators).  

[Here are more examples of declaring pointcut in Spring AOP](https://docs.spring.io/spring/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html#aop-pointcuts-examples)  

### 4.3 Declaring advice  

1. [Binding - Passing parameters to advice](https://docs.spring.io/spring/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html#aop-ataspectj-advice-params-passing)  

> The runtime args(`args`), proxy object(`this`), target object(`target`), and annotations(`@within`, `@target`, `@annotation`, `@args`) can all be bound.  

2. [Spring AOP can handle generics used in class declarations and method parameters](https://docs.spring.io/spring/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html#aop-ataspectj-advice-params-generics)  

### 4.4 Behind the scenes  

[Proxying mechanisms](https://docs.spring.io/spring/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html#aop-proxying)  

### 4.5 Advanced topics  

1. What kind of methods are intercepted (can be matched by pointcut definitions)?

> Due to the proxy-based nature of Spring’s AOP framework, calls within the target object are by definition not intercepted. For JDK proxies, only public interface method calls on the proxy can be intercepted. With CGLIB, public and protected method calls on the proxy will be intercepted, and even package-visible methods if necessary. However, **common interactions through proxies should always be designed through public signatures.**  

2. As is mentioned before, Spring AOP doesn't have full support for AspectJ functionalities.  

> If your interception needs include method calls or even constructors within the target class, consider the use of [Spring-driven native AspectJ weaving](https://docs.spring.io/spring/docs/4.3.15.RELEASE/spring-framework-reference/html/aop.html#aop-aj-ltw) instead of Spring’s proxy-based AOP framework. This constitutes a different mode of AOP usage with different characteristics, so be sure to make yourself familiar with weaving first before making a decision.  

## 5. Spring JDBC & JPA  

[Spring JDBC tutorial](https://www.baeldung.com/spring-jdbc-jdbctemplate)  

https://www.perfomatix.com/hibernate-vs-mybatis/

## 6. RESTful service  

Reference: [Official tutorial: Building REST services with Spring](https://spring.io/guides/tutorials/rest/)  

1. Post request: return HTTP status code and URI location  

```
@PostMapping("/users")
public ResponseEntity<Object> createUser(@RequestBody User user) {
    User savedUser = service.save(user);
    
    URI location = ServletUriComponentsBuilder
        .fromCurrentRequest()
        .path("/{id}")
        .buildAndExpand(savedUser.getId())
        .toUri();
    
    return ResponseEntity.created(location).build();
}
```

What will happen:  
* The client will be acknowledged with the HTTP status code *201 Created*.  
* (Suppose the new user's id is 4.) Within the response header, there is field `Location: http://localhost:8080/users/4`.  

2. Customizing exception handlers

[Check the code here](https://github.com/SaoYan/Learning_Fullstack/tree/master/SpringFramework/level6/src/main/java/learn/spring/level6/Exception)  

3. Adding validation to RESTful service  

[Check this commit](https://github.com/SaoYan/Learning_Fullstack/commit/2c036e440d329b29c939ea8a32051e62e09730cf)

4. Hypermedia as the Engine of Application State (HATEOAS)

[Check this commit](https://github.com/SaoYan/Learning_Fullstack/commit/e2e9e1092f73b903adba1bdcc78de5bef426f35e)  

[Here is another example of HATEOAS.](https://spring.io/guides/tutorials/rest/) Refer to the section "Building links into your REST API".

5. Internationalization

6. Content negotiation

What if the client what to use XML instead of JSON format?
jackson is auto configured by SpringBoot to map objects to JSON. To support XML, we need another dependency: jackson-dataformat-xml

7. Swagger - auto generation of RESTful service documentation  

Check these two commits:
* [Using Swagger to generate documentation](https://github.com/SaoYan/Learning_Fullstack/commit/e2f9561d1e18c2db3f8f239b165675f791a4d86c)  
* [Enhancing documentation](https://github.com/SaoYan/Learning_Fullstack/commit/b767168dc930e0edc691e3692d89a222be5c7b27)  

8. Actuator + explore in HAL browser

9. Filtering

What if you would "hide" some fields in the JSON response (e.g. cannot give some info to unauthorized users).

* Static filtering: `@@JsonIgnore`, `@JsonIgnoreProperties`.
* Dynamic filtering

[Check this commit](https://github.com/SaoYan/Learning_Fullstack/commit/95f29854dc81676ba62bc821ec829e3dd9ab2253)  

10. Versioning

[Four REST API Versioning Strategies](https://www.xmatters.com/blog/devops/blog-four-rest-api-versioning-strategies/)  

11. Basic authentication using Spring Security

12. Using JPA

Check these commits:
* [Using JPA](https://github.com/SaoYan/Learning_Fullstack/commit/b3179cc39eeb0c07d1fea67ae653fc6b8ad8cf99) 
* [Adding many-to-one mapping](https://github.com/SaoYan/Learning_Fullstack/commit/2742905adb05b2437f3615e84b416754dfc6643a)  

**Note**: Spring Security will block access to H2 database console, so disable Spring Security for developing.  

13. RESTful service best practice guide  
* Consumers first
  * When designing URIs, think from the perspective of consumers.  
  * Provide clear API documentations.  
* Make the best use of HTTP
  * Use the proper request method (GET/POST/PUT/DELETE/...)  
  * Send proper response
    * 200 - SUCCESS
    * 201 - CREATED
    * 400 - BAD REQUEST
    * 401 - UNAUTHORIZED
    * 404 - RESOURCE NOT FOUND
    * 500 - SERVER ERROR
    * ... ...
* No confidential info in URI  

Read more: 
* [Richardson Maturity Model](https://restfulapi.net/richardson-maturity-model/)  
* [REST Architectural Constraints](https://restfulapi.net/rest-architectural-constraints/)  