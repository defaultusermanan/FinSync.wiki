# Architecture Overview

## Backend

The backend is built using **Node.js** and **Express**, with a **GraphQL API** powered by Apollo Server. It uses **MongoDB** as the database and **Mongoose** for schema modeling. Authentication is handled using **Passport.js**, and sessions are securely stored in MongoDB using **express-session**.

### Key Components

- **GraphQL Resolvers**: Located in `backend/resolvers/`, these handle the logic for GraphQL queries and mutations.
- **GraphQL Type Definitions**: Located in `backend/typeDefs/`, these define the schema for the GraphQL API.
- **Database Models**: Located in `backend/models/`, these define the MongoDB schemas using Mongoose.
- **Authentication**: Configured in `backend/passport/`, this handles user authentication using Passport.js.
- **Server Entry Point**: The main server logic is in `backend/index.js`.

---

## Frontend

The frontend is a **React.js** application built with **Vite** for fast builds. It uses **Apollo Client** for GraphQL queries and mutations, **Tailwind CSS** for styling, and **Chart.js** for data visualization.

### Key Components

- **React Components**: Located in `frontend/src/`, these handle the UI and user interactions.
- **Routing**: Managed using **React Router DOM** for seamless navigation.
- **State Management**: Apollo Client is used for managing GraphQL data and caching.
- **Static Files**: Located in `frontend/public/`, these include assets like images and icons.

---

## Directory Structure

```
.
├── backend/               # Server-side implementation
│   ├── db/                # MongoDB connection
│   ├── dummyData/         # Mock user and transaction data
│   ├── models/            # Mongoose schemas
│   ├── passport/          # Authentication config
│   ├── resolvers/         # GraphQL resolvers
│   ├── typeDefs/          # GraphQL schema definitions
│   └── index.js           # Server entry point
├── frontend/              # Client-side implementation
│   ├── src/               # React app source code
│   ├── public/            # Static files
│   ├── package.json       # Frontend dependencies
│   └── index.html         # Entry point for Vite
└── package.json           # Root project dependencies
```

---

## Key Notes

### Caching
Apollo Client is configured to cache GraphQL query results, ensuring faster responses for repeated requests.

### Security
- Sessions are stored securely using MongoDB and are HTTP-only, preventing JavaScript access.
- Passwords are hashed with bcrypt.