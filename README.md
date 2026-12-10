# springboot-crud-customer-rest-api-mysql

[![Java CI with Gradle](https://github.com/hendisantika/springboot-crud-customer-rest-api-mysql/actions/workflows/gradle.yml/badge.svg)](https://github.com/hendisantika/springboot-crud-customer-rest-api-mysql/actions/workflows/gradle.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?logo=springboot)
![Gradle](https://img.shields.io/badge/Gradle-9.9.3-02303A?logo=gradle)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)

Simple CRUD REST API for managing **Customer** data, built with Spring Boot, Spring Data JPA and MySQL.

## Tech Stack

| Component       | Version / Library                          |
|-----------------|--------------------------------------------|
| Java            | 25 (Gradle toolchain)                      |
| Spring Boot     | 4.2.0 (Web MVC, Data JPA, Validation)      |
| Build tool      | Gradle 9.9.3 (wrapper included)            |
| Database        | MySQL 8 (runtime), H2 in-memory (tests)    |
| Others          | Lombok                                     |

## Prerequisites

- JDK 25
- MySQL 8 running locally (default `localhost:3306`, user `root` / password `root`)
- No need to install Gradle — use the bundled Gradle wrapper (`./gradlew`)

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/hendisantika/springboot-crud-customer-rest-api-mysql.git
   cd springboot-crud-customer-rest-api-mysql
   ```
2. Adjust the MySQL credentials in `src/main/resources/application.properties` if needed.
   The `customer` database will be created automatically (`createDatabaseIfNotExist=true`).
3. Run the application:
   ```bash
   ./gradlew clean bootRun
   ```
   The app starts on `http://localhost:8080`.
4. Open Postman and import the collection `springboot-crud-customer-rest-api-mysql.postman_collection.json`.

## API Endpoints

Base URL: `http://localhost:8080/api/customers`

| Method   | Endpoint                 | Description                                   |
|----------|--------------------------|-----------------------------------------------|
| `POST`   | `/api/customers`         | Create a new customer (`201 Created`)         |
| `GET`    | `/api/customers`         | Get all customers (paged: `?page=0&size=10`)  |
| `GET`    | `/api/customers/{id}`    | Get customer by ID (`404` if not found)       |
| `PUT`    | `/api/customers/{id}`    | Update customer by ID (`404` if not found)    |
| `DELETE` | `/api/customers/{id}`    | Delete customer by ID (`404` if not found)    |

Example request body:

```json
{
  "name": "Hendi Santika",
  "phone": "081234567890"
}
```

## Build & Test

```bash
./gradlew build
```

Tests use an in-memory H2 database (`src/test/resources/application.properties`), so no MySQL instance is required to run them.

## CI/CD & Dependency Updates

- **GitHub Actions** (`.github/workflows/gradle.yml`) builds and tests the project on JDK 25 for every push and pull request to `master`, and submits the dependency graph for Dependabot alerts.
- **Dependabot** (`.github/dependabot.yml`) checks Gradle dependencies daily and GitHub Actions weekly, with grouped pull requests for Spring Boot, minor/patch updates, and actions.

## Screenshots

Add New Customer

![Add New Customer](img/add.png "Add New Customer")

Get All Customers

![Get All Customers](img/list.png "Get All Customers")

Get Customer By ID

![Get Customer By ID](img/find.png "Get Customer By ID")

Not Found Customer Data

![Not Found Customer Data](img/get0.png "Not Found Customer Data")

Update Customer Data

![Update Customer Data](img/update.png "Update Customer Data")

Delete Customer Data

![Delete Customer Data](img/delete.png "Delete Customer Data")

Delete Customer Data Not Found

![Delete Customer Data Not Found](img/delete0.png "Delete Customer Data Not Found")
