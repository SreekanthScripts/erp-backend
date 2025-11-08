# 🚀 ERP System for Inventory and Sales Management (Spring Boot + MySQL + JWT)

This project is a **backend system for managing inventory, sales, and users** in an ERP environment.  
It provides secure authentication using **JWT tokens**, CRUD APIs for **products and customers**,  
and a MySQL database for persistent data storage.

---

## 🧩 Features Overview

✅ User Authentication (Register & Login with JWT)  
✅ Role-Based Authorization (Admin / User)  
✅ Product Management (CRUD APIs)  
✅ Customer Management (CRUD APIs)  
✅ Secure APIs using Spring Security  
✅ MySQL Database Integration via JPA / Hibernate  
✅ Clean, modular structure following Spring Boot standards  

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-------------|
| **Backend Framework** | Spring Boot 3.5.7 |
| **Security** | Spring Security + JWT |
| **Database** | MySQL 8.0 |
| **ORM** | Hibernate / JPA |
| **Build Tool** | Maven |
| **Language** | Java 21 |
| **Testing Tool** | Postman |
| **IDE** | VS Code / IntelliJ IDEA |

---

## 📁 Project Structure

```
erp-backend-springboot/
│
├── src/
│   ├── main/
│   │   ├── java/com/erp/erp_backend/
│   │   │   ├── config/                # Spring Security & JWT configuration
│   │   │   ├── controller/            # REST controllers for Auth, Product, Customer
│   │   │   ├── entity/                # Entity classes (User, Product, Customer)
│   │   │   ├── repository/            # JPA repositories
│   │   │   ├── security/              # JWT filter and helper classes
│   │   │   ├── service/               # Business logic layer
│   │   │   └── util/                  # JWT utility for token generation/validation
│   │   └── resources/
│   │       ├── application.properties # DB + server configuration
│   │       └── data.sql               # (optional) Seed data
│   └── test/java/                     # JUnit tests (if any)
│
├── pom.xml                            # Maven dependencies
└── README.md                          # Documentation
```

---

## 🧱 Database Schema (MySQL)

### 🧍‍♂️ users
| Field | Type | Description |
|-------|------|--------------|
| id | INT (PK) | Auto-increment primary key |
| username | VARCHAR(255) | Unique username |
| password | VARCHAR(255) | Hashed password (BCrypt) |
| role | VARCHAR(50) | ROLE_USER / ROLE_ADMIN |

### 💼 products
| Field | Type | Description |
|-------|------|--------------|
| id | INT (PK) | Auto-increment primary key |
| name | VARCHAR(255) | Product name |
| price | DOUBLE | Product price |
| quantity | INT | Stock quantity |

### 👥 customers
| Field | Type | Description |
|-------|------|--------------|
| id | INT (PK) | Auto-increment primary key |
| name | VARCHAR(255) | Customer name |
| email | VARCHAR(255) | Email address |
| phone | VARCHAR(15) | Contact number |

---

## 🔄 Application Workflow

### 🧩 1. Authentication Flow
1. **User Registration** → POST `/api/auth/register`
   - Saves username + hashed password (BCrypt) to DB.
2. **User Login** → POST `/api/auth/login`
   - Validates credentials.
   - Returns a **JWT Token**.
3. **Authenticated Access**
   - Every subsequent API call must include:
     ```
     Authorization: Bearer <JWT_TOKEN>
     ```

---

### 📦 2. Product Management Flow
1. Add new product → `POST /api/products`
2. Get all products → `GET /api/products`
3. Update product → `PUT /api/products/{id}`
4. Delete product → `DELETE /api/products/{id}`

---

### 👤 3. Customer Management Flow
1. Add customer → `POST /api/customers`
2. Get all customers → `GET /api/customers`
3. Update customer → `PUT /api/customers/{id}`
4. Delete customer → `DELETE /api/customers/{id}`

---

## 🔐 API Endpoints Summary

| Endpoint | Method | Description | Auth Required |
|-----------|--------|--------------|----------------|
| `/api/auth/register` | POST | Register a new user | ❌ No |
| `/api/auth/login` | POST | Login user and get JWT token | ❌ No |
| `/api/products` | GET | Get all products | ✅ Yes |
| `/api/products` | POST | Create new product | ✅ Yes |
| `/api/products/{id}` | PUT | Update product | ✅ Yes |
| `/api/products/{id}` | DELETE | Delete product | ✅ Yes |
| `/api/customers` | GET | Get all customers | ✅ Yes |
| `/api/customers` | POST | Add customer | ✅ Yes |
| `/api/customers/{id}` | PUT | Update customer | ✅ Yes |
| `/api/customers/{id}` | DELETE | Delete customer | ✅ Yes |

---

## 🧰 Setup & Installation Guide

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/SreekanthScripts/erp-backend-springboot.git
cd erp-backend-springboot
```

### 2️⃣ Configure MySQL
Create a database:
```sql
CREATE DATABASE erp_backend;
```

### 3️⃣ Update `application.properties`
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/erp_backend
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
jwt.secret=mysecretkey
```

### 4️⃣ Build and Run
```bash
mvn clean install
mvn spring-boot:run
```

### 5️⃣ Verify
Open in browser:
```
http://localhost:8080
```
✅ You should see:  
**ERP Backend is running successfully!**

---

## 🧪 Postman Testing

**Register User**
```http
POST http://localhost:8080/api/auth/register
Body (JSON):
{
  "username": "sreekanth",
  "password": "test123"
}
```

**Login User**
```http
POST http://localhost:8080/api/auth/login
Body (JSON):
{
  "username": "sreekanth",
  "password": "test123"
}
```

**Get All Products**
```http
GET http://localhost:8080/api/products
Header:
Authorization: Bearer <your_jwt_token>
```

---

## 🧩 Example Success Response (Login)
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

---

## 🚀 Future Enhancements

- Add **Role-based Access Control (Admin / Manager / User)**
- Implement **Sales Order and Invoice Management**
- Add **Dashboard Analytics (Stock Alerts, Sales Summary)**
- Integrate **React Frontend**
- Add **Email Notifications for Low Stock**

---

## 👨‍💻 Author

**Kavali Sreekanth**  
💼 GitHub: [SreekanthScripts](https://github.com/SreekanthScripts)  
📧 Email: sreekanthkavali3@gmail.com  

---

## 🏁 License
This project is open-source and available under the **MIT License**.
