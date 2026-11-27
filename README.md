# Student Management

A Spring Boot REST API for managing students and their courses. Student and course data is persisted in MySQL using Spring Data JPA.

## Requirements

- Java 21
- MySQL
- Maven (or use the included Maven Wrapper)

## Setup

1. Create a MySQL database named `studentdb`, or update the datasource URL for your database.
2. Configure the database connection and HTTP Basic credentials using environment variables:

   | Variable | Purpose | Default |
      | --- | --- | --- |
   | `SPRING_DATASOURCE_URL` | JDBC URL | `jdbc:mysql://localhost:3306/studentdb` |
   | `SPRING_DATASOURCE_USERNAME` | MySQL username | `root` |
   | `SPRING_DATASOURCE_PASSWORD` | MySQL password | — |
   | `SPRING_SECURITY_USER_NAME` | HTTP Basic username | — |
   | `SPRING_SECURITY_USER_PASSWORD` | HTTP Basic password | — |

   Do not commit credentials. Set these values in your environment or a local, untracked configuration file.

3. Start the application from the project root:

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

   The server listens on port `8081` by default.

To run tests:

```powershell
.\mvnw.cmd test
```

## Authentication

HTTP Basic authentication is required for all endpoints except `GET /hello`. Use the username and password configured for Spring Security when calling protected endpoints.

## API

All request and response bodies use JSON.

| Method | Endpoint | Description | Authentication |
| --- | --- | --- | --- |
| `GET` | `/hello` | Public health/message endpoint | No |
| `GET` | `/student` | Returns a sample student | Yes |
| `GET` | `/students` | List all students | Yes |
| `POST` | `/students` | Create a student | Yes |
| `GET` | `/students/{id}` | Get a student by ID | Yes |
| `PUT` | `/students/{id}` | Update a student's name and email | Yes |
| `DELETE` | `/students/{id}` | Delete a student | Yes |
| `GET` | `/students/search/name/{name}` | Find students by exact name | Yes |
| `GET` | `/students/search/name/contains/{keyword}` | Find students whose names contain a keyword | Yes |
| `GET` | `/students/search/email/{email}` | Find students by exact email | Yes |
| `GET` | `/students/page?page=0&size=10&sort=name,asc` | Get a page of students | Yes |
| `GET` | `/students/sort/name` | List students sorted by name | Yes |
| `GET` | `/courses` | List all courses | Yes |
| `POST` | `/students/{studentId}/courses` | Add a course to a student | Yes |

### Examples

Create a student:

```http
POST /students
Content-Type: application/json

{
  "name": "Alex Morgan",
  "email": "alex@example.com"
}
```

Add a course to student `1`:

```http
POST /students/1/courses
Content-Type: application/json

{
  "courseName": "Computer Science",
  "credits": 3
}
```

Protected endpoints can be called with a command such as:

```sh
curl -u <username>:<password> http://localhost:8081/students
```

Student names must be non-blank, and email addresses must be valid. Invalid student input returns `400 Bad Request` with field-level validation messages. Requests for student IDs that do not exist return `404 Not Found`.

## Technology

- Java 21 and Spring Boot
- Spring Web MVC
- Spring Data JPA and Hibernate
- MySQL
- Spring Security (HTTP Basic)
- Jakarta Bean Validation