# Demo Platform Overview

Welcome to the **Backstage Demo Platform** documentation. This platform demonstrates key Backstage features using a simulated e-commerce microservices architecture.

## What is This?

This demo showcases how [Backstage](https://backstage.io) serves as an Internal Developer Portal (IDP) by providing:

- **Service Catalog** — A centralized inventory of all services, APIs, and their ownership
- **Software Templates** — Standardized scaffolding for new Spring Boot and React services
- **TechDocs** — Documentation-as-code, rendered directly in Backstage
- **Dependency Graph** — Visual mapping of service-to-API relationships
- **Team Ownership** — Clear ownership model with 3 engineering teams

## Platform Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Backstage Portal                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ Catalog  │  │Templates │  │    TechDocs       │  │
│  └──────────┘  └──────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────┘

┌─────────────────── Demo Platform ───────────────────┐
│                                                      │
│  ┌──────────────┐                                    │
│  │ Storefront UI│ (React/Vite — V-Kings)             │
│  └──────┬───────┘                                    │
│         │ consumes gateway-api                       │
│  ┌──────▼───────┐                                    │
│  │Gateway Svc   │ (Spring Boot — Stargate)           │
│  └──────┬───────┘                                    │
│         │ consumes payment-api                       │
│  ┌──────▼───────┐                                    │
│  │Payment Svc   │ (Spring Boot — PayBusters)         │
│  └──────────────┘                                    │
└──────────────────────────────────────────────────────┘
```

## Quick Links

| Resource                  | Description                   |
| ------------------------- | ----------------------------- |
| [Teams](teams.md)         | Engineering teams and members |
| [Services](services.md)   | Service catalog overview      |
| [Templates](templates.md) | Software templates guide      |

## GitHub Organization

All repositories live under the GitHub organization configured in your Backstage instance. Browse the catalog for the full list of services and their repositories.
