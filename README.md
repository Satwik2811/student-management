# Student Management System

A RESTful Student Management System developed using **Java 21, Spring Boot, Spring Data JPA, Spring Security, and MySQL**. This application provides APIs to manage student records, search students, update information, delete records, and associate courses with students.

## 🚀 Technology Stack

- **Programming Language:** Java 21
- **Framework:** Spring Boot 4.1.1
- **Backend:** Spring Web MVC
- **Database:** MySQL
- **ORM:** Spring Data JPA / Hibernate
- **Security:** Spring Security (HTTP Basic Authentication)
- **Build Tool:** Maven
- **IDE:** IntelliJ IDEA

## ✨ Features

- Create new student records.
- Retrieve all registered students.
- Retrieve student details using student ID.
- Search students by exact name.
- Search students using partial name matching.
- Search students by email.
- Update existing student information.
- Delete student records.
- Retrieve students using pagination.
- Sort students by name.
- Retrieve all available courses.
- Add courses to existing students.
- Input validation for student name and email.
- Global exception handling.
- HTTP Basic authentication using Spring Security.

## 📁 Project Structure

```text
student-management/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/studentmanagement/
│   │   │       │
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   ├── StudentController.java
│   │   │       │   └── CourseController.java
│   │   │       │
│   │   │       ├── exception/
│   │   │       │   └── GlobalExceptionHandler.java
│   │   │       │
│   │   │       ├── repository/
│   │   │       │   ├── StudentRepository.java
│   │   │       │   └── CourseRepository.java
│   │   │       │
│   │   │       ├── Student.java
│   │   │       ├── Course.java
│   │   │       └── StudentManagementApplication.java
│   │   │
│   │   └── resources/
│   │       └── application-example.properties
│   │
│   └── test/
│
├── .mvn/
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## ⚙️ Prerequisites

Before running the project, make sure you have installed:

1. Java Development Kit (JDK) 21
2. MySQL Server
3. IntelliJ IDEA (recommended)
4. Maven (optional, as the project includes Maven Wrapper)

## 🗄️ Database Configuration

This project uses MySQL as its relational database.

First, create a database in MySQL:

```sql
CREATE DATABASE studentdb;
```

Configure your local database credentials using environment variables.

Create a local file named:

`src/main/resources/application.properties`

Add the following configuration:

```properties
spring.application.name=student-management

server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=${ADMIN_USERNAME:admin}
spring.security.user.password=${ADMIN_PASSWORD}
```

**Security Note:** Never upload actual database passwords, administrator passwords, API keys, or other sensitive credentials to a public GitHub repository.

## ▶️ How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/Satwik2811/student-management.git
```

### Step 2: Open the Project

Open the cloned `student-management` folder in IntelliJ IDEA.

### Step 3: Configure Environment Variables

On Windows PowerShell:

```powershell
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your-mysql-password"
$env:ADMIN_USERNAME="admin"
$env:ADMIN_PASSWORD="your-admin-password"
```

Replace the example values with your actual local credentials.

### Step 4: Run the Application

For Windows:

```bash
.\mvnw.cmd spring-boot:run
```

For Linux/macOS:

```bash
./mvnw spring-boot:run
```

### Step 5: Access the Application

The application runs at:

```text
http://localhost:8081
```

## 🔗 REST API Endpoints

The application provides the following REST API endpoints.

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/hello` | Public greeting endpoint |
| GET | `/student` | Retrieve a sample student |
| GET | `/students` | Retrieve all students |
| POST | `/students` | Create a new student |
| GET | `/students/{id}` | Retrieve student by ID |
| PUT | `/students/{id}` | Update student details |
| DELETE | `/students/{id}` | Delete a student |
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search by partial name |
| GET | `/students/search/email/{email}` | Search by email |
| GET | `/students/page` | Retrieve paginated students |
| GET | `/students/sort/name` | Sort students by name |
| GET | `/courses` | Retrieve all courses |
| POST | `/students/{studentId}/courses` | Add a course to a student |

**Note:** All endpoints except `/hello` require HTTP Basic authentication according to the current security configuration.

## 📌 Sample API Requests

### 1. Create a Student

**POST**

```http
http://localhost:8081/students
```



### 2. Get All Students

**GET**

```http
http://localhost:8081/students
```

### 3. Get Student by ID

**GET**

```http
http://localhost:8081/students/1
```

### 4. Update Student Details

**PUT**

```http
http://localhost:8081/students/1
```

### 5. Delete Student

**DELETE**

```http
http://localhost:8081/students/1
```

### 6. Search Student by Name

**GET**

```http
http://localhost:8081/students/search/name/Aarav
```

### 7. Search Student by Email

**GET**

```http
http://localhost:8081/students/search/email/aarav@example.com
```

### 8. Add a Course to a Student

**POST**

```http
http://localhost:8081/students/1/courses
```



For protected endpoints, configure HTTP Basic authentication in Postman using your application credentials.

## 🔐 Security

The application uses Spring Security with HTTP Basic authentication.

Security features include:

- Authentication for protected API endpoints.
- Configurable administrator username and password.
- Public access to the `/hello` endpoint.
- Environment variables for sensitive credentials.

## 🧪 Testing

You can test the REST APIs using:

- Postman
- IntelliJ HTTP Client
- cURL

Test the CRUD operations, search functionality, pagination, sorting, course management, and authentication.

## 📌 Future Enhancements

Possible future improvements include:

- Frontend integration using React or Angular.
- Role-based authentication for administrators and students.
- JWT-based authentication.
- Student registration and login.
- Course enrollment management.
- Student attendance management.
- Student performance and grade tracking.
- Dashboard with student statistics.
- Deployment to cloud platforms.

## 📄 License

No license has been specified for this project yet.

## 👨‍💻 Author

**Satwik Gorle**

GitHub: https://github.com/Satwik2811

---

⭐ If you find this project useful, consider giving the repository a star!
