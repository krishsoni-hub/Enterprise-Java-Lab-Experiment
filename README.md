# Student Management — Enterprise Java Lab Experiments (3–9)

A Spring Boot REST API project built incrementally across **Enterprise Java Lab Experiments 3 to 9**, demonstrating REST controllers, Spring Data JPA with MySQL, entity relationships (`One-to-Many` / `Many-to-One`), pagination and sorting, Jakarta Bean Validation with centralized exception handling, automated `MockMvc` tests, and HTTP Basic Authentication with Spring Security.

## Tech Stack

- **Java:** 21
- **Spring Boot:** 4.1.1
- **Build Tool:** Maven (`mvnw` / `mvnw.cmd`)
- **Database:** MySQL 8.x (`studentdb`)
- **Modules:**
  - `spring-boot-starter-webmvc`
  - `spring-boot-starter-data-jpa`
  - `mysql-connector-j`
  - `spring-boot-starter-validation`
  - `spring-boot-starter-security`
  - `spring-boot-devtools`
  - `spring-boot-starter-webmvc-test` (JUnit 5 + MockMvc)

## Project Structure

```text
src/
├── main/
│   ├── java/com/example/ucs067/studentmanagement/
│   │   ├── config/
│   │   │   └── SecurityConfig.java
│   │   ├── controller/
│   │   │   └── HelloController.java
│   │   ├── exception/
│   │   │   └── GlobalExceptionHandler.java
│   │   ├── repository/
│   │   │   ├── CourseRepository.java
│   │   │   └── StudentRepository.java
│   │   ├── Course.java
│   │   ├── Student.java
│   │   └── StudentManagementApplication.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/example/ucs067/studentmanagement/
        └── StudentManagementApplicationTests.java
```

## Lab Experiments Overview

| Lab | Topic | Key Implementation |
| --- | --- | --- |
| **Lab 3** | Spring Boot & REST Basics | Initialized project on port `8081` with `Student` model and `HelloController` (`/hello`, `/student`, `/students`). |
| **Lab 4** | MySQL & Spring Data JPA | Connected to MySQL (`studentdb`), made `Student` a `@Entity` (`students` table), added `StudentRepository`, and wired full CRUD endpoints. |
| **Lab 5** | Derived Queries, Pagination & Sorting | Added `findByName`, `findByNameContaining`, `findByEmail`, `GET /students/page`, and `GET /students/sort/name`. |
| **Lab 6** | One-to-Many Relationship | Added `Course` `@Entity` and `CourseRepository`, mapped `Student` (`@OneToMany`) ↔ `Course` (`@ManyToOne`) with `@JsonManagedReference` / `@JsonBackReference`, plus `GET /courses` and `POST /students/{studentId}/courses`. |
| **Lab 7** | Input Validation & Exception Handling | Added `@NotBlank` / `@Email` constraints on `Student`, `@Valid` on `POST`/`PUT`, and `GlobalExceptionHandler` (`@RestControllerAdvice`) returning `400 Bad Request` field error maps. |
| **Lab 8** | cURL & Automated MockMvc Testing | Switched `Student.id` to `GenerationType.IDENTITY` (`Integer`) and added `MockMvc` tests in `StudentManagementApplicationTests`. |
| **Lab 9** | Spring Security (HTTP Basic Auth) | Added `spring-boot-starter-security`, configured demo credentials (`admin` / `admin123`), and added `SecurityConfig` leaving `GET /hello` public while securing all other endpoints. |

## Getting Started

### 1. Database Setup (MySQL)

Start MySQL Server and create the database:

```sql
CREATE DATABASE studentdb;
```

### 2. Configure `application.properties`

Update `src/main/resources/application.properties` with your local MySQL root password:

```properties
spring.application.name=student-management
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=admin
spring.security.user.password=admin123
```

### 3. Build & Run

```powershell
.\mvnw.cmd clean test-compile
.\mvnw.cmd spring-boot:run
```

The server starts at `http://localhost:8081`.

## REST API Endpoints

> **Authentication:** `GET /hello` is publicly accessible. All other endpoints require **HTTP Basic Auth** (`admin` / `admin123`).

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/hello` | Public | Health/greeting message (`Hello, Spring Boot!`) |
| `GET` | `/student` | Required | Sample `Student` object |
| `GET` | `/students` | Required | List all students |
| `POST` | `/students` | Required | Create a new student (`@Valid`) |
| `GET` | `/students/{id}` | Required | Get a student by ID |
| `PUT` | `/students/{id}` | Required | Update a student's name and email (`@Valid`) |
| `DELETE` | `/students/{id}` | Required | Delete a student by ID |
| `GET` | `/students/search/name/{name}` | Required | Find students by exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Required | Find students whose name contains keyword |
| `GET` | `/students/search/email/{email}` | Required | Find students by email |
| `GET` | `/students/page?page=0&size=2` | Required | Paginated list of students |
| `GET` | `/students/sort/name` | Required | List students sorted by name |
| `GET` | `/courses` | Required | List all courses |
| `POST` | `/students/{studentId}/courses` | Required | Create a course and assign it to a student |

### Example `curl` Commands

```bash
# Public endpoint (200 OK)
curl -i http://localhost:8081/hello

# Unauthenticated protected endpoint (401 Unauthorized)
curl -i http://localhost:8081/students

# Create a student with Basic Auth
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Rahul\",\"email\":\"rahul@example.com\"}"

# Assign a course to student ID 1
curl -i -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d "{\"courseName\":\"Enterprise Java\",\"credits\":4}"
```

## Running Tests

With MySQL running and `spring.datasource.password` configured:

```powershell
.\mvnw.cmd test
```
