# Budget Service Microservice
A Spring Boot microservice that allows users to manage budgets as part of a personal finance management application.

---
# Features
- RESTful APIs for creating and retrieving budgets

- H2 in-memory database with Spring Data JPA

- OpenAPI (Swagger) documentation for easy API exploration

- Postman collection for local API testing

- API-First design principle (OpenAPI contract in resources)

- Easily extendable/service-oriented project structure


---
# Project Structure
budget-service/
├── src/
│   ├── main/
│   │   ├── java/com/example/
│   │   │     ├── controller/
│   │   │     ├── model/
│   │   │     ├── repository/
│   │   │     ├── config/
│   │   │     └── BudgetServiceApplication.java
│   │   └── resources/
│   │         ├── application.properties
│   │         └── budget.yaml
├── postman/budget-service.postman_collection.json
├── pom.xml
└── README.md

---
# Getting Started
Prerequisites
Java 17+

Maven 3.5+

(Port 9090 used by default; can be changed in application.properties)

---
# Build and Run
1. Clone the repository

    git clone https://github.com/raviclalwani/budget-service.git

    cd budget

2. Build the project 
   - mvn clean install

3. Run the application 
   - ./mvn spring-boot:run

---
# API Documentation
 - Swagger UI: http://localhost:9090/swagger-ui.html

 - OpenAPI/Swagger Spec: src/main/resources/budget.yaml

---
# H2 Database Console
http://localhost:9090/h2-console

JDBC URL: jdbc:h2:mem:budgetdb

Username: sa, Password: (leave blank)

---
# Using the API with Postman

1. Import Collection

    - Go to Postman → Import

    - Select postman/budget-service.postman_collection.json

2. Explore Endpoints

    - Use provided requests for /budgets and /budgets/{id}.

---
| Method | URL           | Description         |
| ------ | ------------- | ------------------- |
| GET    | /budgets      | List all budgets    |
| POST   | /budgets      | Create a new budget |
| GET    | /budgets/{id} | Get budget by ID    |

---
# Configuration
    Example application.properties:
    server.port=9090
    spring.datasource.url=jdbc:h2:mem:budgetdb
    spring.h2.console.enabled=true
    spring.jpa.hibernate.ddl-auto=update

---
# Extending the Service

- Add new endpoints and entities as needed (e.g., budget updates, deletes)

- Integrate with Expense and Notification microservices via REST calls

- Switch to persistent DB by changing datasource configuration

---
# License
Open-source. See LICENSE file (if included).



