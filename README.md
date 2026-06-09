# Пример интеграционного теста

````shell
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64
````

````shell
./mvnw spring-boot:run
````

````shell
http :8080/rest/employee
````

Для тестов выполнить (сам проект запускать не нужно!):

````shell
./mvnw test
````

EmployeeControllerTest.java:

````java
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@TestPropertySource(locations = "classpath:test.properties")
@Sql({ "classpath:init-data.sql" })
public class EmployeeControllerTest {
````

# Spring Boot RESTful Web Services Integration Testing example #

An example of Integration Testing of RESTful Web Services using Spring Boot’s test framework support. 
It uses @SpringBootTest annotation to load an EmbeddedWebApplicationContext and provide a real servlet environment. 
The in-memory database is used to perform database operations. 

### Related Article ###

Refer [RESTful Web Services Integration Testing with Spring Boot](http://www.bytestree.com/spring/restful-web-services-integration-testing-spring-boot/) for detailed article.

### Technology Stack ###

- Spring Boot 1.4.1.RELEASE
- Spring Data JPA
- Database – PostgreSQL, HSQLDB
- JDK 8


