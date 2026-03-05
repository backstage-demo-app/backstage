# Services

## Service Catalog

The demo platform consists of 3 services forming a simple e-commerce backend:

| Service         | Type            | Tech Stack                   | Owner      | Port |
| --------------- | --------------- | ---------------------------- | ---------- | ---- |
| payment-service | Backend Service | Spring Boot 3.3 / Java 21    | PayBusters | 8080 |
| gateway-service | Backend Service | Spring Boot 3.3 / Java 21    | Stargate   | 8081 |
| storefront-ui   | Website         | React 18 / Vite / TypeScript | V-Kings    | 3001 |

## Dependency Graph

```
storefront-ui ──consumes──▶ gateway-api
                                │
                          provided by
                                │
                        gateway-service ──consumes──▶ payment-api
                                                          │
                                                    provided by
                                                          │
                                                  payment-service
```

## payment-service

- **Description:** Core payment processing microservice handling transactions, refunds, and payment method management
- **Provides API:** `payment-api` (OpenAPI)
- **Key Endpoints:** `/api/payments`, `/api/payments/{id}`, `/api/payments/{id}/refund`
- **Repository:** [backstage-demo-app/payment-service](https://github.com/backstage-demo-app/payment-service)

## gateway-service

- **Description:** API Gateway providing unified entry point, request routing, rate limiting, and authentication
- **Provides API:** `gateway-api` (OpenAPI)
- **Consumes API:** `payment-api`
- **Key Endpoints:** `/api/health`, `/api/routes`, proxied payment routes
- **Repository:** [backstage-demo-app/gateway-service](https://github.com/backstage-demo-app/gateway-service)

## storefront-ui

- **Description:** Customer-facing storefront web application with product browsing and checkout
- **Consumes API:** `gateway-api`
- **Key Pages:** Home, Products, Cart, Checkout
- **Repository:** [backstage-demo-app/storefront-ui](https://github.com/backstage-demo-app/storefront-ui)

## APIs

| API         | Type    | Owner      | Provided By     | Consumed By     |
| ----------- | ------- | ---------- | --------------- | --------------- |
| payment-api | OpenAPI | PayBusters | payment-service | gateway-service |
| gateway-api | OpenAPI | Stargate   | gateway-service | storefront-ui   |
