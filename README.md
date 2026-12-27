# 💰 Money Manager – Personal Finance Management System

A full-stack personal finance management application built with **Java, Spring Boot, React, and PostgreSQL**. Money Manager helps users organize their finances by tracking income and expenses, managing categories, and viewing their financial information through a web-based application.

The application uses JWT-based authentication and a RESTful backend architecture, with the frontend and backend deployed independently.

## 🚀 Live Application

| Component | Deployment |
|---|---|
| Frontend | [Money Manager – Vercel](https://money-manager-frontend-two.vercel.app) |
| Backend API | [Money Manager – Render](https://money-manager-backend-g372.onrender.com/api/v1.0/health) |
| Backend Repository | [GitHub Repository](https://github.com/adityakrishnan123/money-manager-backend) |

## ✨ Features

### 🔐 Authentication and Security
- User registration and login.
- JWT-based authentication.
- Stateless authentication using Spring Security.
- Password encryption using BCrypt.
- Account activation through email verification.

### 💸 Income Management
- Add and manage income transactions.
- Organize income using categories.
- Retrieve income records associated with the authenticated user.

### 💳 Expense Management
- Record and manage daily expenses.
- Organize expenses using categories.
- Retrieve expense records associated with the authenticated user.

### 📊 Financial Management
- Centralized management of income and expenses.
- Category-based organization of financial transactions.
- User-specific financial data management.

### 📧 Email Integration
- SMTP-based email integration using Brevo.
- Email-based account activation.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 17 |
| Backend Framework | Spring Boot 3.2.4 |
| Security | Spring Security, JWT |
| Authentication | JJWT |
| ORM | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Frontend | React, Vite |
| API Communication | REST APIs |
| Email Service | Brevo SMTP |
| Build Tool | Maven |
| Containerization | Docker |
| Backend Deployment | Render |
| Frontend Deployment | Vercel |

## 🏗️ Application Architecture

The application follows a client-server architecture. The React frontend communicates with the Spring Boot backend through REST APIs. The backend handles authentication, business logic, database operations, and email integration.

```text
             USER
               |
               v
       React Frontend
          (Vite)
               |
               | HTTPS / REST API
               v
       Spring Boot Backend
               |
       +-------+--------+
       |       |        |
       v       v        v
   Spring   Spring    Brevo
  Security  Data JPA   SMTP
       |       |
       |       v
       |   PostgreSQL
       |
       v
   JWT Authentication
```

### Deployment Architecture

- **Frontend:** Hosted on Vercel.
- **Backend:** Containerized using Docker and hosted on Render.
- **Database:** PostgreSQL hosted on Render.
- **Email:** Brevo SMTP integration.

## 📂 Backend Project Structure

```text
money-manager-backend/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── ...
│       │       ├── controller/
│       │       ├── service/
│       │       ├── repository/
│       │       ├── entity/
│       │       ├── dto/
│       │       ├── security/
│       │       └── config/
│       │
│       └── resources/
│           ├── application.properties
│           └── application-prod.properties
│
├── Dockerfile
├── pom.xml
└── README.md
```

## ⚙️ Getting Started

Follow these steps to run the backend locally.

### Prerequisites

Make sure you have the following installed:

- Java 17 or later
- Maven 3.9+
- PostgreSQL or MySQL
- Git
- An IDE such as IntelliJ IDEA

### 1. Clone the Repository

```bash
git clone https://github.com/adityakrishnan123/money-manager-backend.git

cd money-manager-backend
```

### 2. Configure Environment Variables

Configure the required database, authentication, and email settings.

| Variable | Description |
|---|---|
| `DB_URL` | JDBC connection URL for PostgreSQL |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |
| `JWT_SECRET` | Secret key used for JWT signing |
| `SPRING_PROFILES_ACTIVE` | Active Spring profile (`prod` for production) |
| `MONEY_MANAGER_FRONTEND_URL` | Frontend application URL |
| `MONEY_MANAGER_BACKEND_URL` | Backend application URL |
| `BREVO_USERNAME` | Brevo SMTP username |
| `BREVO_PASSWORD` | Brevo SMTP key |
| `BREVO_FROM_EMAIL` | Verified sender email address |

**Important:** Never commit actual credentials, database passwords, SMTP keys, or JWT secrets to GitHub.

### 3. Run the Application

After configuring the required local database and application properties, execute:

```bash
mvn clean install
```

Start the Spring Boot application:

```bash
mvn spring-boot:run
```

The backend will be available at:

```text
http://localhost:8080/api/v1.0
```

The frontend API base URL should point to the backend:

```env
VITE_API_BASE_URL=http://localhost:8080/api/v1.0
```

## 🐳 Docker Deployment

The backend includes a Dockerfile for containerized deployment.

Build the Docker image:

```bash
docker build -t money-manager-backend .
```

Run the container:

```bash
docker run -p 8080:8080 money-manager-backend
```

For production deployment, configure the required environment variables in your hosting platform.

## ☁️ Cloud Deployment

### Backend – Render

The Spring Boot backend is deployed on Render using Docker.

Production configuration includes:
- PostgreSQL database connectivity.
- Environment-based configuration.
- JWT secret management.
- SMTP email configuration.
- Configurable server port.

### Frontend – Vercel

The React frontend is deployed on Vercel.

Configure the following environment variable:

```env
VITE_API_BASE_URL=https://money-manager-backend-g372.onrender.com/api/v1.0
```

Redeploy the frontend after changing environment variables.

## 🔒 Security Considerations

- JWT-based stateless authentication.
- BCrypt password hashing.
- Protected API endpoints.
- Environment variables for sensitive configuration.
- CORS configuration for frontend-backend communication.
- Separation of development and production configuration.

## 🎯 Project Objectives

This project demonstrates practical implementation of:

- Full-stack web application development.
- RESTful API design using Spring Boot.
- Authentication and authorization using Spring Security and JWT.
- Relational database integration using Spring Data JPA.
- Email integration using SMTP.
- Docker-based application deployment.
- Cloud deployment using Render and Vercel.
- Environment-based application configuration.

## 👨‍💻 Author

**Aditya Krishnan**

- GitHub: [@adityakrishnan123](https://github.com/adityakrishnan123)

---

⭐ If you find this project interesting, consider giving the repository a star!
