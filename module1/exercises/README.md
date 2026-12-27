# Hands-on Exercise 1 : In-Memory REST API Development in Node.js

##  Objective
In this exercise, students will develop a **RESTful API** in **Node.js** using **Express.js** and an
**in-memory database** for managing customer data.

## Tasks

### **Setup a Basic Express Server**
- Initialize a new **Node.js project**.
- Install **Express.js**.
- Set up a basic Express server.

### **Define an In-Memory Database**
- Instead of using a database, store customer data in a **JavaScript array**.
- Each customer should have:
    - `id` (integer)
    - `name` (string)
    - `email` (string)
    - `phone` (string)
    - `city` (string)

### **Implement API Endpoints**
Develop the following RESTful routes:

#### **GET /api/customers**
- Return the list of all customers.

#### **GET /api/customers/:id**
- Retrieve a specific customer by ID.
- If the ID is not found, return a **404 error**.

#### **POST /api/customers**
- Accept a **JSON request body** with customer details.
- Add the new customer to the in-memory array.
- Respond with the added customer.

#### **PUT /api/customers/:id**
- Update an existing customer by ID.
- Only modify the provided fields.
- If the ID is not found, return a **404 error**.

#### **DELETE /api/customers/:id**
- Remove a customer by ID.
- Respond with a success message.

### **Test API Using cURL or IntelliJ http client**
- Use **cURL commands** and **IntelliJ http client** to test each endpoint.
- Verify that customer data updates correctly.



### **Version Control**

- Initialize a Git repository to manage the source code and other research artifacts.
- Push the repository to GitHub for remote storage, backup, and collaboration.

---



# **Hands-on Exercise 2:  Web service with the repository pattern**

Extend the application developed in Hands-on Exercise 1 by integrating both PostgreSQL and MongoDB using the Repository Pattern.

## Requirements

1. Database Initialization
- Install and configure PostgreSQL and MongoDB.
- Initialize a new database in each system.
- Define the required relational table in PostgreSQL and collection in MongoDB.
- Ensure that both databases contain the necessary structures to support the application's operations.


```sql
CREATE DATABASE customerdb;

CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100),
  phone VARCHAR(30),
  city VARCHAR(50)
);
```

2. Repository Pattern Implementation
- Define a common repository interface to abstract database operations.
- Implement a PostgreSQL repository using the relational database.
- Implement a MongoDB repository using the NoSQL database.
- Keep database-specific operations inside their respective repository implementations.

3. Database Interchangeability
- The application must support both PostgreSQL and MongoDB.
- Database selection should be configurable (e.g., through application configuration).
- Switching between PostgreSQL and MongoDB must not require any modifications to the client code.

4. Version Control
- Commit all changes to the local Git repository and push them to GitHub for remote storage, backup, and collaboration.

## Expected Outcome

Demonstrate how the Repository Pattern decouples the application from its underlying database technology, allowing PostgreSQL and MongoDB to be interchangeable without changing the client code.