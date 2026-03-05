# Backstage Demo

A fully configured [Backstage](https://backstage.io) demo application showcasing Service Catalog, Software Templates, TechDocs, and dependency graph features using a simulated e-commerce platform.

## What's Inside

### Organization (3 Teams, 9 Users)

| Team           | Domain                         | Manager       |
| -------------- | ------------------------------ | ------------- |
| **PayBusters** | Payment processing             | Sarah Chen    |
| **Stargate**   | API Gateway & integration      | Mike O'Connor |
| **V-Kings**    | Frontend & customer experience | Elena Volkov  |

### Services

| Service           | Type        | Owner      | Provides    | Consumes    |
| ----------------- | ----------- | ---------- | ----------- | ----------- |
| `payment-service` | Spring Boot | PayBusters | payment-api | —           |
| `gateway-service` | Spring Boot | Stargate   | gateway-api | payment-api |
| `storefront-ui`   | React/Vite  | V-Kings    | —           | gateway-api |

### Software Templates

| Template            | Stack                                                   |
| ------------------- | ------------------------------------------------------- |
| Spring Boot Service | Java 21, Spring Boot 3.3, Maven, Docker, GitHub Actions |
| React Service       | React 18, TypeScript, Vite, Nginx, GitHub Actions       |

## Prerequisites

- **Node.js** 20+
- **Yarn** (bundled via Corepack)
- **GitHub Personal Access Token** with `repo` and `workflow` scopes
- **Python 3** + `mkdocs-techdocs-core` (for TechDocs — `pip install mkdocs-techdocs-core`)

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/backstage-demo-app/backstage-demo.git
cd backstage-demo/backstage

# 2. Enable Corepack (for Yarn 4)
corepack enable

# 3. Install dependencies
yarn install

# 4. Set your GitHub token
export GITHUB_TOKEN=ghp_your_token_here

# 5. Start Backstage
yarn dev
```

Backstage will be available at:

- **Frontend:** http://localhost:3000
- **Backend:** http://localhost:7007

## Project Structure

```
backstage/
├── app-config.yaml              # Main configuration
├── catalog/
│   ├── org.yaml                 # Teams & users (3 teams, 9 users)
│   └── apis.yaml                # API entities + System definition
├── templates/
│   ├── spring-boot-service/     # Spring Boot scaffolder template
│   │   ├── template.yaml
│   │   └── skeleton/            # Project skeleton files
│   └── react-service/           # React scaffolder template
│       ├── template.yaml
│       └── skeleton/            # Project skeleton files
├── services/
│   ├── payment-service/         # Demo service (catalog + TechDocs)
│   ├── gateway-service/         # Demo service (catalog + TechDocs)
│   └── storefront-ui/           # Demo service (catalog + TechDocs)
├── docs/                        # Platform overview TechDocs
└── packages/
    ├── app/                     # Backstage frontend
    └── backend/                 # Backstage backend
```

## Demo Walkthrough

### 1. Service Catalog

Navigate to the **Catalog** page to see all 3 registered services with their ownership, lifecycle status, and tags.

### 2. Dependency Graph

Click on any service → **Dependencies** tab to see the API dependency graph:

```
storefront-ui → gateway-api → gateway-service → payment-api → payment-service
```

### 3. TechDocs

Click on any service → **Docs** tab to browse its technical documentation rendered directly in Backstage.

### 4. Software Templates

Go to **Create** → select either the Spring Boot or React template → fill in parameters → the template scaffolds a new repo under the `backstage-demo-app` GitHub organization.

### 5. Teams & Ownership

Navigate to **Catalog** → filter by **Kind: Group** to see the 3 teams and their members. Each service shows its owning team.

### 6. APIs

Filter by **Kind: API** to see the OpenAPI definitions for `payment-api` and `gateway-api`.

## Configuration

### GitHub Integration

The GitHub token is configured in `app-config.yaml` under `integrations.github`. Templates create repositories under the `backstage-demo-app` organization.

### TechDocs

TechDocs is configured for local building:

```yaml
techdocs:
  builder: 'local'
  generator:
    runIn: 'local' # requires mkdocs-techdocs-core installed locally
  publisher:
    type: 'local'
```

Install the TechDocs CLI prerequisites:

```bash
pip install mkdocs-techdocs-core
```

## GitHub Organization

**Organization:** [backstage-demo-app](https://github.com/backstage-demo-app)
**Owner:** [cmsr-backstage-demo](https://github.com/cmsr-backstage-demo)
