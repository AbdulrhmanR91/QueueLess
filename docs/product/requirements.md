# QueueLess — System Requirements

## 1. Product Scope

QueueLess is a web-based Virtual Queue Management
Platform designed for public service centers.

The platform supports both remote and walk-in
customers, allowing them to join a queue, receive
a digital ticket, and track their waiting status.

It also provides staff and administrators with
tools to manage queues, branches, and services.

## 2. Functional Requirements

### Customer

- FR-01: Customers can view available branches.
- FR-02: Customers can view services offered by
  each branch.
- FR-03: Customers can join a queue remotely
  or from inside the service center.
- FR-04: The system generates a digital ticket
  for each successful queue request.
- FR-05: Customers can track their ticket status.
- FR-06: Customers can view the number of people
  ahead of them.
- FR-07: Customers can view an estimated
  waiting time.

### Staff

- FR-08: Staff can view queues assigned to
  their authorized branch.
- FR-09: Staff can call the next eligible customer.
- FR-10: Staff can start providing a service.
- FR-11: Staff can mark a service as completed.
- FR-12: Staff can skip a ticket when necessary.

### Administration

- FR-13: Admins can manage branches.
- FR-14: Admins can manage services.
- FR-15: Admins can manage employees.
- FR-16: Branch Managers can monitor their
  branch queue activity and performance.

### System

- FR-17: The system enforces role-based access
  control.
- FR-18: The system prevents duplicate ticket
  numbers within the defined numbering scope.
- FR-19: The system prevents concurrent
  duplicate customer calls.
- FR-20: The system maintains ticket lifecycle
  states.
- FR-21: The system records important
  ticket activities and status changes.

## 3. Non-Functional Requirements

### Reliability and Consistency

- NFR-01: Ticket generation must maintain
  data consistency under concurrent requests.
- NFR-02: Ticket state transitions must follow
  defined business rules.

### Security

- NFR-03: Protected operations must require
  proper authorization.
- NFR-04: Staff must only access resources
  belonging to their authorized branch.

### Maintainability

- NFR-05: The application should have a
  modular and maintainable architecture.
- NFR-06: Business logic should be separated
  from presentation and infrastructure concerns.

### Performance

- NFR-07: Queue operations should respond
  efficiently under normal expected usage.

## 4. Open Questions

The following decisions must be clarified
before implementing the related business logic:

- Ticket numbering scope and reset policy.
- Queue ordering and priority rules.
- Remote customer arrival confirmation.
- No-show handling and grace periods.
- Ticket cancellation permissions.
- Waiting time estimation formula.
- Multiple active tickets per customer policy.
