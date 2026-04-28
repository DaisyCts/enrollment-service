# 🎓 Enrollment Service

The **Enrollment Service** is a Spring Boot–based microservice responsible for managing student enrollments, invoices, and payments in a university course management system.

---

## 📌 Features
- Student enrollment into sessions
- Invoice and payment management
- JWT-based authentication and role-based authorization
- Inter-service communication via Feign
- Service discovery using Eureka
- REST APIs documented with Swagger (OpenAPI)

---

## 🏗️ Architecture
```
Client → API Gateway → Enrollment Service → Database
                        ↓
              Identity Service / Catalog Service
```

---

## 🧩 Tech Stack
- Java 17
- Spring Boot
- Spring Security + JWT
- Spring Data JPA + Hibernate
- MySQL
- Eureka Service Discovery
- OpenFeign
- Swagger (Springdoc OpenAPI)

---

## 🔐 Security
- Stateless JWT authentication
- Bearer token via Authorization header
- Role-based access control using @PreAuthorize

---

## 📖 API Documentation
- Swagger UI: http://localhost:8082/swagger-ui.html
- OpenAPI JSON: http://localhost:8082/v3/api-docs

---

## 🔄 Enrollment Workflow
1. Client sends enrollment request
2. JWT authentication filter validates token
3. Service validates student and session
4. Enrollment and invoice are created
5. Data persisted using JPA
6. Response returned as DTO

---

## ⚙️ Configuration Highlights
```properties
spring.jpa.hibernate.ddl-auto=update
spring.jpa.open-in-view=false
eureka.client.service-url.defaultZone=http://localhost:3761/eureka/
```

---

## 🚀 Run the Service
```bash
mvn spring-boot:run
```

---

## 👨‍💻 Author
Enrollment Microservice
