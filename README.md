# Veyora Travel

A full-stack travel booking platform built with **Spring Boot** on the backend and **React** on the frontend. Users can browse destinations, search packages, and book trips, while admins manage listings and bookings.

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![React](https://img.shields.io/badge/React-18-blue)
![MySQL](https://img.shields.io/badge/MySQL-8-blue)
![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey)

---

## Features

- User registration and login with JWT authentication
- Role-based access control (User / Admin)
- Browse and search destinations and travel packages
- Booking creation, viewing, and cancellation
- Admin dashboard to manage destinations, packages, and bookings
- RESTful API with validation and global exception handling
- Responsive UI

## Tech Stack

| Layer     | Technology                                   |
|-----------|----------------------------------------------|
| Backend   | Java 17, Spring Boot, Spring Security, JPA / Hibernate |
| Frontend  | React, Axios, React Router                   |
| Database  | MySQL                                        |
| Build     | Maven, npm                                   |
| Tools     | Git, Postman, IntelliJ IDEA, VS Code         |

## Project Structure

```
veyora-travel-full-stack-project/
├── backend/            # Spring Boot application
│   ├── src/main/java/  # Controllers, services, repositories, entities
│   ├── src/main/resources/
│   └── pom.xml
├── frontend/           # React application
│   ├── src/
│   └── package.json
└── README.md
```

## Getting Started

### Prerequisites

- JDK 17 or later
- Maven 3.8+
- Node.js 18+ and npm
- MySQL 8+

### 1. Clone the repository

```bash
git clone https://github.com/mukeshlalwani/veyora-travel-Full-stack-Project.git
cd veyora-travel-Full-stack-Project
```

### 2. Set up the database

```sql
CREATE DATABASE veyora_travel;
```

### 3. Configure the backend

Create `backend/src/main/resources/application-local.properties` (this file is git-ignored):

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/veyora_travel
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

jwt.secret=YOUR_SECRET_KEY
jwt.expiration=86400000
```

> Never commit passwords or secret keys to the repository.

### 4. Run the backend

```bash
cd backend
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

The API runs at `http://localhost:8080`.

### 5. Run the frontend

```bash
cd frontend
npm install
npm start
```

The app runs at `http://localhost:3000`.

## API Endpoints

| Method | Endpoint                 | Description                | Access |
|--------|--------------------------|----------------------------|--------|
| POST   | `/api/auth/register`     | Register a new user        | Public |
| POST   | `/api/auth/login`        | Log in and receive a token | Public |
| GET    | `/api/destinations`      | List all destinations      | Public |
| GET    | `/api/packages`          | List travel packages       | Public |
| POST   | `/api/bookings`          | Create a booking           | User   |
| GET    | `/api/bookings/my`       | View your bookings         | User   |
| DELETE | `/api/bookings/{id}`     | Cancel a booking           | User   |
| POST   | `/api/admin/packages`    | Add a package              | Admin  |

> Update this table to match your actual endpoints.

## Screenshots

_Add screenshots of the home page, booking flow, and admin dashboard here._

## Future Improvements

- Online payment integration
- Email confirmations for bookings
- Reviews and ratings
- Docker setup and CI/CD pipeline

## Contributing

Contributions are welcome. Fork the repository, create a feature branch, and open a pull request.

## License

This project is licensed under the [Apache License 2.0](LICENSE).

## Author

**Mukesh Lalwani**
GitHub: [@mukeshlalwani](https://github.com/mukeshlalwani)
