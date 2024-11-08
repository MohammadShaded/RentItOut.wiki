# RentItOut Wiki
![download](https://github.com/user-attachments/assets/8dcec20e-65ae-4e43-adb2-763012a28109)

## Table of Contents

- [Project Overview](#Project-Overview)
- [Core Features](#Core-Features)
- [Technology Stack](#Technology-Stack)
- [Project Architecture](#Project-Architecture)
- [Third-Party Integrations](#Third-Party-Integrations)
- [Development Workflow](#Development-Workflow)
- [Database Schema](#Database-Schema)
- [API Documentation](./API-Documentation)
- [Installation](./Installation)





# Project Overview

The **RentItOut** project is a peer-to-peer rental platform built with Node.js, Express, and MySQL (hosted on AWS RDS). The platform enables users to list, browse, and rent items securely, supporting sustainable consumption by allowing users to share items instead of purchasing them. The platform architecture follows a Model-Route-Controller (MRC) design, promoting modularity and maintainability.

---

### Team Members
- **Mohammad Shadid**
- **Baha Alawneh**
- **Nassar Harashi**
- **Ayman Abu Hijle**

# Core Features

1. **User Authentication**
   - **Email & Password Login**: Secure user login and registration using email and password.
   - **OAuth 2.0 with Google**: Simplifies the login process with Google sign-in using OAuth 2.0, allowing users to access the platform with their Google account securely.

2. **Item Management**
   - **CRUD Operations**: Users with the "Owner" role can create, read, update, and delete items. Each item includes details such as name, description, category, and rental price.
   - **Trending Items**: Lists popular or highly-rated items for easier discovery by other users.
   - **Favorites**: Users can add items to a favorites list, allowing quick access to frequently viewed or rented items.

3. **Rental Management**
   - **Rental Transactions**: Users can create rental transactions, specifying the rental duration, associated fees, and payment terms.
   - **Status Tracking**: Rental transactions have multiple statuses (active, completed, canceled) to allow users and admins to track the lifecycle of each rental.

4. **Location Services**
   - **Distance Calculation**: The Matrix V2 API calculates the real-time distance between a user’s location and item location, enabling users to see items nearby or within a certain radius.
   - **Location-Based Search**: Users can filter items based on geographic location to find nearby rental options, making transactions more accessible and convenient.

5. **Payment Processing**
   - **Secure Payments**: Facilitates payments for rentals, ensuring that transactions are secure and logged in the database.
   - **Refunds**: Users can request refunds if certain conditions are met, and admins can review and approve these requests.
   - **Transaction History**: Users can view a history of their payments and transactions for easy tracking.

---

## Technical Architecture

### Technology Stack

- **Backend**: Built with Node.js and Express.js, providing a scalable and efficient backend server.
- **Database**: MySQL, hosted on AWS RDS, which offers managed, secure, and scalable storage for application data.
- **Authentication**: JWT-based authentication for secure session management, along with Google OAuth 2.0 for optional Google sign-in.
- **Documentation**: Swagger and Apidog for API documentation and easy testing of endpoints.
- **Third-Party Integrations**:
   - **OAuth 2.0**: Allows users to sign in securely using their Google accounts.
   - **Matrix V2 API**: Provides real-time distance calculations for improved location-based filtering.

### Project Structure

- **Model-Route-Controller Architecture**: The platform uses an MRC design pattern for efficient management and separation of concerns.
   - **Model Layer**: Contains logic for interacting with the MySQL database for users, items, rentals, and payments.
   - **Controller Layer**: Defines the business logic for each operation, managing data manipulation and API responses.
   - **Route Layer**: Defines HTTP routes for the API, directing requests to the appropriate controllers.  
  
![image](https://github.com/user-attachments/assets/09ced717-9c55-4cac-b950-27b9b935748e)

---
## Third-Party Integrations

1. **OAuth 2.0 for Google Login**:
   - **Purpose**: Simplifies user onboarding by allowing sign-in with Google accounts, which adds a layer of convenience and security.
   - **Integration**: Uses `passport-google-oauth20` to manage the OAuth 2.0 process, enabling users to log in without creating new credentials.

2. **Matrix V2 API for Distance Calculations**:
   - **Purpose**: Calculates accurate distances between users and items to facilitate location-based searching.
   - **Integration**: Distance calculation is integrated with the rental and search functionalities, providing real-time data on item proximity, which is particularly helpful for finding local rentals.

---
## Platform Functionalities and API Overview

### User Management

- **Registration & Login**: Standard registration and email-password login, along with Google OAuth 2.0 login.
- **Profile Management**: Users can view and update their profiles and add items to favorites.
- **Password Recovery**: Secure password reset and recovery using email tokens.

### Item Management

- **Item CRUD**: Endpoints for creating, reading, updating, and deleting items, with added options for setting location, category, and availability status.
- **Location-Based Filtering**: Allows users to search for items within a certain distance using real-time distance calculations from the Matrix V2 API.

### Rental Management

- **Create Rentals**: Endpoints to create rental transactions, including setting rental period, status updates, and canceling if needed.
- **Rental Status Management**: Tracks rental statuses (active, completed, canceled) and provides status updates throughout the rental lifecycle.

### Payment Processing

- **Payment & Refunds**: Enables secure payments for rentals, with refund requests that admins can review and process.
- **Transaction History**: Retrieves users’ payment history for completed rentals.

### Admin Controls

- **User Role Management**: Allow
s admins to view users by role and manage user access levels.
- **Flagged Content Moderation**: Admins can view and update the status of flagged content to maintain platform standards.
- **Platform Analytics**: Provides insights into rentals, revenue, and user activity.
---
## Development Workflow
### Branching Strategy:

- **Main Branch:** Contains stable production-ready code.  
- **Development Branches:** Each new feature is developed in its branch and merged into the main branch through pull requests after review.  
- **Collaboration:** With four team members, GitHub serves as the primary tool for collaboration, using GitHub Issues and pull requests to track progress and resolve bugs.

---
## Database Schema
![schema-1](https://github.com/user-attachments/assets/f68840fd-d02f-4254-950c-631669a20663)

