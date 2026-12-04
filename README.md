# TaskFlow — Smart Task Management System

A responsive **full-stack task management web application** designed to improve personal productivity, task organization and deadline management.

Developed by **Amir Syahmi @ merlylicious** as a software engineering portfolio project.

![PHP](https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-Web-blue)

---

## Table of Contents

- [Introduction](#introduction)
- [Problem Statement](#problem-statement)
- [Proposed Solution](#proposed-solution)
- [Project Objectives](#project-objectives)
- [Project Scope](#project-scope)
- [Preview](#preview)
- [Features](#features)
- [System Requirements](#system-requirements)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [System Workflow](#system-workflow)
- [Task Lifecycle](#task-lifecycle)
- [Database Design](#database-design)
- [Installation](#installation)
- [Folder Structure](#folder-structure)
- [API Reference](#api-reference)
- [Security](#security)
- [Project Limitations](#project-limitations)
- [Future Development](#future-development)
- [Author](#author)
- [License](#license)

---

## Introduction

TaskFlow is a web-based task management system designed to help individuals efficiently organize their daily responsibilities, manage deadlines, prioritize tasks and monitor their productivity through a centralized platform.

In modern academic and professional environments, individuals are often required to manage multiple responsibilities simultaneously. Without a structured task management system, maintaining productivity and meeting deadlines can become challenging.

TaskFlow combines a modern and responsive user interface with a lightweight backend architecture to deliver a simple, accessible and efficient task management experience.

This project demonstrates the practical application of software engineering principles, full-stack web development, database management, API development and user interface design.

---

## Problem Statement

Individuals frequently rely on traditional methods such as handwritten notes, spreadsheets and separate reminder applications to manage their daily activities.

However, these approaches may introduce several challenges:

- Difficulty organizing multiple tasks simultaneously.
- Missing important deadlines due to insufficient task tracking.
- Difficulty identifying high-priority responsibilities.
- Lack of visibility into task completion and overall progress.
- Information scattered across multiple platforms.
- Overly complicated task management applications.
- Unnecessary dependencies on external database infrastructure.

These challenges may result in reduced productivity, inefficient time management and incomplete responsibilities.

Therefore, a centralized, lightweight and user-friendly task management system is needed to address these limitations.

---

## Proposed Solution

TaskFlow addresses these challenges by providing a centralized platform where users can create, organize, prioritize and monitor their tasks efficiently.

The system integrates an interactive dashboard, deadline tracking, priority management, search functionality and persistent database storage within a single web application.

| Identified Problem | TaskFlow Solution |
|---|---|
| Disorganized daily responsibilities | Centralized task management |
| Missed deadlines | Due date and overdue tracking |
| Difficulty prioritizing tasks | Priority classification |
| Lack of progress visibility | Live statistics and progress indicators |
| Difficulty locating tasks | Search, filtering and sorting |
| Complex user interfaces | Minimal and responsive dashboard |
| External database dependencies | Lightweight SQLite storage |

The system is designed with simplicity, usability, maintainability and data integrity in mind.

---

## Project Objectives

The primary objectives of this project are:

1. Develop a centralized platform for personal task management.
2. Improve task organization and time management.
3. Provide clear visibility into task progress and deadlines.
4. Implement an efficient task prioritization mechanism.
5. Deliver a responsive and user-friendly interface across devices.
6. Implement structured backend logic and persistent database storage.
7. Apply secure database operations and server-side input validation.
8. Demonstrate practical full-stack software engineering skills.

---

## Project Scope

TaskFlow focuses on personal task management within a single-user environment.

### Target Users

- Students managing academic assignments and deadlines.
- Software developers organizing development tasks.
- Professionals managing daily responsibilities.
- Individuals looking to improve personal productivity.

### Scope of Implementation

- Task creation, modification and deletion.
- Task priority and status management.
- Deadline monitoring.
- Productivity overview.
- Search, filtering and sorting.
- Persistent local database storage.
- Responsive desktop and mobile interfaces.
- JSON-based API communication.

---

## Preview

![Preview](screenshots/1.png)
![Preview](screenshots/2.png)
![Preview](screenshots/3.png)
![Preview](screenshots/4.png)
![Preview](screenshots/5.png)

---

## Features

| Feature | Description |
|---|---|
| Task Management | Create, edit and delete tasks |
| Priority Management | Assign Low, Medium or High priority |
| Status Tracking | Manage To Do, In Progress and Completed tasks |
| Deadline Management | Assign and monitor task due dates |
| Dashboard Analytics | Display total, in-progress, completed and overdue tasks |
| Search Functionality | Search tasks by title or description |
| Task Filtering | Filter tasks according to priority |
| Task Sorting | Sort by priority, due date, creation order or alphabetical order |
| Dedicated Views | Access Due Today, Upcoming and Completed tasks |
| Progress Indicator | Monitor overall task completion |
| Responsive Interface | Support desktop and mobile devices |
| Persistent Storage | Store tasks using SQLite |
| JSON API | Structured frontend and backend communication |
| Input Validation | Validate submitted data on the server |

---

## System Requirements

### Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The system shall allow users to create tasks. |
| FR-02 | The system shall allow users to edit existing tasks. |
| FR-03 | The system shall allow users to delete tasks. |
| FR-04 | The system shall allow users to assign task priorities. |
| FR-05 | The system shall allow users to update task status. |
| FR-06 | The system shall allow users to assign due dates. |
| FR-07 | The system shall identify overdue tasks. |
| FR-08 | The system shall provide task search functionality. |
| FR-09 | The system shall support task filtering and sorting. |
| FR-10 | The system shall display task statistics. |
| FR-11 | The system shall persist task records in a database. |
| FR-12 | The system shall display overall task completion progress. |

### Non-Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| NFR-01 | Usability | The interface should be intuitive and easy to navigate. |
| NFR-02 | Responsiveness | The interface should support different screen sizes. |
| NFR-03 | Performance | Task operations should be processed efficiently. |
| NFR-04 | Security | User inputs should be validated before database operations. |
| NFR-05 | Reliability | Task records should persist between application sessions. |
| NFR-06 | Maintainability | Source code should be organized into separate components. |
| NFR-07 | Portability | The application should operate without an external database server. |

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface styling and responsive layouts |
| Vanilla JavaScript | Client-side logic and API communication |
| PHP 8.1+ | Backend processing and business logic |
| SQLite | Persistent database storage |
| JSON | Structured data exchange |
| PDO | Database connectivity and prepared statements |
| Git | Source code version control |
| GitHub | Repository hosting and documentation |

---

## System Architecture

TaskFlow utilizes a lightweight client-server architecture consisting of three main layers:

1. Presentation Layer
2. Application Layer
3. Data Layer

```mermaid
flowchart TD
    U["User"]

    subgraph Presentation["Presentation Layer"]
        UI["TaskFlow Dashboard"]
        JS["Vanilla JavaScript"]
        UI <--> JS
    end

    subgraph Application["Application Layer"]
        API["PHP JSON API"]
        VAL["Input Validation"]
        PDO["PDO Database Access"]
        API <--> VAL
        VAL <--> PDO
    end

    subgraph Data["Data Layer"]
        DB[("SQLite Database")]
    end

    U <--> UI
    JS <-->|HTTP / JSON| API
    PDO <-->|SQL Queries| DB
```

### Architecture Components

| Layer | Responsibility |
|---|---|
| Presentation Layer | Displays the interface and handles user interactions |
| Application Layer | Processes API requests, validates inputs and executes business logic |
| Data Layer | Stores and retrieves persistent task records |

### Communication Flow

The frontend communicates with the PHP backend through HTTP requests. The backend processes the request, validates the submitted data and communicates with the SQLite database using PDO.

The resulting data is returned in JSON format and processed by JavaScript to update the user interface.

---

## System Workflow

The following flowchart illustrates the general task management workflow.

```mermaid
flowchart TD
    A([Start]) --> B[Open TaskFlow]
    B --> C[Initialize Application]
    C --> D[Retrieve Tasks from Database]
    D --> E[Display Dashboard]
    E --> F{Select Action}

    F -->|Create Task| G[Enter Task Information]
    F -->|Edit Task| H[Modify Task Information]
    F -->|Delete Task| I[Select Task for Deletion]
    F -->|Update Status| J[Select New Status]
    F -->|Search or Filter| K[Apply Search or Filter]
    F -->|Exit| Z([End])

    G --> L[Submit API Request]
    H --> L
    I --> L
    J --> L

    L --> M{Valid Request?}

    M -->|No| N[Return Error Message]
    N --> E

    M -->|Yes| O[Execute Database Operation]
    O --> P{Operation Successful?}

    P -->|No| N
    P -->|Yes| Q[Return JSON Response]

    Q --> R[Refresh Task Information]
    R --> S[Update Dashboard Statistics]
    S --> E

    K --> T[Display Matching Tasks]
    T --> E
```

---

## Task Lifecycle

Each task can be assigned one of three statuses throughout its lifecycle.

```mermaid
flowchart LR
    A([Task Created]) --> B[To Do]
    B --> C[In Progress]
    C --> D[Completed]

    B --> D
    C --> B
    D --> B
    D --> C
```

| Status | Description |
|---|---|
| To Do | The task has been created but has not yet been started. |
| In Progress | The task is currently being worked on. |
| Completed | The task has been successfully completed. |

Overdue is a calculated task condition rather than a separate task status. A task becomes overdue when its due date has passed and its status is not Completed.

---

## Database Design

TaskFlow uses SQLite as its primary database management system.

SQLite provides persistent storage without requiring a separate database server, making the application lightweight and easy to configure.

### Logical Entity Model

```mermaid
erDiagram
    TASKS {
        integer id PK
        text title
        text description
        text status
        text priority
        text due_date
    }
```

### Core Data Dictionary

| Attribute | Logical Type | Description |
|---|---|---|
| id | Integer | Unique task identifier |
| title | Text | Name of the task |
| description | Text | Additional task information |
| status | Text | Current task status |
| priority | Text | Assigned task priority |
| due_date | Date / Text | Task completion deadline |

### Task Classification

| Attribute | Supported Values |
|---|---|
| Status | `todo`, `in_progress`, `completed` |
| Priority | `low`, `medium`, `high` |

The database model above illustrates the core task attributes rather than the complete physical database schema.

The SQLite database is initialized automatically when the application is executed for the first time.

---

## Installation

### Prerequisites

Before running the application, ensure that the following requirements are available:

- PHP 8.1 or newer.
- PHP PDO SQLite extension.
- PHP mbstring extension.
- A modern web browser.
- Write permission to the `data/` directory.
- Git (optional, for cloning the repository).

### Step 1 — Clone the Repository

```bash
git clone https://github.com/merlylicious/Smart-Task-Management-System.git
```

### Step 2 — Navigate to the Project Directory

```bash
cd Smart-Task-Management-System
```

### Step 3 — Start the PHP Development Server

```bash
php -S localhost:8000
```

### Step 4 — Access the Application

Open the following address in your browser:

```text
http://localhost:8000
```

The SQLite database will be created automatically on first use.

### Windows Installation Using XAMPP

1. Install XAMPP.
2. Open the active `php.ini` configuration file.
3. Ensure the following extensions are enabled:

```ini
extension=pdo_sqlite
extension=mbstring
```

4. Restart Apache.
5. Place the project directory inside the XAMPP `htdocs` folder.
6. Open the application through localhost.

```text
http://localhost/Smart-Task-Management-System/
```

To verify enabled PHP extensions:

```bash
php -m
```

---

## Folder Structure

```text
Smart-Task-Management-System/
│
├── api/
│   └── tasks.php
│
├── assets/
│   ├── app.js
│   └── style.css
│
├── data/
│   └── .gitkeep
│
├── lib/
│   └── bootstrap.php
│
├── screenshots/
│   ├── 1.png
│   ├── 2.png
│   ├── 3.png
│   ├── 4.png
│   └── 5.png
│
├── index.php
├── .gitignore
├── LICENSE
└── README.md
```

| Component | Responsibility |
|---|---|
| `api/tasks.php` | Handles JSON API requests and CRUD operations |
| `assets/app.js` | Handles client-side logic and API communication |
| `assets/style.css` | Defines interface styling and responsive layouts |
| `data/` | Stores the SQLite database at runtime |
| `lib/bootstrap.php` | Handles database initialization and input validation |
| `screenshots/` | Contains application preview images |
| `index.php` | Main application entry point |
| `.gitignore` | Excludes unnecessary runtime files from version control |
| `LICENSE` | Project licensing information |
| `README.md` | Project documentation |

---

## API Reference

The application utilizes a JSON-based HTTP API for communication between the frontend and backend.

### API Endpoint

```text
/api/tasks.php
```

### Supported HTTP Methods

| Method | Operation | Description |
|---|---|---|
| GET | Read | Retrieve all tasks |
| POST | Create | Create a new task |
| PUT | Update | Modify an existing task |
| DELETE | Delete | Remove an existing task |

### Request Headers

Write requests require:

```http
Content-Type: application/json
```

Write requests must originate from the same origin as the application.

### Create Task

**Method:** POST

Example request body:

```json
{
    "title": "Review database design",
    "description": "Check relationships and constraints",
    "status": "todo",
    "priority": "high",
    "due_date": "2026-12-15"
}
```

### Update Task

**Method:** PUT

Example request body:

```json
{
    "id": 1,
    "title": "Review database design",
    "description": "Complete database review",
    "status": "in_progress",
    "priority": "high",
    "due_date": "2026-12-15"
}
```

### Delete Task

**Method:** DELETE

Example request body:

```json
{
    "id": 1
}
```

### API Request Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Web Interface
    participant API as PHP API
    participant DB as SQLite Database

    User->>UI: Submit task information
    UI->>API: HTTP POST request with JSON
    API->>API: Validate input

    alt Valid Input
        API->>DB: Insert task using prepared statement
        DB-->>API: Operation result
        API-->>UI: JSON response
        UI->>API: Retrieve updated tasks
        API->>DB: Query task records
        DB-->>API: Task records
        API-->>UI: Updated task information
        UI-->>User: Refresh dashboard
    else Invalid Input
        API-->>UI: Validation error
        UI-->>User: Display error message
    end
```

---

## Security

Security considerations have been incorporated into the application to improve data integrity and reduce common web application vulnerabilities.

| Security Mechanism | Purpose |
|---|---|
| PDO Prepared Statements | Reduce SQL injection risks |
| Server-Side Validation | Prevent invalid data from entering the database |
| HTML Output Escaping | Reduce cross-site scripting risks |
| Same-Origin Validation | Restrict unauthorized cross-origin write requests |
| Input Length Restrictions | Prevent excessively large or invalid inputs |
| Status and Priority Validation | Ensure consistent task classification |

### Security Limitations

TaskFlow is currently designed as a single-user local portfolio demonstration.

The application does not currently implement:

- User authentication.
- Role-based access control.
- Production-grade CSRF protection.
- Multi-user data isolation.

The application should not be deployed publicly with sensitive information without implementing appropriate production security controls.

For production deployment, the `data/` and `lib/` directories should be placed outside the public web root or explicitly protected against direct web access.

---

## Project Limitations

The current implementation focuses on delivering a lightweight personal task management experience.

Known limitations include:

- Single-user environment.
- No centralized user account management.
- No team collaboration functionality.
- No automated task reminders.
- No recurring task scheduling.
- No dedicated calendar interface.
- Limited suitability for large-scale concurrent usage.

These limitations provide opportunities for future development and architectural improvements.

---

## Future Development

The following enhancements are planned as potential future development opportunities.

### Phase 1 — Core Application

- [x] Task creation, editing and deletion
- [x] Priority management
- [x] Status tracking
- [x] Deadline monitoring
- [x] Dashboard statistics
- [x] Search, filtering and sorting
- [x] Responsive interface
- [x] SQLite database integration
- [x] JSON API implementation

### Phase 2 — Productivity Enhancements

- [ ] Calendar integration
- [ ] Recurring tasks
- [ ] Task categories and tags
- [ ] Deadline reminders
- [ ] Advanced productivity analytics
- [ ] Data export and import

### Phase 3 — Multi-User Development

- [ ] User authentication
- [ ] User account management
- [ ] Role-based access control
- [ ] Team workspaces
- [ ] Collaborative task management
- [ ] Activity logging

### Phase 4 — Production Improvements

- [ ] Automated unit testing
- [ ] Integration testing
- [ ] Docker deployment
- [ ] Continuous integration and deployment
- [ ] Production security hardening
- [ ] Cloud deployment

---

## Engineering Concepts Demonstrated

This project demonstrates the practical implementation of:

- Full-stack web development.
- Client-server architecture.
- Separation of concerns.
- CRUD operations.
- Relational database management.
- HTTP and JSON API development.
- Asynchronous client-server communication.
- Server-side input validation.
- Secure database queries.
- Responsive user interface development.
- Software requirements analysis.
- System modeling and documentation.
- Source code version control.

---

## Author

**Amir Syahmi @ merlylicious**

Software Developer | Computer Science Student

- GitHub: [merlylicious](https://github.com/merlylicious)

Developed as an independent software engineering portfolio project to demonstrate practical full-stack development, problem-solving and system design capabilities.

---

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for more information.

---

**TaskFlow — Organize Better. Work Smarter.**
