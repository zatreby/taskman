# Task Manager

A simple **Task Manager** application built with **Spring Boot**, providing REST APIs to manage tasks efficiently. 
Users can create, update, delete, and retrieve tasks with support for filtering and task status tracking.

*This project is for learning and practicing purposes only.*

---

## Features

### Core

* Create, read, update, and delete tasks
* Mark tasks as completed or pending
* Set due dates and priorities

### Extensions

* AI (LLM) integration for auto-completions and assistance
* Categorizing and grouping tasks
* Tagging and searching subsystem

---

## Tech

* Java
* Spring Boot
* Spring Data JPA
* Maven
* REST API with JSON responses

---

## Project Structure

```
task-manager/
├── src/
│   ├── main/
│   │   ├── java/com/example/taskmanager/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   └── TaskmanApplication.java
│   │   └── resources/
│   │       └── application.properties
├── pom.xml
└── README.md
```

---

## Getting Started

### Prerequisites

* Java 21+
* Maven

### Running the Application

```bash
# Clone the repository
git clone https://github.com/ziadelatreby/taskman.git
cd taskman

# Build and run
./mvnw spring-boot:run
```

### Access

* API Base URL: `http://localhost:8080/api/tasks`

---

## API Endpoints

| Method | Endpoint             | Description            |
|--------|----------------------|------------------------|
| GET    | `/api/tasks`         | Get all tasks          |
| GET    | `/api/tasks/{id}`    | Get task by ID         |
| POST   | `/api/tasks`         | Create new task        |
| PUT    | `/api/tasks/{id}`    | Update task            |
| DELETE | `/api/tasks/{id}`    | Delete task            |
| GET    | `/api/tasks?status=` | Filter tasks by status |

### Sample Task JSON

```json
{
  "title": "Sample task title",
  "description": "Sample task description",
  "dueDate": "2025-06-30",
  "status": "PENDING",
  "priority": "HIGH"
}
```