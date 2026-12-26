# Evgenii Chaplygin

**Java Backend Developer** — distributed systems, high-load and enterprise services

[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/EvgenEng)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/evgenii-chaplygin-6867373a9)
[![Habr](https://img.shields.io/badge/Habr-65A3BE?style=for-the-badge&logo=habr&logoColor=white)](https://habr.com/ru/users/evgenii-chaplygin/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:evgewa3511@gmail.com)

---

## About

Backend developer with 5+ years of engineering experience, building and evolving production-grade CRM and enterprise systems. I design scalable, fault-tolerant backend services and work with real business processes, third-party integrations and production workloads.

Currently focused on distributed systems design, service decomposition and reliability under load, including a Kafka transactional outbox, geo-search with PostGIS and a Go service with metrics and JWT auth.

Java is my main language; recently I've been learning Go by porting and building real services.

---

## Selected projects

**[ewm-go](https://github.com/EvgenEng/ewm-go)** — Explore With Me, rewritten from Java/Spring to Go: two services, PostgreSQL with migrations, cursor pagination, JWT auth with role-based access, OpenAPI checked by tests, Prometheus metrics, CI/CD with releases to GHCR. *Go, net/http, pgx, Docker, GitHub Actions.*

**[trainlog](https://github.com/EvgenEng/trainlog)** — CLI workout log: free-form entries, statistics with streaks and trends, records, weekly goals, rest timer, recovery-day hints, CSV export. Cross-platform binaries via GoReleaser. *Go, SQLite, cobra.*

---

## Hackathons

**Ostrovok! Hackathon 2026** · Oct 2026 · track *"One step to the perfect hotel"*  
Solo participant (team ChevTeam) — designed and built the whole project, kept developing it after the event.

[OneStep](https://github.com/EvgenEng/chevteam) — describe a trip in your own words, get 3–5 hotels with reasons, not 100.

- Modular monolith on Spring Boot 3.4 / Java 21 (Spring Modulith, boundaries enforced by tests)
- PostGIS geo-search, Redis cache, Kafka transactional outbox, idempotent booking without overbooking
- Hotel facts computed from open data (OpenStreetMap, NASA SRTM): distance to the sea, stairs, road noise
- LLM intent parsing (GigaChat / YandexGPT) with circuit breaker and rule-based fallback

---

## Impact

From commercial work on CRM and enterprise systems (source code under NDA):

- Improved API response time by 30%+ through Redis caching and query optimization
- Built a real-time order tracking system on WebSocket + JMS
- Designed and rolled out a CI/CD pipeline, making releases faster and safer
- Implemented an RBAC layer serving 1000+ clients with Spring Security
- Integrated CRM with 1C, ERP and event-driven services over Kafka
- Contributed to the automation of 12+ business processes

---

## Tech stack

| | |
|---|---|
| **Core** | Java 17/21, Spring Boot, Spring Security, Spring Data JPA, Hibernate |
| **Data** | PostgreSQL, MySQL, Redis, Liquibase |
| **Messaging** | Kafka, RabbitMQ, JMS |
| **Infrastructure** | Docker, GitHub Actions, Linux, Git |
| **Testing** | JUnit 5, Mockito |
| **Learning** | Go (net/http, pgx), OpenAPI, Prometheus |

---

## How I work

I design for scale and failure from the start, prefer simple maintainable solutions over premature complexity, and reason through data flow, load and integration boundaries before writing code. Comfortable in ambiguous business domains.

---

## Beyond code

Chess, running and swimming, numismatics. Left-handed.

---

Open to strong engineering teams and challenging backend problems.
