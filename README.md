# Phase 6 – Day 1 Assessment
## Employee Management REST API

### Project Overview
This project is a simple Employee Management REST API developed using Java and Spring Boot as part of the Phase 6, Day 1 placement training assessment.

The application provides REST API endpoints to perform basic CRUD (Create, Read, Update, Delete) operations on employee records.

### Technologies Used
- Java 21
- Spring Boot 4.2.0
- Spring Web MVC
- Maven
- Lombok
- REST API

### Project Structure
```text
employee/
├── src/
│   ├── main/
│   │   ├── java/com/example/employee/
│   │   │   ├── Controller/
│   │   │   │   └── EmployeeController.java
│   │   │   ├── Model/
│   │   │   │   └── Employee.java
│   │   │   ├── Service/
│   │   │   │   └── EmployeeService.java
│   │   │   └── EmployeeApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
└── README.md
```

### Features
1. Add a new employee.
2. Retrieve all employee records.
3. Retrieve an employee using their ID.
4. Update employee details.
5. Delete an employee record.

### API Endpoints

| HTTP Method | Endpoint | Operation |
|---|---|---|
| POST | `/employees` | Add employee |
| GET | `/employees` | Get all employees |
| GET | `/employees/{id}` | Get employee by ID |
| PUT | `/employees/{id}` | Update employee |
| DELETE | `/employees/{id}` | Delete employee |

### How to Run the Project

1. Clone the repository.
2. Open the project in IntelliJ IDEA or another Java IDE.
3. Ensure Java 21 is installed.
4. Run the `EmployeeApplication.java` file.
5. Test the REST API endpoints using Postman.

### Implementation Details
- Controller layer handles incoming HTTP requests.
- Model layer defines employee attributes such as ID, name and department.
- Service layer contains the employee management operations.
- Employee records are currently maintained using an in-memory ArrayList.

### Learning Outcomes
- Understanding REST API development.
- Implementing CRUD operations using Spring Boot.
- Understanding Controller, Model and Service layers.
- Working with HTTP methods and request mappings.
- Organizing a Java Spring Boot project.

### Assessment Information
- **Training:** Placement Training
- **Phase:** 6
- **Day:** 1
- **Assessment:** Employee Management REST API

