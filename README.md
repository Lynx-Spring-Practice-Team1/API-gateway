# API Gateway

Spring Cloud API Gateway — the single entry point for all client requests to the broker platform.

## Overview

Routes traffic to 8 backend microservices, enforces JWT authentication, logs requests, and applies IP-based rate limiting. All services are accessed through this gateway at port 8080.

## Tech Stack

- **Java 21** + **Spring Boot 3.2.5**
- **Spring Cloud Gateway** (reactive, non-blocking)
- **Redis 7** (reactive) — rate limiting backend
- **JJWT 0.12.5** — JWT validation
- **Spring Actuator** — health and metrics endpoints
- **Maven** build tool, multi-stage Docker image

## Project Structure

```
api-gateway/
├── src/main/java/eu/lynxsolutions/gateway/
│   ├── GatewayApplication.java          # Entry point
│   ├── config/
│   │   └── RateLimitConfig.java         # IP-based rate limit key resolver
│   └── filter/
│       ├── JwtAuthFilter.java           # Global JWT auth filter (order -100)
│       └── RequestLoggingFilter.java    # Request/response logger (order -200)
└── src/main/resources/
    └── application.yml                  # Route definitions, CORS, Redis config
```

## Routing Table

| Path | Target Service | Auth Required |
|------|---------------|---------------|
| `/auth/**` | auth-service:8000 | No |
| `/api/orders/**` | order-service:8002 | Yes |
| `/api/wallet/**` | wallet-service:8003 | Yes |
| `/api/portfolio/**` | portfolio-service:8004 | Yes |
| `/api/market/**` | market-notifications:8005 | Yes |
| `/api/ws` | market-notifications:8005 (ws) | No |
| `/api/candles/**` | price-history-service:3001 | No |
| `/api/bots/**` | bot-service:8000 | Yes |
| `/actuator/**` | (local) | No |

## Authentication

The `JwtAuthFilter` validates Bearer tokens on all routes except the whitelist above. On success it injects an `X-User-Id` header into the forwarded request. Invalid or missing tokens return `401 Unauthorized`.

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `JWT_SECRET` | **required** | JWT signing secret |
| `AUTH_SERVICE_URL` | `http://auth-service:8000` | |
| `ORDER_SERVICE_URL` | `http://order-service:8002` | |
| `WALLET_SERVICE_URL` | `http://wallet-service:8003` | |
| `PORTFOLIO_SERVICE_URL` | `http://portfolio-service:8004` | |
| `MARKET_NOTIFICATIONS_URL` | `http://market-notifications:8005` | |
| `WS_RELAY_URL` | `ws://market-notifications:8005` | |
| `PRICE_HISTORY_SERVICE_URL` | `http://price-history-service:3001` | |
| `BOT_SERVICE_URL` | `http://bot-service:8000` | |
| `spring.data.redis.host` | `redis` | Redis host |
| `spring.data.redis.port` | `6379` | Redis port |

**CORS:** `http://localhost:3000` and `http://localhost:5173` are allowed with credentials.

## Getting Started

### Local Development

```bash
mvn spring-boot:run
```

Service listens on port **8080**.

### Docker

```bash
docker build -t api-gateway .
docker run -p 8080:8080 -e JWT_SECRET=your-secret api-gateway
```

### Build JAR

```bash
mvn clean package
java -jar target/api-gateway-0.0.1-SNAPSHOT.jar
```

## Deployment

GitHub Actions CI/CD pushes to GHCR on push to `main`:
```
ghcr.io/lynx-spring-practice-team1/api-gateway:latest
```
