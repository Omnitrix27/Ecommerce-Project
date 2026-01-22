# 🛒 E-Commerce Web Application (Spring Boot)

A full-stack **E-Commerce Web Application** built using **Spring Boot**, designed to demonstrate core concepts of backend development such as MVC architecture, database integration, authentication, and CRUD operations.

This project provides basic e-commerce functionalities including product management, user authentication, shopping cart operations, and order handling.

---

## 🚀 Features

### 👤 User Module
- User registration and login
- Browse available products
- Add products to cart
- Place orders
- View order history

### 🛠️ Admin Module
- Admin login
- Add new products
- Update existing product details
- Delete products
- Manage inventory

---

## 🏗️ Tech Stack

**Backend**
- Java
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate

**Frontend**
- JSP
- HTML
- CSS
- Bootstrap

**Database**
- MySQL

**Build Tool**
- Maven

**Server**
- Apache Tomcat (embedded)

---

## 📂 Project Structure

src
└── main
├── java
│ └── com.example.ecommerce
│ ├── controller
│ ├── service
│ ├── repository
│ └── model
├── resources
│ └── application.properties
└── webapp
├── WEB-INF
└── jsp


---

## ⚙️ Installation & Setup

### 1️⃣ Prerequisites
- Java JDK 8 or above
- MySQL Server
- Maven
- IDE (IntelliJ / Eclipse / STS)

---

### 2️⃣ Database Setup

Create a database in MySQL:

```sql
CREATE DATABASE ecommerce;

3️⃣ Configure Database

Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

4️⃣ Run the Application

Open project in IDE

Run the main class annotated with @SpringBootApplication

OR use terminal:

mvn spring-boot:run

🌐 Access Application
http://localhost:8080/

📌 Use Case

This project is ideal for:

Learning Spring Boot fundamentals

Understanding MVC architecture

College mini/major projects

Backend developer practice

Interview preparation

🔮 Future Enhancements

Payment gateway integration

Product search & filtering

Order tracking

Role-based authentication

REST API version

📄 License

This project is for educational purposes.

👨‍💻 Author

Shouvik Patra