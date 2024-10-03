# Car Rental System Backend

## Overview

The Car Rental System is a comprehensive backend solution that manages car rentals, customers, reservations, and payment processing. This project is developed using **Spring** and **Spring Boot** to ensure scalability and efficient handling of large amounts of data. The system provides essential functionalities for managing rental cars, user accounts, and bookings while maintaining data security and integrity.

## Technologies Used
- **Java**
- **Spring Framework**
- **Spring Boot**
- **IntelliJ IDEA**
- **MySQL** (for database)

## Key Features
- **User Authentication**: Secure login and registration for customers and admins.
- **Car Management**: Add, update, and remove cars from the fleet.
- **Reservation System**: Allows users to search for available cars, make reservations, and manage their bookings.
- **Payment Processing**: Integration for handling rental payments.
- **Admin Panel**: Manage cars, users, reservations, and reporting.
- **Services**: Allow the user to request specific features for the reservation. 
- **Notification**: Keeps customers informed with notifications for booking confirmations, cancellations, due dates, and reminders.

## Developers
- Shahd Khader
- Abdallah Al Sholi

## UML Diagram

For a visual overview of the system architecture, you can view the UML diagram 👉🏻[here](https://drive.google.com/file/d/1CmrfsILrOAQLNmgugaH4JFNJBqGSfIIs/view?usp=sharing).

---



## Getting Started

### Prerequisites

Make sure you have the following installed:

- **Java JDK 17** or higher
- **Maven** (for dependency management)
- **MySQL** (for database)
- **IntelliJ IDEA** (for development)

### Setup Instructions

1. **Clone the Repository**
    ```bash
    git clone https://github.com/shahdkhadr/RentalSysytem.git
    ```

2. **Install Dependencies**
    Use Maven to install all the dependencies required for the project.
    ```bash
    mvn clean install
    ```



For a full list of available API endpoints and their usage, please refer to the [API Documentation]().


## Repository Structure

```bash
|-- src
|   |-- main
|   |   |-- java
|   |   |   |-- com/rentalsystem
|   |   |   |   |-- controller
|   |   |   |   |-- model
|   |   |   |   |-- repository
|   |   |   |   |-- service
|   |-- test
|       |-- java
|           |-- com/rentalsystem
|               |-- tests
|-- pom.xml
|-- README.md
---

