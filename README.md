# airbnb-clone-project
## Overview
The Airbnb Clone Project is a full-stack web application that replicates the core features of Airbnb. It focuses on backend development, database design, API integration, and application security. This project simulates a real-world collaborative development environment using Git, CI/CD, and Docker.

## Project Goals
- Build a scalable backend system.
- Design a relational database for users, properties, and bookings.
- Implement secure and efficient RESTful and GraphQL APIs.
- Automate testing and deployment using CI/CD pipelines.

## Tech Stack
- **Backend:** Django
- **Database:** MySQL
- **API:** GraphQL
- **Containerization:** Docker
- **CI/CD:** GitHub Actions

## Team Roles
- **Project Manager:** Oversees project progress, assigns tasks, ensures deadlines are met.
- **Backend Developer:** Implements the server logic using Django, manages APIs, and handles data processing.
- **Database Administrator (DBA):** Designs and maintains the database schema, optimizes queries, ensures data integrity.
- **Frontend Developer:** Develops user interfaces and integrates APIs to display data dynamically.
- **DevOps Engineer:** Sets up Docker containers, CI/CD pipelines, and automates deployment processes.
- **QA Engineer:** Tests the system functionality, security, and performance to ensure high quality.

## Technology Stack
- **Django:** A high-level Python web framework for rapid backend development and RESTful API creation.
- **MySQL:** A relational database for storing structured data such as users, bookings, and payments.
- **GraphQL:** Enables efficient data fetching and provides flexible API queries.
- **Docker:** Ensures consistent environments across development and production using containers.
- **GitHub Actions:** Automates testing, building, and deployment through CI/CD workflows.
- **Nginx:** Serves as a reverse proxy and load balancer for better performance and scalability.

## Database Design

### Entities and Fields

- **User**
  - id (Primary Key)
  - name
  - email
  - password_hash
  - date_joined

- **Property**
  - id (Primary Key)
  - host_id (Foreign Key → User)
  - title
  - location
  - price_per_night

- **Booking**
  - id (Primary Key)
  - user_id (Foreign Key → User)
  - property_id (Foreign Key → Property)
  - check_in_date
  - check_out_date
  - total_price

- **Review**
  - id (Primary Key)
  - booking_id (Foreign Key → Booking)
  - rating
  - comment

- **Payment**
  - id (Primary Key)
  - booking_id (Foreign Key → Booking)
  - amount
  - payment_status
  - transaction_date

### Relationships
- A **User** can own multiple **Properties**.
- A **User** can make multiple **Bookings**.
- Each **Booking** belongs to one **Property** and one **User**.
- Each **Booking** can have one **Payment** and one **Review**.

## Feature Breakdown
- **User Management:** Handles registration, login, authentication, and user profiles.
- **Property Management:** Allows hosts to add, edit, or delete property listings with photos and descriptions.
- **Booking System:** Enables users to search, book, and manage reservations.
- **Payment Processing:** Integrates payment gateways for secure online transactions.
- **Review System:** Lets users leave feedback and ratings for properties.
- **Search and Filtering:** Provides filters like price, location, and date to improve user experience.
- **Admin Dashboard:** Allows administrators to manage users, properties, and bookings.

## API Security
- **Authentication:** Implement JWT or OAuth2 to verify user identity.
- **Authorization:** Ensure only authorized users can access specific endpoints (e.g., hosts managing only their properties).
- **Data Encryption:** Use HTTPS and hash sensitive data like passwords.
- **Rate Limiting:** Prevent abuse by limiting API requests from a single IP.
- **Input Validation:** Prevent SQL injection, XSS, and CSRF attacks.

### Importance
Security ensures protection of user data, prevents unauthorized access to financial transactions, and maintains trust in the platform.

## CI/CD Pipeline

**Continuous Integration (CI):**
Automatically tests and builds code whenever developers push changes to the repository.

**Continuous Deployment (CD):**
Automatically deploys the latest stable build to production or staging environments.

**Tools Used:**
- **GitHub Actions:** For automated testing and deployment workflows.
- **Docker:** For consistent environment configuration.
- **AWS / Heroku / DigitalOcean:** For hosting and deployment.

**Importance:**
CI/CD ensures fast, reliable, and error-free deployment, improving productivity and reducing human errors.

