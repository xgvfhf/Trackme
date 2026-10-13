# Trackme

> An early-stage Spring Boot foundation for a task-management API.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Wrapper-C71A36?logo=apachemaven&logoColor=white)

## Current scope

The repository establishes the domain model and application skeleton for a task tracker. A `Task` captures its name, description, dates, priority, and status; the Maven build already includes Spring MVC, validation, and data-access dependencies for the planned API layer.

```mermaid
flowchart LR
    A[REST controller] -. planned .-> B[Task service]
    B -. planned .-> C[Repository]
    C -. planned .-> D[(Database)]
    E[Task + Priority + Status] --> B
```

## Implemented

- Spring Boot application entry point;
- Java 21 build configuration;
- `Task` domain object;
- `Priority` and `Status` enumerations;
- Maven Wrapper and application test skeleton.

## Planned API

- create, read, update, and delete tasks;
- validation of names and date ranges;
- status and priority filtering;
- JPA persistence and database configuration;
- controller and repository tests.

## Run the current application

```bash
# Windows
mvnw.cmd spring-boot:run

# macOS/Linux
./mvnw spring-boot:run
```

## Project structure

| Path | Purpose |
|---|---|
| `src/main/java/com/trackme/TrackmeApplication.java` | application entry point |
| `src/main/java/com/trackme/Entity/Task.java` | task domain model |
| `src/main/java/com/trackme/Enums/` | priority and status values |
| `pom.xml` | Java and Spring dependencies |

## Status

This repository is intentionally documented as a foundation rather than a completed REST service: controllers, persistence annotations, and endpoints are not yet implemented.
