# Rental Management App (JavaFX + MySQL)

Academic JavaFX desktop application developed at UQTR (Computer Science – Data Science option).
This project demonstrates a **clean MVC architecture**, database persistence, and a user-oriented desktop interface for managing and renting real estate properties.

---

## Overview

The application allows users to manage and rent different types of properties:
- rooms,
- apartments,
- houses.

Visitors can browse and filter listings, view detailed information and images, create an account, log in, and book or rent a property.
The system is designed with **maintainability, validation, and usability** in mind.

---

## Main Features

- JavaFX UI using FXML and CSS
- MVC separation (controllers, services, data access)
- Property listing and detailed views
- Dynamic image carousel per property
- Advanced form validation (price, dates, capacity, required fields)
- User authentication (registration & login)
- Property booking / renting workflow
- Search and filtering by location, address and price
- MySQL database persistence

---

## Tech Stack

- Java
- JavaFX (FXML, CSS)
- MySQL
- MVC architecture
- Git

---

## Repository Structure

javafx-rental-management/
├─ javafx-rental-management_GitHub_Ready/
│  ├─ src/                   # Java source code and JavaFX resources
│  │  └─ locationLogement/
│  │
│  └─ sql/                   # MySQL SQL scripts (tables and constraints)
│
├─ README.md                  # Project overview and setup instructions
└─ User_Manual.md             # Application usage guide


```


---

## Development Environment & Database Configuration

### IntelliJ IDEA (Required)

This application is intended to be **developed and executed within IntelliJ IDEA**.

Before running the application, ensure that:
- The project is opened in IntelliJ IDEA
- JavaFX is properly configured
- IntelliJ Database Tools are enabled

---

### MySQL Configuration (localhost)

The application uses a **local MySQL database** with the following configuration:

- **Host:** `localhost`
- **Port:** `3306`
- **Database name:** `locationloge`
- **User:** `root`
- **Authentication:** User & Password
- **JDBC URL:**
  ```
  jdbc:mysql://localhost:3306/locationloge
  ```

This configuration must be consistent across:
- IntelliJ database connection,
- MySQL server,
- application configuration file.

>  The application expects the database to be available on **localhost**.

---

### Database Setup (Mandatory)

Before using the application, the database schema must be initialized.

1. Open **MySQL Workbench** (or any MySQL-compatible client)
2. Connect to the local MySQL server
3. Create the database `locationloge` if it does not exist
4. Execute **all SQL scripts** located in the `sql/` package

These scripts create:
- required tables,
- relationships,
- constraints used by the application.

📌 **Important:**  
The application will not function correctly if these SQL scripts are not executed.

---

### IntelliJ Database Validation (Recommended)

In IntelliJ IDEA:
1. Open the **Database** tool window
2. Configure a MySQL data source using the settings above
3. Test the connection
4. Verify that all tables are visible

This step ensures proper synchronization between the application and the database.

---

## Running the Application

- Open the project in **IntelliJ IDEA**
- Ensure MySQL server is running
- Verify database connection
- Run the main application class

---

## User Guide

A detailed usage guide based on the application demonstration is available here:

 **`User_Manual.md`**

---

## Notes

- Database credentials must remain local and private
- The application is designed for local development and demonstration
- Cloud or remote database deployment is not configured

---

## Conclusion

This project showcases:
- a complete JavaFX desktop application,
- user authentication and booking workflow,
- robust validation and filtering mechanisms,
- a maintainable MVC software architecture.

