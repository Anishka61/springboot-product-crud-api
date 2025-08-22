# 🛒 Product API : Spring Boot CRUD with MySQL

🚀 A robust and scalable Spring Boot-based RESTful API project designed to perform *CRUD operations on Product entities*, integrated with **MySQL**, using clean architecture and modular design for better maintainability and scalability.

---

## 🎯 Objectives

- ✅ Develop RESTful APIs using Spring Boot  
- ✅ Perform end-to-end CRUD operations with MySQL database  
- ✅ Implement clean separation of concerns (Controller, DAO, Entity, Repository)  
- ✅ Ensure structured project architecture following best practices  
- ✅ Scalable codebase for real-time backend development and integration  

---

## 🗂 Project Structure Overview

<table>
  <tr>
    <td valign="top" width="25%">

<pre>
springboot-crud-api
├── src
│   ├── main/java
│   │   └── com.anishka.springbootcrud
│   │       ├── controller
│   │       │   └── ProductController.java        # Handles HTTP requests (GET, POST, PUT, DELETE)
│   │       ├── dao
│   │       │   └── ProductDao.java               # Business logic layer for product operations
│   │       ├── entity
│   │       │   └── Product.java                  # Entity mapped to MySQL DB table
│   │       ├── repository
│   │       │   └── ProductRepository.java        # JPA Repository interface
│   │       ├── responses
│   │       │   └── ResponseStructure.java        # Custom response wrapper for consistency
│   │       └── SpringbootCrudApiApplication.java # Main class
│
│   ├── main/resources
│   │   ├── application.properties                # DB config and server settings
│   │   ├── static                                # Static files (optional for front-end)
│   │   └── templates                             # Thymeleaf templates (if used)
│
│   └── test/java                                 # Unit and integration tests (to be added)
│
├── pom.xml                                       # Maven dependencies and plugins
├── mvnw, mvnw.cmd                                # Maven wrapper
├── target                                        # Compiled build output
</pre>

</td>
<td valign="top" width="55%">
  <!-- Replace this with your own screenshot later -->
  <img src="https://via.placeholder.com/600x400.png?text=Project+Structure" alt="Project Structure" width="100%" />
</td>
</tr>
</table> 

---

## 🌐 Technologies Used

- *Java 17* – Backend programming language  
- *Spring Boot* – Backend framework for building APIs  
- *Spring Data JPA* – ORM for database interaction  
- *MySQL* – Relational database for persistent storage  
- *Maven* – Project management and dependency tool  
- *Eclipse IDE / IntelliJ IDEA* – Development environment  
- *Postman* – API testing  
- *Git & GitHub* – Version control system  

---

## ✨ Key Features

- ✅ *RESTful API Design* using Spring Boot  
- ✅ *Modular Architecture* with clear separation of concerns  
- ✅ *CRUD Functionality*: Create, Read, Update, Delete for products  
- ✅ *Database Integration* using Spring Data JPA and MySQL  
- ✅ *Custom Response Wrapping* using ResponseStructure.java  
- ✅ *Scalable Project Template* for enterprise-level apps  
- ✅ *Maven-Based Build* and dependency management  

---

## 📦 API Endpoints

| Method | Endpoint        | Description           |
|--------|-----------------|-----------------------|
| POST   | /products       | Create a new product  |
| GET    | /products       | Get all products      |
| GET    | /products/{id}  | Get a product by ID   |
| PUT    | /products/{id}  | Update product by ID  |
| DELETE | /products/{id}  | Delete product by ID  |

---

📌 Sample API Test (Postman Screenshot – Add your own later):  
![Postman API Test](https://via.placeholder.com/600x300.png?text=Postman+API+Test)

---

<h1 align="center">🛒 Product API : API Automation Framework</h1>
 
🚀 A scalable and efficient API automation framework designed to validate and test Product API services, ensuring seamless integration, data integrity, and performance.

---

### 🎯 Automation Objectives
✔ Automate end-to-end API testing with CRUD operations <br>
✔ Validate API responses and data accuracy <br>
✔ Implement data-driven testing for broader coverage <br>
✔ Generate detailed execution reports <br>
✔ Ensure modular, maintainable, and scalable framework design <br>

<!-- Replace these with your own screenshots later -->
![Automation Test Screenshot 1](https://via.placeholder.com/600x300.png?text=Automation+Test+1)  
![Automation Test Screenshot 2](https://via.placeholder.com/600x300.png?text=Automation+Test+2)

---

## ✨ Author
**Anishka Mudholkar**  
📌 [GitHub](https://github.com/Anishka61)  
📌 [LinkedIn](https://www.linkedin.com/in/anishka-mudholkar)  

