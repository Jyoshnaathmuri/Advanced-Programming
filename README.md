# Smart Electricity Management – Microservices Application (KF7014 Advanced Programming)

## Overview
This project was completed as part of the **KF7014 Advanced Programming** module at Northumbria University. It implements a microservices-based system for smart electricity management across multiple cities in the North East region. The solution simulates electricity consumption data from citizens, processes it through multiple electricity providers, and aggregates the results in a central Smart City service.

## System Architecture
The application follows a **Java-based microservices architecture** with the following components:

### 🔹 Citizen Microservice
- Simulates electricity usage for citizens and smart meters  
- Supports manual entry and automated kWh generation  
- Sends meter readings to the contracted electricity provider

### 🔹 Electricity Provider Microservices (A, B, C)
- Each provider receives and stores consumption data  
- Exposes REST APIs to interact with citizens and Smart City  
- Implements validation, storage, and logging  
- Uses its own database for data persistence

### 🔹 Smart City Microservice
- Requests raw consumption data from all provider services  
- Aggregates data at city-wide and provider levels  
- Stores aggregated analytics in its database for later use  
- Coordinates the simulation via the Main Program

### 🔹 Main Program
Simulates:
- 1 Smart City service  
- 3 Provider services  
- 100 manual-entry citizens  
- 50 smart meters per provider

It manages execution order, service start-up, and overall workflow.

### 🔹 Testing Project
- Contains unit tests for microservice functions  
- Validates API responses  
- Ensures reliability of communication between services

### 🔹 Data Folder
Stores:
- Database files  
- Sample usage data  
- Generated output from system runs  

---

## Technologies Used
- **Java (Object-Oriented Programming)**
- **REST APIs**
- **Microservices Architecture**
- **API Gateway**
- **Databases** (e.g., MongoDB / SQLite depending on implementation)
- **Exception Handling & Logging**
- **JUnit Testing**
- **JSON Communication**

---

## Key Features
- Independent microservices with their own database  
- Secure and structured RESTful communication  
- Data aggregation for Smart City analytics  
- Unit testing for service validation  
- Error handling and application-level security  
- Clean code structure and technical documentation  

---

## Skills Demonstrated
- Microservices design & architecture  
- Java programming (OOP principles)  
- API development and integration  
- Data persistence and database management  
- Problem-solving through modular design  
- Testing and validation using JUnit  
- Technical writing and documentation  

---

## Educational Context
This project demonstrates the ability to design and build a multi-component distributed system following **best practices in modern software engineering**, fulfilling the requirements of the **KF7014 Advanced Programming** module.
