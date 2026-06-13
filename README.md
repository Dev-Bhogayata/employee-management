# Employee Management REST API

A Full Stack backend project built with **Java, Spring Boot, SpringMVC, Spring Data JPA, and MySQL**, providing a complete CRUD REST API for managing employee records.

## Tech Stack

- **Language:** Java 17
- **Framework:** Spring Boot 3, SpringMVC
- **Persistence:** Spring Data JPA (Hibernate)
- **Database:** MySQL (Oracle-compatible config included)
- **Build Tool:** Maven
- **Validation:** Jakarta Bean Validation
- **Architecture:** Layered (Controller → Service → Repository → Entity)

## Features

- Full CRUD operations for Employee records
- Layered architecture following OOP and SOLID principles
- Request validation with meaningful error messages
- Centralized global exception handling (404, 409, 400, 500)
- Custom query methods (search by department, designation, email)
- Duplicate email prevention
- RESTful API design following standard HTTP conventions

## Project Structure

```
src/main/java/com/devbhogayata/employeeapi/
├── EmployeeManagementApiApplication.java
├── model/
│   └── Employee.java
├── repository/
│   └── EmployeeRepository.java
├── service/
│   ├── EmployeeService.java
│   └── EmployeeServiceImpl.java
├── controller/
│   └── EmployeeController.java
├── dto/
│   └── ErrorResponse.java
└── exception/
    ├── ResourceNotFoundException.java
    ├── DuplicateResourceException.java
    └── GlobalExceptionHandler.java
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | `/api/v1/employees` | Create a new employee |
| GET    | `/api/v1/employees` | Get all employees |
| GET    | `/api/v1/employees/{id}` | Get employee by ID |
| PUT    | `/api/v1/employees/{id}` | Update an employee |
| DELETE | `/api/v1/employees/{id}` | Delete an employee |
| GET    | `/api/v1/employees/department/{department}` | Get employees by department |
| GET    | `/api/v1/employees/designation/{designation}` | Get employees by designation |

## Sample Request (Create Employee)

```http
POST /api/v1/employees
Content-Type: application/json

{
  "firstName": "Dev",
  "lastName": "Bhogayata",
  "email": "dev.bhogayata@example.com",
  "department": "Engineering",
  "designation": "Software Engineer",
  "salary": 55000
}
```

## Sample Response

```json
{
  "id": 1,
  "firstName": "Dev",
  "lastName": "Bhogayata",
  "email": "dev.bhogayata@example.com",
  "department": "Engineering",
  "designation": "Software Engineer",
  "salary": 55000.0
}
```

## Setup & Run

1. Create a MySQL database (or let it auto-create via `createDatabaseIfNotExist=true`).
2. Update `src/main/resources/application.properties` with your MySQL username/password.
3. Build and run:

```bash
mvn clean install
mvn spring-boot:run
```

4. The API will be available at `http://localhost:8080/api/v1/employees`

## Future Enhancements

- Pagination and sorting
- Spring Security with JWT authentication
- Swagger/OpenAPI documentation
- Unit and integration tests with JUnit and Mockito
- DTO layer for request/response separation
# employee-management
