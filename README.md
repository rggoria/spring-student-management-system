# Spring Student Management System

A basic student management web application and REST API built with Spring Boot, Spring Data JPA, MySQL, Bootstrap, and JavaScript.

## Features

- Manage student records through a Bootstrap web interface
- Create, view, update, and delete student records
- Validate required fields, email format, and field lengths
- Check for duplicate student numbers and email addresses

## Requirements

- Java 27 (as configured in `pom.xml`)
- MySQL
- Maven, or the Maven Wrapper if included in the project

## Getting started

1. Make sure MySQL is running. The configured database name is `student_management_db`. The JDBC URL requests automatic creation if the MySQL user has permission.
2. Configure the database connection in `src/main/resources/application.properties`. The following is an example for local development.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_management_db?createDatabaseIfNotExist=true&serverTimezone=UTC
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
```

Set the username to your local MySQL user. The empty password value is an example; set `SPRING_DATASOURCE_PASSWORD` if your account has a password. The `update` setting is intended here for local development. Keep real passwords out of committed files by supplying `SPRING_DATASOURCE_PASSWORD` as an environment variable.

3. From the project root, run the application.

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. If wrapper scripts are unavailable, use `mvn spring-boot:run` with Maven installed.

Open `http://localhost:8080/` to use the web interface. The API is available at `http://localhost:8080/api/students`.

## Testing with Postman

Postman is optional. Start the application first, then try these requests.

### Get all students

```http
GET http://localhost:8080/api/students
```

### Create a student

```http
POST http://localhost:8080/api/students
```

Select **Body → raw → JSON** and enter

```json
{
  "studentNumber": "2026-0002",
  "firstName": "John",
  "middleName": "Michael",
  "lastName": "Doe",
  "email": "john.doe1@example.com",
  "contactNumber": "09171234567",
  "course": "BS Information Technology",
  "yearLevel": 2
}
```

### Update a student

```http
PUT http://localhost:8080/api/students/2
```

Use **Body → raw → JSON**. Replace `2` with the ID of an existing student.

```json
{
  "studentNumber": "2026-0001",
  "firstName": "John",
  "middleName": "Michael",
  "lastName": "Doe Updated",
  "email": "john.doe@example.com",
  "contactNumber": "09171234567",
  "course": "BS Computer Science",
  "yearLevel": 3
}
```

Student numbers and emails must be unique across students.

### Delete a student

```http
DELETE http://localhost:8080/api/students/1
```

Replace `1` with the ID of the student you want to delete. This request needs no body.

## API endpoints

| Method | Path                 | Description         |
| ------ | -------------------- | ------------------- |
| GET    | `/api/students`      | List students       |
| GET    | `/api/students/{id}` | Get a student by ID |
| POST   | `/api/students`      | Create a student    |
| PUT    | `/api/students/{id}` | Update a student    |
| DELETE | `/api/students/{id}` | Delete a student    |

Student number, first name, last name, email, course, and a year level of at least 1 are required. Middle name and contact number are optional.

## Build and test

```bash
./mvnw clean package
./mvnw test
```

The included context test may require a running MySQL database and valid local connection settings.

## Project structure

```text
src/
├── main/
│   ├── java/com/studentmgmt/student_management_system/
│   │   ├── controller/
│   │   ├── model/
│   │   ├── repository/
│   │   └── service/
│   └── resources/
│       ├── application.properties
│       └── static/
│           ├── index.html
│           └── script.js
└── test/
```

## Version

Current project version `0.0.1-SNAPSHOT`, as declared in `pom.xml`.
