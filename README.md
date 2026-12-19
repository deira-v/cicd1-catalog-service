CatalogService

Port: 8081

Order Repo: https://github.com/deira-v/cicd1-order-service

Endpoints: localhost:8081/swagger-ui/index.html 

## Lab 9 – Mockito and MockMvc

### Running the tests

Run `mvn clean test` to execute the test suite.

Four Mockito service tests and four MockMvc controller tests were implemented.

### Reflection questions

**1. What is the difference between @Mock and @MockitoBean?**

@Mock creates a mock object for a unit test. @MockitoBean replaces a Spring-managed bean with a mock in the application context.

**2. Why does ProductServiceTest mock two repositories?**

ProductService depends on ProductRepository and CategoryRepository. 
Mocking both allows the service logic to be tested independently without accessing a database.

**3. Why is an HTTP 200 assertion alone insufficient?**

HTTP 200 only confirms that the request was successful. Checking the JSON response ensures that the correct product data is returned.

**4. Why does the unknown-category test verify that save() is never called?**

It ensures that a product with an invalid category is rejected and is not saved to the database.

**5. Would these tests detect an incorrect JPQL JOIN?**

No, because the repositories are mocked and the actual JPQL queries are not executed. 
A JPA integration test using @DataJpaTest and a test database would be required. 
During this lab, a mismatch between the JPQL parameter minprice and minPrice was identified, which the Mockito tests did not detect.