# User Management REST API

A backend service that provides REST APIs for creating, reading, updating, and deleting users. Built with Java, Spring Boot, and JPA.

## Project Overview

- **Layered architecture:** Controller → Service → Repository
- **REST endpoints** for full CRUD on users
- **Validation** on name, email, and phone
- **Global exception handling** returning proper HTTP status codes
- **SQL database** via JPA (H2 by default; MySQL supported)

## Tech Stack

- **Java** 17
- **Spring Boot** 3.2
- **Spring Data JPA** / Hibernate
- **Spring Validation**
- **Maven**
- **Database:** H2 (in-memory by default) or MySQL

## API Endpoints

| Method   | Endpoint      | Description        |
|----------|---------------|--------------------|
| POST     | /users        | Create a new user   |
| GET      | /users        | Get all users      |
| GET      | /users/{id}   | Get user by ID     |
| PUT      | /users/{id}   | Update user        |
| DELETE   | /users/{id}   | Delete user        |

### Request/Response Body (User)

- **id** (read-only, auto-generated)
- **name** (required, non-empty)
- **email** (required, valid email format)
- **phone** (optional, 10 digits)
- **role** (optional string)
- **created_at** (read-only, set on create)

## Database Setup

### Option A: H2 (default – no setup)

The application runs with an in-memory H2 database by default. No installation needed. Data is lost when the app stops.

- H2 console: http://localhost:8080/h2-console  
- JDBC URL: `jdbc:h2:mem:usermanagement`  
- Username: `sa`, Password: (empty)

### Option B: MySQL

1. Create database:
   ```sql
   CREATE DATABASE user_management;
   ```

2. In `src/main/resources/application.properties`, comment out the H2 config and uncomment the MySQL section. Set:
   - `spring.datasource.url=jdbc:mysql://localhost:3306/user_management?...`
   - `spring.datasource.username` and `spring.datasource.password`
   - `spring.jpa.hibernate.ddl-auto=update`

3. Ensure the MySQL driver is available (included in `pom.xml`).

## How to Run

1. **Prerequisites:** Java 17+, Maven

2. **Build and run** (from project root):
   ```bash
   cd /home/aman/khushi-projects/user-management-rest-api
   mvn spring-boot:run
   ```

   Or build a JAR and run:
   ```bash
   mvn clean package
   java -jar target/user-management-rest-api-1.0.0.jar
   ```

3. API base URL: **http://localhost:8080**

## Example API Requests and Responses

### Create user (POST /users)

**Request:**
```bash
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@email.com",
    "phone": "9876543210",
    "role": "customer"
  }'
```

**Response (201 Created):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@email.com",
  "phone": "9876543210",
  "role": "customer",
  "createdAt": "2025-03-12T10:30:00Z"
}
```

### Get all users (GET /users)

**Request:**
```bash
curl http://localhost:8080/users
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@email.com",
    "phone": "9876543210",
    "role": "customer",
    "createdAt": "2025-03-12T10:30:00Z"
  }
]
```

### Get user by ID (GET /users/1)

**Request:**
```bash
curl http://localhost:8080/users/1
```

**Response (200 OK):** Same single-user object as above.

**Response (404 Not Found):**
```json
{
  "status": 404,
  "message": "User not found with id: 99",
  "timestamp": "2025-03-12T10:35:00Z"
}
```

### Update user (PUT /users/1)

**Request:**
```bash
curl -X PUT http://localhost:8080/users/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@email.com",
    "phone": "9123456789",
    "role": "admin"
  }'
```

**Response (200 OK):** Updated user object.

### Delete user (DELETE /users/1)

**Request:**
```bash
curl -X DELETE http://localhost:8080/users/1
```

**Response (204 No Content):** Empty body.

### Validation error (400 Bad Request)

**Request (invalid email, empty name):**
```bash
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name": "", "email": "not-an-email", "phone": "123"}'
```

**Response (400):**
```json
{
  "status": 400,
  "message": "Validation failed",
  "errors": {
    "name": "Name cannot be empty",
    "email": "Email must be valid",
    "phone": "Phone must be 10 digits"
  },
  "timestamp": "2025-03-12T10:40:00Z"
}
```

## Postman

- **Method:** POST, GET, PUT, DELETE as in the table above.
- **URL:** `http://localhost:8080/users` or `http://localhost:8080/users/{id}`.
- **Headers:** `Content-Type: application/json` for POST and PUT.
- **Body (raw JSON)** for POST/PUT: same as in the curl examples.

## Project Structure

```
user-management-rest-api
├── src/main/java/com/example/usermanagement
│   ├── UserManagementApplication.java
│   ├── controller
│   │   └── UserController.java
│   ├── service
│   │   └── UserService.java
│   ├── repository
│   │   └── UserRepository.java
│   ├── model
│   │   └── User.java
│   └── exception
│       ├── GlobalExceptionHandler.java
│       └── ResourceNotFoundException.java
├── src/main/resources
│   └── application.properties
├── README.md
└── pom.xml
```

## License

For learning and portfolio use.
