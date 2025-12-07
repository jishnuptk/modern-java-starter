# Spring Boot Enterprise Starter Kit

## Overview
A production-ready, opinionated boilerplate for building scalable Microservices in Java 17+ and Spring Boot 3. Designed to reduce setup time for enterprise-grade applications by implementing industry patterns out of the box.

## Architecture & Features
This is not just a CRUD template. It includes patterns required for SOC 2 and GDPR compliance:

* **Security:** Role-Based Access Control (RBAC) with JWT & Spring Security 6.
* **Audit Logging:** Aspect-Oriented Programming (AOP) based request/response tracking.
* **Observability:** Pre-configured OpenTelemetry and Micrometer tracing.
* **Data Isolation:** Multi-tenancy support (Schema-based).
* **Standards:** Global Exception Handling & ISO 8601 Date formats.

## Roadmap
- [ ] Authentication Module (OAuth2/OIDC)
- [ ] Centralized Logging Aspect
- [ ] Docker Compose Setup (Postgres + Redis)

## License
MIT
