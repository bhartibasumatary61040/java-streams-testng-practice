project:
  name: java-streams-testng-practice
  language: Java
  type: Test Practice Project

description: >
  A practice repository to explore and implement Java Stream API
  operations and write TestNG test cases to validate the logic.
  This project helps sharpen skills in Java functional programming
  and structured testing frameworks.

features:
  - Practice Java Stream operations (filter, map, collect, etc.)
  - Write TestNG tests for stream logic
  - Use testng.xml to organize and run tests
  - Understand how to use annotations like @Test, @BeforeMethod, @AfterMethod

tech_stack:
  - Java 8 or higher
  - TestNG framework for testing
  - Maven for build and dependency management

project_structure:
  - pom.xml : Maven build file
  - testng.xml : TestNG suite configuration
  - src/test/java/stream : Java test classes practicing streams

how_to_run:
  steps:
    - Clone the repository
    - Open in IDE (IntelliJ / Eclipse / VS Code)
    - Run tests using testng.xml or `mvn test`

learning_outcomes:
  - Learn Java Stream API and lambda expressions :contentReference[oaicite:1]{index=1}
  - Practice data processing using streams
  - Understand TestNG annotations and test structuring :contentReference[oaicite:2]{index=2}
  - Execute test suites using Maven

future_enhancements:
  - Add more complex stream test scenarios
  - Include parameterized TestNG tests using @DataProvider
  - Add reports for test results
  - Practice performance testing of stream operations

author: Bharti Basumatary
