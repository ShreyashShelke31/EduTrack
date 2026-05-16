# 🎓 Student Management REST API

A production-ready Spring Boot REST API with JWT Authentication for managing students, courses, and enrollments.

## 🛠 Tech Stack

- **Java 17**
- **Spring Boot 3.2**
- **Spring Security + JWT**
- **Spring Data JPA**
- **MySQL**
- **Maven**
- **Lombok**

## 📁 Project Structure

```
src/main/java/com/example/studentapi/
├── controller/        → REST endpoints (AuthController, StudentController, CourseController)
├── service/           → Business logic
├── repository/        → JPA repositories (database access)
├── model/             → Entities: Student, Course, User
├── security/          → JWT filter, JwtUtils, SecurityConfig
├── dto/               → Request/Response DTOs
└── exception/         → GlobalExceptionHandler
```

## ⚙️ Setup Instructions

### 1. Prerequisites
- Java 17+
- Maven 3.8+
- MySQL 8.0+

### 2. Configure Database
Open `src/main/resources/application.properties` and update:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_management_db
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password
```

### 3. Run the Application
```bash
mvn spring-boot:run
```

The database tables will be auto-created. API runs at `http://localhost:8080`

---

## 🔐 Authentication Endpoints

### Register a new user
```
POST /api/auth/register
Content-Type: application/json

{
  "username": "john",
  "email": "john@example.com",
  "password": "password123"
}
```

### Login (get JWT token)
```
POST /api/auth/login
Content-Type: application/json

{
  "username": "john",
  "password": "password123"
}

Response:
{
  "token": "eyJhbGci...",
  "username": "john",
  "email": "john@example.com",
  "role": "USER"
}
```

> Use the token in all subsequent requests:
> `Authorization: Bearer <your_token>`

---

## 👨‍🎓 Student Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get student by ID |
| POST | `/api/students` | Create student |
| PUT | `/api/students/{id}` | Update student |
| DELETE | `/api/students/{id}` | Delete student |
| GET | `/api/students/search?keyword=John` | Search students |
| POST | `/api/students/enroll` | Enroll in course |

### Example: Create Student
```
POST /api/students
Authorization: Bearer <token>

{
  "firstName": "Alice",
  "lastName": "Smith",
  "email": "alice@example.com",
  "phone": "9876543210",
  "address": "Mumbai, India"
}
```

### Example: Enroll in Course
```
POST /api/students/enroll
Authorization: Bearer <token>

{
  "studentId": 1,
  "courseId": 2
}
```

---

## 📚 Course Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/courses` | Get all courses |
| GET | `/api/courses/{id}` | Get course by ID |
| POST | `/api/courses` | Create course |
| PUT | `/api/courses/{id}` | Update course |
| DELETE | `/api/courses/{id}` | Delete course |

### Example: Create Course
```
POST /api/courses
Authorization: Bearer <token>

{
  "name": "Data Structures",
  "code": "CS201",
  "description": "Fundamental data structures",
  "credits": 4
}
```

---

## 🧪 Testing with Postman

1. Register → Login → Copy the JWT token
2. Add header `Authorization: Bearer <token>` to all other requests
3. Test CRUD operations on students and courses

---

## 💡 Resume Highlights

- ✅ RESTful API design with Spring Boot
- ✅ JWT-based stateless authentication
- ✅ Spring Security for endpoint protection
- ✅ JPA/Hibernate ORM with MySQL
- ✅ Many-to-many relationships (Student ↔ Course)
- ✅ Input validation with Jakarta Validation
- ✅ Global exception handling
- ✅ Clean layered architecture (Controller → Service → Repository)
- ✅ DTO pattern for clean API contracts
