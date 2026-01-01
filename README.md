# SonarQube Local - Code Quality Analysis

A Java project demonstrating code quality analysis using SonarQube, JUnit, and JaCoCo for test coverage.

## Features

- **Code Quality Analysis**: Integration with SonarQube for continuous code inspection
- **Test Coverage**: JaCoCo plugin configured for code coverage reporting
- **Unit Testing**: JUnit 5 tests with comprehensive test cases
- **Maven Build**: Automated build and test execution

## Technologies

- Java 17
- Maven
- JUnit 5
- JaCoCo
- SonarQube

## Project Structure

```
.
├── pom.xml
├── src/
│   ├── main/java/com/example/tp/
│   │   ├── DateUtils.java
│   │   └── StringTools.java
│   └── test/java/com/example/tp/
│       ├── DateUtilsTest.java
│       └── StringToolsTest.java
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/OsamaMansouri/SonarQube-local.git
cd SonarQube-local
```

2. Ensure you have Java 17 and Maven installed

3. Build the project:
```bash
mvn clean verify
```

4. Generate test coverage report:
```bash
mvn jacoco:report
```

5. Run SonarQube analysis:
```bash
mvn clean verify sonar:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.projectKey=sonarqube-local \
  -Dsonar.login=YOUR_TOKEN
```

## Running Tests

```bash
mvn test
```

## Coverage Reports

After running `mvn verify`, coverage reports are generated in `target/site/jacoco/index.html`
