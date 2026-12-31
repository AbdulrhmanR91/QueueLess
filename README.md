# QueueLess

### Smart Queue Management & Virtual Ticketing Platform

QueueLess is a web-based platform designed to modernize queue management in public service centers.

It enables customers to join virtual queues remotely or directly from a service center, receive digital tickets, and track their queue status and estimated waiting time.

The platform also provides staff with tools to manage customer queues and administrators with centralized control over branches, services, and employees.

**Project Status:** Sprint 1 — Web & Frontend Foundations 🚧

The first QueueLess informational landing page has been implemented using HTML and CSS.

![QueueLess Overview](docs/diagrams/07_queueless-overview.webp)

---

## 🎯 The Problem

Traditional queue management in public service centers often creates challenges for both customers and employees:

- Customers cannot easily track their queue position or know when they will be served.
- Long and unpredictable waiting times lead to wasted time and inconvenience.
- Employees struggle to organize queues and manage customer flow efficiently.
- Service centers lack effective tools to monitor queue activity and operational performance.

## 💡 The Solution

QueueLess aims to provide a centralized digital queue management system that organizes the entire customer waiting process.

Customers can join a queue remotely or from inside the service center, receive a digital ticket, and monitor their waiting progress.

Meanwhile, employees can manage queues through dedicated interfaces, while administrators oversee branches, services, and employees.

---

## ✨ Planned Features

### For Customers
- Browse available branches and services.
- Join a queue remotely or from inside the service center.
- Receive a digital queue ticket.
- Track ticket status and queue position.
- View estimated waiting time.

### For Staff
- View queues assigned to authorized branches.
- Call the next eligible customer.
- Start and complete customer services.
- Skip tickets when necessary.

### For Branch Managers
- Monitor branch queue activity.
- View branch performance and ticket statistics.
- Track operational activity within assigned branches.

### For Administrators
- Manage branches and services.
- Manage employee accounts and branch assignments.
- Monitor platform-wide operations.

---

## 🔄 How It Works

QueueLess follows a simple customer journey:

1. **Select Branch & Service** — Choose the desired branch and service.
2. **Get a Ticket** — Join the virtual queue and receive a digital ticket.
3. **Track Your Queue** — Monitor your position and estimated waiting time.
4. **Get Called** — Staff calls the next eligible customer.
5. **Complete Service** — The employee completes the service and the ticket status is updated.

### Customer Entry Channels

Customers can join the same logical queue through two channels:

- **Remote Booking:** Join the queue from anywhere.
- **Walk-in Booking:** Obtain a digital ticket directly at the service center.

### Product Workflow

![QueueLess Product Workflow](docs/diagrams/01_product_workflow.png)

### Ticket Lifecycle

Tickets move through defined states during the service process:

`Waiting → Called → In Service → Completed`

Additional states include `Skipped` and `Cancelled`, subject to the applicable business rules.

![QueueLess Ticket Lifecycle](docs/diagrams/02_ticket_lifecycle.png)

---

## 👥 User Roles

QueueLess supports four main user roles:

| Role | Responsibility |
|---|---|
| Customer | Join queues and track personal tickets |
| Staff | Manage queues and serve customers |
| Branch Manager | Monitor branch operations and performance |
| Admin | Manage branches, services, and employees |

### Roles & Permissions

![QueueLess Roles and Permissions](docs/diagrams/03_roles_permissions.png)

---

## 🏗️ System Architecture

QueueLess is planned around a **Modular Monolith** architecture.

The frontend and backend will be separate applications. The backend will be organized into independent modules while remaining a single deployable application.

### Proposed Technology Stack

| Layer | Technology |
|---|---|
| Web Foundations | HTML, CSS, JavaScript |
| Frontend Framework | React, TypeScript |
| Backend Runtime | Node.js |
| Backend Framework | Express.js |
| Database | PostgreSQL |
| API Style | REST APIs |
| Authentication | JWT (Planned) |
| Access Control | Role-Based Access Control (RBAC) |
| Real-time Communication | WebSockets (Planned) |
| Version Control | Git & GitHub |
| Deployment | Cloud Deployment (Planned) |

