
# QueueLess — System Overview

## 1. Architecture Style

QueueLess will initially follow a Modular Monolith
architecture.

The application will have a separate frontend
and backend, while the backend remains a single
deployable application organized into modules.

## 2. Main Components

### Frontend
- Provides interfaces for Customers, Staff,
  Branch Managers, and Admins.
- Communicates with the backend through REST APIs.

### Backend
- Handles business logic and application rules.
- Manages authentication and authorization.
- Processes queue and ticket operations.
- Validates ticket state transitions.

### Database
- PostgreSQL will be the primary database.
- Stores users, branches, services, tickets,
  and activity records.
- Maintains data consistency through transactions
  and database constraints where appropriate.

## 3. Main Backend Modules

- Authentication & Authorization
- User Management
- Branch Management
- Service Management
- Queue Management
- Ticket Management
- Activity Logging

## 4. Communication

- The frontend communicates with the backend
  through REST APIs over HTTP.
- The backend communicates with PostgreSQL
  to retrieve and persist application data.
- Real-time updates through WebSockets are
  planned for a later development phase.

## 5. Architectural Principles

- Separation of concerns.
- Modular and maintainable code.
- Centralized business rule enforcement.
- Server-side authorization.
- Reliable database transactions.
- Avoid unnecessary architectural complexity.

## 6. Technology Stack

- Frontend: HTML, CSS, JavaScript, React, TypeScript.
- Backend: Node.js and Express.js.
- Database: PostgreSQL.
- API Style: REST.
- Authentication: JWT (planned).
- Real-time Communication: WebSockets (later phase).

## 7. Architecture Decisions

- Start with a Modular Monolith instead of
  Microservices.
- Use PostgreSQL as the primary database.
- Keep the frontend and backend separate.
- Introduce additional technologies only
  when justified by actual requirements.
