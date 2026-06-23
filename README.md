# Transaction System Backend

A secure backend application for managing user accounts, financial transactions, and ledger records. Built using Node.js, Express.js, MongoDB, and JWT authentication.

## Features

* User Registration and Login
* JWT-based Authentication & Authorization
* Token Blacklisting for Secure Logout
* Account Management APIs
* Transaction Management APIs
* Ledger Tracking System
* Email Notification Integration
* MongoDB Database Integration
* RESTful API Architecture

## Tech Stack

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication

* JWT (JSON Web Tokens)
* bcryptjs

### Other Libraries

* Nodemailer
* Cookie Parser
* Dotenv

## Project Structure

```text
src
├── config
│   └── db.js
├── controllers
│   ├── auth.controller.js
│   ├── account.controller.js
│   └── transaction.controller.js
├── middleware
│   └── auth.middleware.js
├── models
│   ├── user.model.js
│   ├── account.model.js
│   ├── transaction.model.js
│   ├── ledger.model.js
│   └── blackList.model.js
├── routes
│   ├── auth.routes.js
│   ├── account.routes.js
│   └── transaction.routes.js
├── services
│   └── email.service.js
└── app.js
```

## API Modules

### Authentication

* User Registration
* User Login
* User Logout

### Accounts

* Create Account
* Fetch Account Details
* Update Account Information

### Transactions

* Create Transaction
* View Transaction History
* Ledger Management

## Security Features

* Password Hashing using bcryptjs
* JWT Authentication
* Protected Routes
* Token Blacklisting
* Environment Variable Protection


## Author

Prafful Sinha

GitHub: https://github.com/Praffulsinha
