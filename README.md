# Technocrats | Wiley Edge C309

A team project repository spanning relational database design, JDBC-based Java applications, stored procedures, serialization, testing, and REST API development for electricity-billing and sample commerce domains.

## Resume Summary

- Developed a multi-module Java and SQL project covering database design, JDBC integration, Spring Boot REST APIs, business-rule automation, and test-driven utilities.
- Designed and implemented a MySQL electricity-billing system with normalized customer and consumption tables, 9 stored procedures, billing calculations, month/customer queries, cursors, and administrative updates.
- Built 11 REST endpoints for customer and electricity-bill CRUD operations using Spring Boot, Spring Data JPA, Hibernate, and MySQL.
- Implemented tiered electricity-billing logic, customer area-code search and grouping, exception handling, JDBC result processing, and Java object serialization.
- Collaborated in a 7-member team to deliver database, command-line, and web-service components for the Wiley Edge C309 cohort.

**Keywords:** Java 8, Spring Boot 2.6.6, Spring Data JPA, Hibernate, REST API, CRUD, MySQL, JDBC, SQL Stored Procedures, Relational Database Design, Maven, Postman, Exception Handling, Object Serialization, Unit Testing

## Project at a Glance

| Metric | Value |
|---|---:|
| Java source/test files | 25 |
| SQL scripts | 12 |
| REST API endpoints | 11 |
| Stored procedures | 9 |
| Core domain entities | 2 |
| Team members | 7 |
| Top-level project areas | 4 |

## Repository Structure

```text
Technocrats/
|-- Amazon DB by Team Technocrats/
|-- Electricity Bill Application SQL files/
|-- ElectricityBillApplication/
|-- MiniProject Technocrats/
`-- README.md
```

### `Amazon DB by Team Technocrats/`

Database mini-project modeling a small Amazon-style commerce system.

- Contains SQL DDL, DML, and a PDF reference deliverable.
- Defines 3 core tables: `CUSTOMER`, `PRODUCT`, and `ORDERS`.
- Includes 10 sample records for each of customers, products, and orders.
- Demonstrates primary keys, foreign keys, constraints, and sample transactional data.

**Technologies:** MySQL, SQL, DDL, DML, Relational Modeling

**Resume point:** Designed and populated a three-table relational commerce database with customer, product, and order entities while applying primary-key and foreign-key constraints.

### `Electricity Bill Application SQL files/`

Standalone MySQL database implementation for electricity-billing operations.

- `DDL.sql` creates the `eba` database and its `customer` and `consumption` tables.
- `Querries/` contains billing reports and database procedures for customers, monthly bills, bill totals, updates, and cursors.
- `insertCustomerData.sql` provides a parameterized customer insertion stored procedure.
- `Test.sql` validates table metadata and procedure execution.

Key stored-procedure capabilities include:

- Listing all customer details.
- Generating bills for all customers in a selected month.
- Retrieving an individual customer's bill for a month.
- Calculating total monthly revenue.
- Updating bill totals and customer records.
- Supporting consumption inserts and average-bill calculations.

**Technologies:** MySQL, SQL, Stored Procedures, Cursors, Callable Statements, Foreign Keys, Aggregate and Conditional Queries

**Resume point:** Engineered MySQL schemas and 9 stored procedures to automate customer administration, consumption tracking, monthly billing, reporting, and revenue aggregation.

### `ElectricityBillApplication/`

Spring Boot REST service for managing customers and electricity-bill records.

- `src/main/java/com/technocrats/application/` contains controllers, services, repositories, entities, exception handling, and the application entry point.
- Exposes customer CRUD endpoints under `/api/v1/customer/`.
- Exposes bill operations under `/api/v1/bill`.
- Supports optional month filtering and bill lookup by customer ID.
- Uses Hibernate/JPA for data persistence and MySQL as the backing database.
- Includes a Postman collection for API testing.
- Uses Maven Wrapper for platform-independent builds.

**Main endpoint groups:**

| Resource | Operations |
|---|---|
| Customer | Retrieve by ID, list all, create, update, delete |
| Consumption/Bill | List/filter by month, retrieve by ID, retrieve by customer, create, update, delete |

**Technologies:** Java 8, Spring Boot 2.6.6, Spring MVC, Spring Data JPA, Hibernate, RESTful APIs, Maven, MySQL, JDBC, Postman

**Resume point:** Developed a Spring Boot REST API with 11 CRUD/reporting endpoints, layered controller/service/repository architecture, JPA persistence, request filtering, and resource-not-found exception handling.

### `MiniProject Technocrats/`

Console-based Java and JDBC customer-billing application.

- Loads customer and consumption data from MySQL into Java collections.
- Implements tiered unit billing:
  - 0-100 units: 0.50 per unit
  - 101-150 units: 0.75 per unit
  - Above 150 units: 1.00 per unit
- Lists customers and monthly bills, identifies individual customer bills, aggregates monthly totals, and sorts bills.
- Supports administrative customer updates.
- Uses JDBC connections and stored-procedure callable statements.
- Implements area-code search and grouping with `HashMap`.
- Demonstrates custom exception handling and Java object serialization.
- Includes JUnit-style test classes for customer, service, area-code, and serialization behavior.

**Technologies:** Java, JDBC, MySQL, Stored Procedures, `ArrayList`, `HashMap`, LocalDate, Serialization, Exception Handling, JUnit

**Resume point:** Built a JDBC-backed Java console application that loads database records, calculates tiered electricity bills, executes stored procedures, groups customers by area code, and persists objects through serialization.

## Technology Stack

- **Languages:** Java, SQL
- **Frameworks:** Spring Boot, Spring MVC, Spring Data JPA, Hibernate
- **Databases:** MySQL
- **Build and API tools:** Maven, Maven Wrapper, Postman
- **Java APIs:** JDBC, Java Time API, Collections Framework, Serialization
- **Engineering practices:** CRUD, REST, layered architecture, exception handling, stored procedures, cursors, unit testing

## Run the Spring Boot Application

1. Install Java 8+ and MySQL.
2. Create the `eba` database and run the scripts in `Electricity Bill Application SQL files/`.
3. Update `ElectricityBillApplication/src/main/resources/application.properties` with the local MySQL username and password.
4. Start the application:

```bash
cd ElectricityBillApplication
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

The API runs at `http://localhost:8080` by default. Import `ElectricityBillApplication.postman_collection.json` into Postman for example requests.

## Team

Wiley Edge C309 - Team Technocrats

- Kaivan Shah
- Kajal Jha
- Gauri Shukla
- Hammad Shaikh
- Abhishek Kumar
- Siddhartha Mishra
- Sandipt Singh

