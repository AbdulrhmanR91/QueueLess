
# QueueLess — Conceptual Data Model

## 1. Overview

QueueLess will use PostgreSQL as its primary
relational database.

The initial data model identifies the main
entities and their relationships.

This is a conceptual model, not a final
database schema.

## 2. Main Entities

### Branch
Represents a physical service center location.

Responsibilities:
- Stores branch information.
- Has multiple available services.
- Has assigned staff and managers.

### Service
Represents a service offered by a branch.

Responsibilities:
- Belongs to a branch.
- Can have multiple tickets.
- Defines the service customers request.

### User
Represents an authenticated system user.

Responsibilities:
- Stores account information.
- Has a system role.
- Can be assigned to one or more branches.

### UserBranchAssignment
Connects employees and managers to branches.

Responsibilities:
- Defines which branches a user can access.
- Supports branch-level authorization.
- Stores the user's branch assignment.

### Ticket
Represents a customer's position in a queue.

Responsibilities:
- Belongs to a branch and service.
- Has a ticket number.
- Maintains its current status.
- Stores its queue creation time.
- Records its booking source (Remote or Walk-in).

### TicketEvent
Records important ticket activities.

Responsibilities:
- References the affected ticket.
- Records the event type.
- Records the actor when applicable.
- Stores the event timestamp.

## 3. Entity Relationships

- A Branch has multiple Services.
- A Branch has multiple Users through
  UserBranchAssignment.
- A Service can have multiple Tickets.
- A Branch can have multiple Tickets.
- A Ticket can have multiple TicketEvents.
- A User can generate multiple TicketEvents
  as an employee or administrator.
- A Ticket belongs to one customer identity,
  but the customer account implementation
  is still to be decided.

## 4. Conceptual Relationships

Branch (1) ─── (Many) Service

Branch (1) ─── (Many) Ticket

Service (1) ─── (Many) Ticket

User (1) ─── (Many) UserBranchAssignment

Branch (1) ─── (Many) UserBranchAssignment

Ticket (1) ─── (Many) TicketEvent

User (1) ─── (Many) TicketEvent

## 5. Data Integrity Considerations

- Every ticket must reference a valid branch.
- Every ticket must reference a valid service.
- The selected service must belong to
  the selected branch.
- Ticket number uniqueness must be enforced
  within the agreed numbering scope.
- Ticket status must follow valid transitions.
- Ticket events must reference valid tickets.
- Branch assignments must be validated
  before granting employee access.

## 6. Open Design Decisions

- Will customers have accounts or use guest access?
- Can a user be assigned to multiple branches?
- Will services be defined separately for
  each branch or shared across branches?
- What is the exact ticket numbering scope?
- Should ticket events be immutable?
- What customer information must be stored?
