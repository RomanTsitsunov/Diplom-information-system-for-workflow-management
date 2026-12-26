# Task Management System for Software Development Teams

A Kanban-style web application for managing the workflow of a software development team, built as a Bachelor's thesis project at Samara National Research University (2024).

![Java](https://img.shields.io/badge/Java-17-ED8B00)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.1.5-6DB33F)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1)
![TypeScript](https://img.shields.io/badge/TypeScript-React-3178C6)

## Demo

![Demo of the application, played at 3x speed](docs/demo.gif)

The preview is played at 3x speed. [Watch the full video](docs/demo.mp4) (1.5 min). The interface is in Russian.

## Features

- **Workspaces, boards and lists** to organize work by project and stage
- **Task cards** with a description, due date, completion status and priority
- **Drag cards** between lists
- **Assignees** and **comments** on each card
- **Labels** with filtering
- **Sorting** by priority
- **"My tasks"** view showing only the cards assigned to the current user
- **Role-based access control**
- Registration and login, with passwords hashed using BCrypt

## Roles

Each role inherits the permissions of the one above it.

| Role | Permissions |
|---|---|
| Guest | Register and log in |
| User | View available workspaces and boards, filter and sort cards, comment, edit and delete own comments, move cards assigned to them |
| Manager | Manage lists, cards and labels, assign performers |
| Administrator | Manage any workspace, board and comment |

## Architecture

A three-tier client-server application:

```mermaid
flowchart LR
    UI["React client<br/>(TypeScript)"] <-->|API| C
    subgraph Server["Spring Boot server (Java 17)"]
        C[Controller] <--> S["Service<br/>business logic"]
        S <--> R["Repository<br/>data access"]
    end
    R <--> DB[(PostgreSQL)]
```

## Database

```mermaid
erDiagram
    workspace ||--o{ kanban : contains
    kanban ||--o{ spisok : contains
    spisok ||--o{ card : contains
    card ||--o{ comment : has
    card ||--o{ card_mark : ""
    mark ||--o{ card_mark : ""
    card ||--o{ user_card : ""
    user ||--o{ user_card : ""
    user ||--o{ comment : writes
    user ||--o{ user_workspace : ""
    workspace ||--o{ user_workspace : ""
    role ||--o{ user : has
```

In the schema, `kanban` is a board, `spisok` is a list and `mark` is a label.

## Tech Stack

| Part | Technologies |
|---|---|
| Server | Java 17, Spring Boot 3.1.5 |
| Database | PostgreSQL |
| Client | TypeScript, React |
| Testing | JUnit, Mockito, Jest, Postman |

## Testing

| Level | Scope | Result |
|---|---|---|
| Unit (JUnit, Mockito) | Server services | 15 of 15 passed |
| API integration (Jest) | Client API calls | 10 of 10 passed |
| Manual functional | Login, access rights, moving, filtering and sorting cards | 9 of 9 passed |

## Author

**Roman Tsitsunov**, Backend Java Developer

Academic supervisor: E. V. Rogacheva, PhD (Physics and Mathematics), Associate Professor.
