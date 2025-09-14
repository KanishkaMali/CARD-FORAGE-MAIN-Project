# 🪪 Card - Forage (ID Card Generation System)

A **Java Swing desktop application** that allows users to input details through a **graphical interface** and stores them in a **MySQL database**.  
This project demonstrates how to integrate **Java Swing + MySQL** for building a real-world data-driven application.  

---

## 🌟 Key Features
- 🖥️ **User-Friendly GUI** → Built with Java Swing for smooth input experience  
 
- 🔐 **Login System** → Credentials validated against the database  
 
- 🗄️ **Database Integration** → Stores and manages ID card data in MySQL  
 
- 🪪 **ID Card Data Storage** → Name, CRN, DOB, Branch, Contact Info & more  
 
---

## 🛠️ Requirements
- ☕ **Java 18 (JDK 18 or later)**  
- 🛢️ **XAMPP Server** (MySQL on localhost)  
- 🖊️ **IntelliJ IDEA** (recommended IDE)  
- 🔗 **MySQL Connector/J** (JAR for database connectivity)  

---

## 🔄 Workflow
1️⃣ **Login Authentication** → Validates user against `login` table  
2️⃣ **User Input Form** → Data entered via Swing UI  
3️⃣ **Database Save** → Info stored in `generate` table (MySQL)  
4️⃣ **ID Card Data Management** → Centralized storage & retrieval  

---

## 🗄️ Setting Up the Database

```sql
-- Create database
CREATE DATABASE mp;

-- Login table
USE mp;
CREATE TABLE login (
    username VARCHAR(50) NOT NULL,
    pass VARCHAR(50) NOT NULL,
    PRIMARY KEY(username)
);

-- ID Card data table
CREATE TABLE generate (
    name VARCHAR(100),
    crn_number VARCHAR(50),
    age INT,
    dob DATE,
    branch VARCHAR(100),
    years INT,
    phone VARCHAR(20),
    blood_group VARCHAR(5),
    address VARCHAR(255)
);
