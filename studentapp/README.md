# Student Management API

A basic REST API built with Java 21, Spring Boot, Maven, Spring Data JPA and MySQL.

## Requirements

- JDK 21
- Maven 3.6+
- MySQL 8.x
- Postman or another REST client (optional)

## 1. Create the MySQL database and user

Log in to MySQL as an administrator and run:

```sql
CREATE DATABASE studentdb;

CREATE USER 'studentuser'@'localhost' IDENTIFIED BY 'Student@123';

GRANT ALL PRIVILEGES ON studentdb.* TO 'studentuser'@'localhost';

FLUSH PRIVILEGES;
```

If you already have a MySQL user, you can use that instead by changing the environment variables below.

## 2. Configure the database connection

The defaults are in `src/main/resources/application.properties`:

- Host: `localhost`
- Port: `3306`
- Database: `studentdb`
- Username: `studentuser`
- Password: `Student@123`

You can override them with environment variables:

Linux/macOS:
```bash
export DB_URL='jdbc:mysql://localhost:3306/studentdb'
export DB_USERNAME='studentuser'
export DB_PASSWORD='Student@123'
```

Windows PowerShell:
```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/studentdb"
$env:DB_USERNAME = "studentuser"
$env:DB_PASSWORD = "Student@123"
```

## 3. Build and run

From the project root:

```bash
mvn clean package
mvn spring-boot:run
```

Or run the packaged JAR:

```bash
java -jar target/studentapp-0.0.1-SNAPSHOT.jar
```

The API runs at `http://localhost:8080`.

## 4. API endpoints

Base URL: `http://localhost:8080/api/students`

| Method | URL | Description |
|---|---|---|
| POST | `/api/students` | Create a student |
| GET | `/api/students` | List all students |
| GET | `/api/students/{id}` | Get one student |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

### Create student

Request:
```http
POST http://localhost:8080/api/students
Content-Type: application/json
```

```json
{
  "name": "Rahul Sharma",
  "email": "rahul@gmail.com",
  "course": "Java Spring Boot"
}
```

### Update student

```http
PUT http://localhost:8080/api/students/1
Content-Type: application/json
```

```json
{
  "name": "Rahul Patel",
  "email": "rahulpatel@gmail.com",
  "course": "Advanced Java"
}
```

### List students

```http
GET http://localhost:8080/api/students
```

### Get student by ID

```http
GET http://localhost:8080/api/students/1
```

### Delete student

```http
DELETE http://localhost:8080/api/students/1
```

A successful delete returns HTTP `204 No Content`.

## 5. Verify in MySQL

```sql
USE studentdb;
SHOW TABLES;
SELECT * FROM students;
```

Hibernate creates/updates the `students` table automatically because `spring.jpa.hibernate.ddl-auto=update` is configured.

## Notes

- Do not use the sample database password in production.
- For production deployments, use a secrets manager and database migration tooling such as Flyway or Liquibase instead of relying on Hibernate schema updates.
