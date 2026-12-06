# Spring Boot Code Review: Identifying Errors and Fixes

- **Name:** Jubayer Ahmed
- **ID:** IT24027
- **Course:** Software Engineering and Project Management

---

## Overview

This document contains all 10 questions of the Spring Boot exercise. Each question has code with one or more errors. For every question: the question, the errors found, how to fix them, and the corrected solution.

**Topics:** Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API

**Total:** 10 questions x 0.5 points = 5 points

---

## Q1. Framework Basics (Main Class)

**Question:**
```java
package com.example.demo;

public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class);
    }
}
```
*Task: Find the errors. Why will this app fail to start as a Spring Boot application?*

**Errors:**
1. `@SpringBootApplication` is missing, so there is no auto-configuration or component scanning.
2. Imports for `SpringApplication` and `@SpringBootApplication` are missing (compile error).
3. `args` is not passed to `run()`. This compiles, but command-line arguments never reach Spring.

**How to fix:** Add `@SpringBootApplication` (it combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`), add the imports, and pass `args`.

**Solution:**
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Annotation: Stereotypes

**Question:**
```java
@Repository
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```
*Task: Identify the annotation misuse and why OrderRepository cannot be injected. How to fix?*

**Errors:**
1. `OrderService` uses `@Repository`, but it is a business-logic class, so it should be `@Service`.
2. `OrderRepository` has no stereotype annotation, so it is not a Spring bean and cannot be injected. Startup fails with `UnsatisfiedDependencyException` caused by `NoSuchBeanDefinitionException`.
3. Field injection with `@Autowired` is discouraged (hard to test, hides dependencies).

**How to fix:** Use `@Service` on the service, add `@Repository` to `OrderRepository`, and use constructor injection.

**Solution:**
```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency Injection

**Question:**
```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    public PaymentService() {
        gateway.init();
    }
}
```
*Task: What runtime error occurs, and why? Give TWO ways to fix it.*

**Errors:**
1. `NullPointerException`: Spring runs the constructor first and injects fields afterward, so `gateway` is `null` inside the constructor.
2. `PaymentGateway` must itself be a bean (`@Component` or similar), otherwise injection fails with `NoSuchBeanDefinitionException`.

**How to fix:** Either use constructor injection, or move the init call into a lifecycle callback that runs after injection.

**Solution 1: Constructor injection**
```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Solution 2: `@PostConstruct`**
```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Question:**
```java
public interface Notifier { void send(String msg); }

@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}

@Component
public class SmsNotifier implements Notifier {
    public void send(String msg) { /* sms */ }
}

@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(Notifier notifier) {
        this.notifier = notifier;
    }
}
```
*Task: What exception is thrown at startup? Explain the cause and provide TWO fixes.*

**Errors:**
1. `NoUniqueBeanDefinitionException` at startup: two beans of type `Notifier` exist, and Spring cannot choose one.
2. `AlertService` has no method that uses `notifier` (not an error, just incomplete).

**How to fix:** Tell Spring which bean to use, with `@Primary` on one implementation or `@Qualifier` at the injection point.

**Solution 1: `@Primary`**
```java
@Component
@Primary
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}
```

**Solution 2: `@Qualifier`**
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

---

## Q5. IoC: Bean Configuration

**Question:**
```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}

@Service
public class ReportService {
    public void run() {
        DataSource ds = new AppConfig().dataSource();
        // use ds
    }
}
```
*Task: Explain what violates the IoC principle here, and how to correct it. Why might this create multiple instances / bypass the container?*

**Errors:**
1. `new AppConfig()` creates the object manually, bypassing the container. This violates IoC, where the container creates and manages objects.
2. A manually created `AppConfig` is not the Spring-managed CGLIB proxy, so the singleton guarantee of `@Bean` is lost. Each call builds a new `HikariDataSource` (a new connection pool), leaking resources.
3. `new HikariDataSource()` has no configuration (URL, username, password, pool settings).

**How to fix:** Let Spring inject the `DataSource` bean, and configure the data source properly.

**Solution:**
```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
        config.setUsername("user");
        config.setPassword("pass");
        return new HikariDataSource(config);
    }
}

@Service
public class ReportService {
    private final DataSource ds;

    public ReportService(DataSource ds) {
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```

---

## Q6. JPA: Entity Mapping

**Question:**
```java
@Entity
public class Student {

    private Long id;
    private String name;

    @Column(name = "email")
    private String email

    public Student() {}
}
```
*Task: Find AT LEAST THREE errors (syntax and JPA-related). How to fix?*

**Errors:**
1. No `@Id` on `id`, so the entity has no primary key and JPA fails at startup.
2. Missing semicolon after `private String email` (syntax error).
3. Missing imports for `@Entity`, `@Column`, `@Id` (`jakarta.persistence.*`, or `javax.persistence.*` on older versions).
4. No `@GeneratedValue` for an auto-generated id, and no getters/setters.

**How to fix:** Add `@Id` (and `@GeneratedValue`), the semicolon, the imports, and getters/setters.

**Solution:**
```java
import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA: Repository

**Question:**
```java
@Repository
public class StudentRepository extends JpaRepository<Student> {

    List<Student> findByNameAndAge(String name);
}
```
*Task: Identify the errors (consider: class vs. interface, generics, derived query method parameters). Rewrite correctly.*

**Errors:**
1. `class` must be an `interface`. Spring Data generates the implementation, and a class cannot `extend` an interface.
2. `JpaRepository<Student>` is missing the second generic (ID type): it needs `<Student, Long>`.
3. `findByNameAndAge(String name)` has one parameter, but the method name needs two (`name` and `age`).
4. `Student` must have an `age` property, or the derived query fails at startup.
5. `@Repository` is unnecessary on Spring Data interfaces.

**How to fix:** Make it an interface, give two generic types, add the `age` parameter, and remove `@Repository`.

**Solution:**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Question:**
```java
public List<String> getNames(String city) throws SQLException {
    Connection conn = DriverManager.getConnection(url, user, pass);
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery(
        "SELECT name FROM users WHERE city = '" + city + "'");

    List<String> names = new ArrayList<>();
    while (rs.next()) {
        names.add(rs.getString("name"));
    }
    return names;
}
```
*Task: Identify TWO major problems (security and resource management). Rewrite using safe practices (or Spring's JdbcTemplate).*

**Errors:**
1. **SQL injection:** concatenating `city` into the SQL lets an attacker inject SQL (e.g. `' OR '1'='1`).
2. **Resource leak:** `Connection`, `Statement`, and `ResultSet` are never closed.

**How to fix:** Use a `PreparedStatement` with a `?` placeholder and close everything with try-with-resources, or use `JdbcTemplate`.

**Solution 1: Plain JDBC**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**Solution 2: JdbcTemplate**
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## Q9. REST API: Controller

**Question:**
```java
@Controller
@RequestMapping("/api/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/{id}")
    public User getUser(Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(User user) {
        return userService.save(user);
    }
}
```
*Task: Find the errors. Why will GET /api/users/5 and POST /api/users (JSON body) not behave as expected?*

**Errors:**
1. `@Controller` instead of `@RestController`: return values are treated as view names, not written as JSON.
2. `getUser(Long id)` has no `@PathVariable`, so `{id}` from `/api/users/5` is not bound (Spring treats `id` as a query parameter, so it is `null`).
3. `create(User user)` has no `@RequestBody`, so the JSON body is not deserialized (Spring tries form-data binding instead, leaving fields empty).
4. Field injection is discouraged; use constructor injection.

**How to fix:** Use `@RestController`, add `@PathVariable` and `@RequestBody`, and use constructor injection.

**Solution:**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Question:**
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    @Autowired
    private ProductRepository repo;

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id).get();
    }

    @PostMapping("/delete/{id}")
    public String delete(@PathVariable Long id) {
        repo.deleteById(id);
        return "deleted";
    }
}
```
*Task: Identify THREE design/code problems (hint: Optional handling, HTTP method/URI convention, response status codes). Rewrite properly.*

**Errors:**
1. **Optional handling:** `findById(id).get()` throws `NoSuchElementException` when nothing is found, which becomes a 500 error. It should be a 404.
2. **HTTP method/URI convention:** deleting with `POST /delete/{id}` puts the verb in the URI. Use `DELETE /api/products/{id}`.
3. **Status codes:** returning the string `"deleted"` with 200 is poor design. Return `204 No Content` on success and `404 Not Found` if the product does not exist.
4. Field injection is discouraged (minor).

**How to fix:** Handle the Optional with `map`/`orElse` (or `orElseThrow`), use `@DeleteMapping`, and return `ResponseEntity` with proper status codes.

**Solution:**
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)
                   .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## Files

- `spring_boot_answers.pdf`: PDF version of the answers
- `README.md`: this file
