### 1. Libraries
The following libraries should be used for Unit testing:
 - Runner - [JUnit5](https://junit.org/junit5/docs/current/user-guide/#overview)  
 - Mocking - [Mockito](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)
 - Spring REST - [Spring MockMVC](https://spring.io/guides/gs/testing-web/) 
 - Assertion - [AssertJ](https://assertj.github.io/doc/)

### 2. Test File Names
Testing file should be named as code file with suffix Test:
<em>UserService.java -> UserService<strong>Test</strong>.java </em>

### 3. Method names
  Method names must match the template:
  <strong>Should_ExpectedBehavior_When_StateUnderTest</strong>

### 4. Best Practices for test case writing
- Test case should be readable
- Method should have comment separators: **// Given/When/Then**
- The name of the method should be matching the template (_**see point 3.**_)
- Each of the method should have only one assertion
- Make each test independent of all the others
- Plan first unit tests functionalities that have fewer dependencies
- Avoid skipping test cases with the usage of **@Disabled** without any reason
- Maintain proper order of parameter _(**expected**, **actual**)_ in assertions
- Do not make unit tests for setting or configuration
- Do not print anything out in unit tests
- Avoid using static members inside the test class, if needed then re-initialize on each test case
- Run tests cases in-memory and use Mockito for mocking services, repository, etc.
- Do not use annotation **@SpringBootTest** in Unit tests
- To better test the class use **_Constructor Injection_** over the **@Autowired** annotation 
    ``` 
  @Service
  @RequiredArgsConstructor
  public class RegisterUseCase {
      private final UserRepository userRepository;
    
      public User registerUser(User user) {
          user.setRegistrationDate(LocalDateTime.now());
          return userRepository.save(user);
      }
  }
  ```
- To test particular test case for multiple parameter values then write test case as **@ParameterizedTest**
- Use **@Before** and **@After** or **@BeforeAll** or **@AfterAll** test method for Initialization and close the dependencies of test method.

### 5. Useful links
Unit testing:
- https://reflectoring.io/unit-testing-spring-boot/
- https://thepracticaldeveloper.com/write-bdd-unit-tests-with-bddmockito-and-assertj/
- https://reflectoring.io/unit-testing-spring-boot/
- https://www.vogella.com/tutorials/JUnit/article.html
- https://www.baeldung.com/tag/assertj

Mocking:
- https://reflectoring.io/spring-boot-mock/
- https://howtodoinjava.com/spring-boot2/testing/spring-boot-mockmvc-example/
- https://www.springboottutorial.com/java-unit-testing-frameworks-with-examples-junit-mockito
- https://www.toptal.com/java/a-guide-to-everyday-mockito

Best practices:
- https://howtodoinjava.com/best-practices/unit-testing-best-practices-junit-reference-guide/
- https://facingissuesonit.com/2021/05/21/junit-best-practices/
- https://www.baeldung.com/java-unit-testing-best-practices
- https://medium.com/@ketannabera/junit-and-mockito-best-practices-dos-and-don-ts-9b29ce38abff
