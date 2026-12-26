
# QueueLess — Business Rules

## 1. Ticket Generation

- BR-01: Every successful queue request must
  generate a digital ticket.
- BR-02: Each ticket must belong to a branch
  and a specific service.
- BR-03: Ticket numbers must not be duplicated
  within the defined numbering scope.
- BR-04: Concurrent ticket requests must be
  handled safely.

## 2. Queue Management

- BR-05: Remote and walk-in customers must
  enter the same logical queue for the
  selected branch and service.
- BR-06: Only eligible Waiting tickets can
  be selected by the Call Next operation.
- BR-07: A ticket must not be called twice
  by concurrent staff operations.
- BR-08: Staff can only manage queues in
  their authorized branch assignments.

## 3. Ticket Lifecycle

The system recognizes the following states:

- Waiting
- Called
- In Service
- Completed
- Skipped
- Cancelled

Every ticket status change must follow
the defined lifecycle rules.

Proposed normal flow:

Waiting → Called → In Service → Completed

A ticket may also be Skipped or Cancelled
according to the applicable business rules.

The exact transition conditions must be
validated before backend implementation.

## 4. Waiting Time Estimation

- BR-09: The system should estimate waiting
  time based on the number of people ahead
  and average service duration.
- BR-10: Estimated waiting time is not
  a guaranteed appointment time.
- BR-11: The estimate may change as queue
  activity changes.

## 5. Activity Logging

- BR-12: Important ticket operations must
  be recorded.
- BR-13: Activity records should identify
  the operation, affected ticket, actor,
  and timestamp.
- BR-14: Important status changes must be
  traceable.

## 6. Security Rules

- BR-15: Customers can only access their
  own tickets.
- BR-16: Staff cannot manage unauthorized
  branches.
- BR-17: Branch Managers can only monitor
  their assigned branches.
- BR-18: Administrative operations must
  require the appropriate permissions.

## 7. Open Business Decisions

The following rules require further
clarification before implementation:

- Ticket numbering scope and daily reset.
- Queue ordering and priority policy.
- Remote customer arrival confirmation.
- No-show handling and grace period.
- Ticket cancellation conditions.
- Whether skipped tickets can be recalled.
- Multiple active tickets per customer.
- Exact allowed ticket state transitions.
- Waiting time estimation formula.
