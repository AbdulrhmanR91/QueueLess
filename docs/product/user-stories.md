
# QueueLess — User Stories

## 1. Customer Stories

### US-CUS-01: View Branches
As a Customer,
I want to view available branches,
So that I can choose where to receive a service.

**Acceptance Criteria:**
- Available branches are displayed.
- Each branch shows its basic information.
- Unavailable branches cannot be selected.

### US-CUS-02: View Services
As a Customer,
I want to view services offered by a branch,
So that I can select the service I need.

**Acceptance Criteria:**
- Services belong to a specific branch.
- Only available services can be selected.

### US-CUS-03: Join a Queue
As a Customer,
I want to join a queue remotely or inside
the service center,
So that I can obtain a digital ticket.

**Acceptance Criteria:**
- The customer selects a branch and service.
- The system generates a unique ticket.
- The ticket is associated with the selected branch
  and service.
- The customer receives ticket information.

### US-CUS-04: Track a Ticket
As a Customer,
I want to track my ticket status,
So that I know my current queue position.

**Acceptance Criteria:**
- The current ticket status is displayed.
- The number of people ahead is displayed.
- Estimated waiting time is displayed.
- The information reflects the latest available
  queue data.

---

## 2. Staff Stories

### US-STF-01: View Assigned Queue
As a Staff Member,
I want to view the queue assigned to my branch,
So that I can manage waiting customers.

**Acceptance Criteria:**
- Staff can view their authorized branch queues.
- Tickets display their current status.
- Staff cannot access unauthorized branches.

### US-STF-02: Call Next Customer
As a Staff Member,
I want to call the next eligible customer,
So that I can start serving customers in order.

**Acceptance Criteria:**
- The system selects an eligible waiting ticket.
- The ticket status changes to Called.
- The same ticket cannot be called twice
  through concurrent requests.

### US-STF-03: Start Service
As a Staff Member,
I want to mark a called ticket as In Service,
So that the system knows service has started.

**Acceptance Criteria:**
- Only a Called ticket can start service.
- The ticket status changes to In Service.

### US-STF-04: Complete Service
As a Staff Member,
I want to complete a service,
So that the ticket is removed from the active queue.

**Acceptance Criteria:**
- Only an In Service ticket can be completed.
- The ticket status changes to Completed.

### US-STF-05: Skip a Ticket
As a Staff Member,
I want to skip a ticket when necessary,
So that the queue can continue when a customer
cannot be served.

**Acceptance Criteria:**
- The ticket status changes to Skipped.
- The operation is recorded in the activity history.

---

## 3. Branch Manager Stories

### US-MGR-01: Monitor Branch
As a Branch Manager,
I want to monitor my branch queue activity,
So that I can understand its operational performance.

**Acceptance Criteria:**
- The manager can view branch queue activity.
- The manager can monitor ticket statistics.
- The manager cannot access unauthorized branches.

---

## 4. Admin Stories

### US-ADM-01: Manage Branches
As an Admin,
I want to create, update, and manage branches,
So that the platform can support multiple locations.

### US-ADM-02: Manage Services
As an Admin,
I want to manage services offered by branches,
So that customers can select available services.

### US-ADM-03: Manage Employees
As an Admin,
I want to manage employee accounts and
their branch assignments,
So that staff members have appropriate access.

---

## 5. System-Level Stories

### US-SYS-01: Maintain Unique Tickets
As a System,
I want to generate unique ticket numbers
even under concurrent requests,
So that customers never receive duplicate tickets.

### US-SYS-02: Enforce Ticket Lifecycle
As a System,
I want to enforce valid ticket state transitions,
So that tickets follow a consistent lifecycle.

### US-SYS-03: Record Activities
As a System,
I want to record important ticket activities,
So that operations can be audited and traced.
