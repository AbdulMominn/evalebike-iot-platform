# EvaleBike Management Platform

A Spring Boot application for managing e-bike vehicles, users and test reports.

## Overview

The platform provides a web interface for customers, technicians and administrators. Its workflows include vehicle management and recording test results.

## Technology stack

- Java 21 and Spring Boot 3.4.2
- Spring MVC, Spring Security and Spring Data JPA
- Thymeleaf and Bootstrap
- PostgreSQL
- Gradle with Kotlin build scripts
- Docker Compose for local database infrastructure

## Key features

- User registration and role-based access
- Vehicle management
- Technician test workflows and test reports
- QR code generation
- PDF generation support

## Architecture

The source separates domain classes, repositories, services, configuration and presentation controllers. MVC controllers handle web requests and render Thymeleaf views.

## Local setup

### Prerequisites

- JDK 21
- Docker with Docker Compose

From the repository root, start the database:

```bash
docker compose up -d
```

Review the settings in `src/main/resources/application.properties` and the selected profile before running. The default profile is `dev`. Configure local database access and any required mail settings without committing credentials.

## Run

```bash
./gradlew bootRun
```

On Windows, use `gradlew.bat bootRun`. The default application port is 8080 and can be overridden with the `PORT` environment variable.

## Testing

```bash
./gradlew test
```

## Configuration profiles

Profile settings are stored in `src/main/resources/application-dev.properties`, `application-git.properties` and `application-prod.properties`. Review the selected profile and provide the required environment settings before starting the application.

## Project structure

```text
src/main/java/be/kdg/integration4/evalebike/
  domain/        Domain models
  presentation/  Web controllers
  configuration/ Security and application configuration
src/main/resources/  Profiles, templates and static assets
build.gradle.kts     Gradle build configuration
docker-compose.yml   Local database service
```
