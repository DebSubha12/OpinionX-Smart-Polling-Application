# OpinionX – Smart Polling Application

OpinionX is a full-stack polling application. Users can create polls with multiple options, vote, and see live percentage results. The project is built with a **Spring Boot REST backend** and an **Angular frontend**.

---

## Features

- Create a poll with a question and multiple options
- Vote on a poll and see live results as percentages
- Search polls by question
- Close and reopen a poll
- Set an expiry time, so a poll closes automatically after the deadline
- Delete a poll
- Created date shown as "time ago" on every poll
- Stats page with an overview of all polls
- Light and dark theme
- Input validation with clear error messages (400 and 409 responses)
- One vote per poll per browser (tracked with localStorage)

---

## Tech Stack

**Backend**
- Java 21
- Spring Boot 4.1
- Spring Data JPA (Hibernate)
- MySQL
- Lombok
- Maven

**Frontend**
- Angular 18 (standalone components)
- TypeScript
- HttpClient and Router
- Plain CSS with a light and dark theme

---

## Architecture

```
Angular  ->  Controller  ->  Service  ->  Repository  ->  MySQL
```

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests and responses, maps exceptions to status codes |
| Service | Business logic: validation, voting rules, expiry handling |
| Repository | Database access through Spring Data JPA |
| Model | `Poll` entity and embeddable `OptionVote` |

---

## REST API

Base URL: `http://localhost:8080/api/polls`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/polls` | Create a new poll |
| GET | `/api/polls` | Get all polls |
| GET | `/api/polls/{id}` | Get a poll by id |
| POST | `/api/polls/vote` | Vote on a poll option |
| PATCH | `/api/polls/{id}/close` | Close a poll |
| PATCH | `/api/polls/{id}/reopen` | Reopen a poll |
| DELETE | `/api/polls/{id}` | Delete a poll |

**Example: create a poll**

```json
POST /api/polls
{
  "question": "Which language do you prefer?",
  "options": [
    { "optionText": "Java" },
    { "optionText": "Python" }
  ]
}
```

**Example: vote**

```json
POST /api/polls/vote
{
  "pollId": 1,
  "optionIndex": 0
}
```

**Error responses**

| Status | Meaning |
|---|---|
| 400 Bad Request | Invalid input (for example an empty question or duplicate options) |
| 409 Conflict | Poll is closed or expired |

---

## Getting Started

### Prerequisites

- JDK 21 or later
- Maven (or the included Maven wrapper)
- MySQL 8
- Node.js 18+ and npm
- Angular CLI (`npm install -g @angular/cli`)

### 1. Set up the database

```sql
CREATE DATABASE `opinionx-smart-polling-application`;
```

### 2. Run the backend

1. Open the backend project and edit `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/opinionx-smart-polling-application
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
spring.jpa.hibernate.ddl-auto=update
```

2. Start the application:

```bash
./mvnw spring-boot:run
```

The API runs at `http://localhost:8080`. Tables are created automatically by Hibernate.

### 3. Run the frontend

```bash
cd opinionx-frontend
npm install
ng serve
```

Open `http://localhost:4200` in the browser.

> The backend allows requests from `http://localhost:4200` (CORS). Make sure the backend is running before opening the frontend.

---

## Project Structure

```
OpinionX
├── backend (Spring Boot)
│   └── src/main/java/.../
│       ├── controllers/     # REST controller
│       ├── services/        # Business logic
│       ├── repositories/    # JPA repository
│       ├── model/           # Poll, OptionVote entities
│       └── request/         # Vote request class
└── frontend (Angular)
    └── src/app/
        ├── components/      # poll-list, poll-detail, create-poll, stats
        ├── services/        # API service, local storage helper
        ├── models/          # TypeScript models
        └── shared/          # Utility functions
```

---

## What I Learned

- Building a layered REST API with Spring Boot (controller, service, repository)
- Mapping Java objects to MySQL tables with JPA and Hibernate
- Choosing correct HTTP status codes and handling exceptions
- Handling CORS between an Angular client and a Spring Boot server
- Designing time-based behaviour (poll expiry)

## Future Improvements

- User authentication with Spring Security and JWT
- Transactional voting with locking to handle concurrent votes
- DTOs and Bean Validation with a global exception handler
- Unit and integration tests
- Docker support and deployment

---

## Author

Subhajit Ghosh
GitHub:(https://github.com/DebSubha12)
