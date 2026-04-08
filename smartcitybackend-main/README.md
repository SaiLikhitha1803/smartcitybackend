# Smart City Dashboard — Backend API (Spring Boot)

A REST API built with Spring Boot, Spring Security, JPA, and MySQL.

## Live API
🔗 https://smartcity-2-production.up.railway.app

## Frontend
🌐 https://smartcity01.netlify.app

## Tech Stack
- Java 17 + Spring Boot 3.2
- Spring Security + JWT Authentication
- Spring Data JPA + MySQL
- BCrypt password hashing
- CORS enabled
- Maven build

## Project Structure
```
src/main/java/com/smartcity/api/
├── SmartCityApplication.java
├── DataInitializer.java
├── controller/
│   ├── AuthController.java
│   ├── IssueController.java
│   ├── TouristPlaceController.java
│   ├── EmergencyController.java
│   ├── BusController.java
│   ├── AlertController.java
│   └── UserController.java
├── model/
│   ├── User.java
│   ├── Issue.java
│   ├── TouristPlace.java
│   ├── EmergencyNumber.java
│   ├── Bus.java
│   └── Alert.java
├── repository/
└── security/
    ├── JwtUtil.java
    ├── JwtFilter.java
    └── SecurityConfig.java
```

## API Endpoints

| Method | Endpoint | Auth |
|--------|----------|------|
| POST | /api/register | Public |
| POST | /api/login | Public |
| GET | /api/issues | User/Admin |
| POST | /api/issues | User |
| PUT | /api/issues/:id | User/Admin |
| DELETE | /api/issues/:id | User/Admin |
| GET | /api/places | Public |
| POST | /api/places | Admin |
| GET | /api/emergency | Public |
| GET | /api/buses | Public |
| GET | /api/alerts | Public |
| GET | /api/users | Admin |

## Environment Variables
```
MYSQLHOST=
MYSQLPORT=3306
MYSQLUSER=
MYSQLPASSWORD=
MYSQLDATABASE=
JWT_SECRET=
PORT=8080
```

## Run Locally
```bash
mvn spring-boot:run
```

## Default Admin
- Username: `nikhil`
- Password: `nikhil2006`
