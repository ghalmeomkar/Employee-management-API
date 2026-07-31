# Employee Management REST API

A Spring Boot REST API for managing employee records using CRUD operations.

## Features

- Add Employee
- View All Employees
- View Employee by ID
- Update Employee
- Delete Employee

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Maven
- MySQL
- Postman

## Project Structure

```
Controller
    ↓
Service
    ↓
Repository
    ↓
MySQL Database
```

## REST APIs

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | /employees | Add Employee |
| GET | /employees | Get All Employees |
| GET | /employees/{id} | Get Employee by ID |
| PUT | /employees/{id} | Update Employee |
| DELETE | /employees/{id} | Delete Employee |

## How to Run

1. Clone the repository.
2. Configure MySQL in `application.properties`.
3. Run the Spring Boot application.
4. Test APIs using Postman.

## Author

**Omkar Ghalme**
