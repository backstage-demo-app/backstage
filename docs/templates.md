# Software Templates

Backstage Software Templates allow teams to scaffold new services with standardized configurations, CI/CD pipelines, TechDocs, and catalog registration — all in a few clicks.

## Available Templates

| Template            | Type            | Tech Stack                      | Default Port |
| ------------------- | --------------- | ------------------------------- | ------------ |
| Spring Boot Service | Backend Service | Java 21, Spring Boot 3.3, Maven | 8080         |
| React Service       | Website         | React 18, TypeScript, Vite      | 3001         |

## Spring Boot Service Template

Creates a production-ready Spring Boot microservice with:

- **Spring Boot 3.3** with Java 17 or 21
- REST controller with a `/api/hello` endpoint
- Spring Actuator for health checks and metrics
- Micrometer for observability
- Multi-stage **Dockerfile** (Eclipse Temurin JRE Alpine)
- **GitHub Actions** CI/CD pipeline (build, test, Docker build)
- **TechDocs** setup with home, API reference, and architecture docs
- **Backstage catalog** registration

### Parameters

| Parameter    | Description                          | Default |
| ------------ | ------------------------------------ | ------- |
| Name         | Service name                         | —       |
| Description  | Service description                  | —       |
| Owner        | Owning team (OwnerPicker)            | —       |
| Java Version | 17 or 21                             | 21      |
| Port         | Server port                          | 8080    |
| Repository   | GitHub repo (backstage-demo-app org) | —       |

## React Service Template

Creates a modern React frontend application with:

- **React 18** with TypeScript
- **Vite** build tool
- React Router for client-side routing
- **Vitest** + Testing Library for tests
- Nginx-based **Dockerfile** with SPA routing
- **GitHub Actions** CI/CD pipeline (lint, test, build, Docker)
- **TechDocs** setup with home, components, and deployment docs
- **Backstage catalog** registration

### Parameters

| Parameter   | Description                          | Default |
| ----------- | ------------------------------------ | ------- |
| Name        | Application name                     | —       |
| Description | Application description              | —       |
| Owner       | Owning team (OwnerPicker)            | —       |
| Port        | Dev server port                      | 3001    |
| Repository  | GitHub repo (backstage-demo-app org) | —       |

## How to Use

1. Go to **Create** in the Backstage sidebar
2. Select a template
3. Fill in the parameters
4. Review and create
5. The template will:
   - Scaffold the project files
   - Push to a new GitHub repository under `backstage-demo-app`
   - Register the component in the Backstage catalog
