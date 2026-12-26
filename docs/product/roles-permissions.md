
# QueueLess — Roles & Permissions

## 1. User Roles

### Customer
- Views available branches and services.
- Joins queues remotely or at the service center.
- Tracks their own tickets.

### Staff
- Manages queues in assigned branches.
- Calls the next eligible customer.
- Starts and completes services.
- Skips tickets when necessary.

### Branch Manager
- Monitors queue activity in the assigned branch.
- Views branch performance and ticket statistics.

### Admin
- Has platform-wide administrative access.
- Manages branches, services, and employees.
- Can access platform-wide operational data.

## 2. Permission Matrix

| Permission | Customer | Staff | Branch Manager | Admin |
|---|---|---|---|---|
| View public branches | Yes | Yes | Yes | Yes |
| Get a ticket | Yes | No | No | Yes |
| Track own ticket | Yes | No | No | Yes |
| View branch queue | No | Yes | Yes | Yes |
| Call next customer | No | Yes | No | Yes |
| Start service | No | Yes | No | Yes |
| Complete service | No | Yes | No | Yes |
| Skip ticket | No | Yes | No | Yes |
| Manage branches | No | No | No | Yes |
| Manage services | No | No | No | Yes |
| Manage employees | No | No | No | Yes |
| View branch performance | No | No | Yes | Yes |

## 3. Access Control Rules

### Customer Access
- Customers can only access their own tickets.
- Customers cannot access staff management operations.

### Staff Access
- Staff can only manage queues belonging to
  their authorized branch assignments.
- Staff cannot manage branches or employees.

### Branch Manager Access
- Branch Managers can only monitor their
  assigned branch.
- Branch Managers cannot access platform-wide
  administrative operations.

### Admin Access
- Admins can manage all branches and services.
- Admins can manage employee assignments.
- Admins have platform-wide administrative access.

## 4. Security Principles

- Every protected operation must verify
  the user's authentication.
- Every protected operation must verify
  the user's permissions.
- Resource ownership and branch assignments
  must be checked on the server.
- Hiding a button in the frontend is not
  sufficient access control.

## 5. Open Questions

- Can a Staff member work in multiple branches?
- Can a Branch Manager manage employees
  within their branch?
- Should Admin be allowed to perform
  staff queue operations?
- How will customers securely access
  their tickets without seeing other tickets?
