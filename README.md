# Пример интеграционного теста

Тестируется REST API с помощью библиотеки __org.springframework.boot.test.web.client.TestRestTemplate__.

Java 8:

````shell
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64
````

Запуск проекта:

````shell
./mvnw spring-boot:run
````

Проверка работоспособности:

````shell
http :8080/rest/employee
````

Проведение __интеграционных тестов (сам проект запускать не нужно!)__:

````shell
./mvnw test
````

Пример настройки __интеграционного__ теста EmployeeControllerTest.java:

````java
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@TestPropertySource(locations = "classpath:test.properties")
@Sql({ "classpath:init-data.sql" })
public class EmployeeControllerTest {
````

В тесте настраиваются тестовые данные с помощью __init-data.sql__ 
и используется __test.properties__ вместо __application.properties__.

Тестирование происходит на реальном __postgresql__ сервере.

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


