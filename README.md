# Node.js Authentication API

This is a simple RESTful API for user authentication (signup and login) built with Node.js, Express, and MongoDB.

## Features

- User registration
- User login
- JWT-based authentication

## Technologies Used

- Node.js
- Express.js
- MongoDB (with Mongoose)
- JSON Web Token (JWT)
- bcrypt
- dotenv

## Prerequisites

- Node.js (v14 or later)
- npm
- A MongoDB Atlas account or a local MongoDB instance

## Installation

1.  Clone the repository:
    ```bash
    git clone <repository-url>
    ```
2.  Navigate to the project directory:
    ```bash
    cd <project-directory>
    ```
3.  Install dependencies:
    ```bash
    npm install
    ```

## Configuration

1.  Create a `.env` file in the root of the project.
2.  Add the following environment variables to the `.env` file:

    ```
    PORT=3000
    MONGODB_URI=<your_mongodb_connection_string>
    JWT_SECRET=<your_jwt_secret>
    ```

## Running the Application

- To run the application in development mode (with nodemon):
  ```bash
  npm run dev
  ```
- To run the application in production:
  ```bash
  npm start
  ```

## API Endpoints

- `POST /api/auth/signup`: Register a new user.
  - Request body: `{ "email": "user@example.com", "password": "yourpassword" }`
- `POST /api/auth/login`: Log in an existing user.
  - Request body: `{ "email": "user@example.com", "password": "yourpassword" }`