### Initial Architecture Diagram

![QueueLess System Architecture](docs/diagrams/04_initial_architecture.png)

---

## ⚙️ Core Engineering Challenges

QueueLess is designed to address important software engineering challenges:

- **Concurrency Control:** Prevent duplicate ticket numbers during simultaneous requests.
- **Ticket Lifecycle Management:** Enforce valid ticket states and transitions.
- **Role-Based Access Control:** Restrict operations according to user roles and branch assignments.
- **Queue Consistency:** Prevent multiple staff members from calling the same ticket.
- **Waiting Time Estimation:** Estimate waiting time based on queue activity and average service duration.
- **Activity Logging:** Maintain a traceable history of important system operations.
- **Data Integrity:** Maintain consistent relationships between branches, services, users, and tickets.

### Core Engineering Rules

![QueueLess Core Engineering Rules](docs/diagrams/06_core_engineering_rules.png)

---

## 📊 Sprint 0 — Project Foundations

Sprint 0 established the initial foundations of QueueLess, including product requirements, user roles, business rules, conceptual data modeling, and the proposed architecture.

![QueueLess Sprint 0 Summary](docs/diagrams/08_sprint-0-overview.webp)

---

## 🗂️ Project Structure

The repository contains project documentation, architecture diagrams, and the initial frontend implementation.

```text
QueueLess/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── assets/
│   ├── decorative/
│   ├── hero/
│   ├── icons/
│   │   ├── common/
│   │   └── features/
│   ├── illustrations/
│   │   ├── decorative/
│   │   └── roles/
│   └── logo/
│
├── front-end/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
└── docs/
    ├── product/
    ├── architecture/
    └── diagrams/
```

Application source directories will be introduced as implementation progresses.

---

## 📚 Documentation

The following documents describe the current product and architectural foundations:

| Document | Description |
|---|---|
| [Problem Statement](docs/product/problem-statement.md) | The problem QueueLess aims to solve |
| [System Requirements](docs/product/requirements.md) | Functional and non-functional requirements |
| [User Stories](docs/product/user-stories.md) | User needs and acceptance criteria |
| [Roles & Permissions](docs/product/roles-permissions.md) | Role definitions and access control |
| [System Overview](docs/architecture/system-overview.md) | Initial system architecture |
| [Business Rules](docs/architecture/business-rules.md) | Core queue and ticket rules |
| [Conceptual Data Model](docs/architecture/data-model.md) | Main entities and relationships |

---



## 🚀 Development Roadmap

QueueLess is being developed incrementally through dedicated development sprints.

- [x] **Sprint 0** — Project Foundations & Documentation
- [ ] **Sprint 1** — Web & Frontend Foundations
  - [x] Build QueueLess informational landing page using HTML and CSS
  - [ ] Complete remaining Sprint 1 tasks
- [ ] **Sprint 2** — JavaScript & TypeScript
- [ ] **Sprint 3** — Backend & REST APIs
- [ ] **Sprint 4** — Database & Data Layer
- [ ] **Sprint 5** — Authentication & API Security
- [ ] **Sprint 6** — React Frontend
- [ ] **Sprint 7** — System Integration & Real-time Updates
- [ ] **Sprint 8** — Deployment & Cloud Operations

## 🛠️ Current Development Status

**Completed:**

- Initial product scope and problem statement.
- Functional and non-functional requirements.
- User stories and acceptance criteria.
- User roles and permissions.
- Initial system architecture.
- Core business rules.
- Conceptual database model.
- Initial project documentation and diagrams.
- QueueLess informational landing page using HTML and CSS.
- Initial frontend assets and project structure.

**Current Focus:**

Continue Sprint 1 — Web & Frontend Foundations.

**Next Milestone:**

Complete the remaining Sprint 1 tasks and prepare the frontend foundations for JavaScript development.

The architecture, requirements, and development roadmap may evolve as the project progresses and technical decisions are validated.

---

## 📄 License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.
