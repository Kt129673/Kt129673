# Kiran Tilekar

**Senior Java & Backend Developer** · Pune, India (Remote)

[Email](mailto:kirantilekar@icloud.com) · [LinkedIn](https://linkedin.com/in/kiran-tilekar-94173382) · [GitHub](https://github.com/Kt129673) · [Resume (PDF)](https://github.com/Kt129673/ResumeKt/blob/main/output/Kiran_Tilekar_Resume.pdf)

---

## About

Backend engineer specializing in Java and Spring Boot, building production systems across government finance, enterprise workflows, online assessments, and industrial IoT telemetry.

Currently focused on event-driven microservices, Apache Kafka, Spring Cloud, distributed tracing, and database/API performance optimization. Open to full-time backend engineering and technical consulting roles (available immediately).

---

## Technical Skills

- **Backend & Architecture:** Java (8 / 11 / 17 / 21), Spring Boot 3.x, Spring Cloud (Gateway, Config, Eureka, OpenFeign), Spring Security, Spring Data JPA, Spring Batch, Hibernate, REST APIs, WebSocket, gRPC, Resilience4j, CQRS, Event Sourcing, Saga Pattern
- **Messaging & Streaming:** Apache Kafka, Kafka Streams, Spring Cloud Stream, Dead Letter Queues, Outbox Pattern, MQTT
- **Databases & Caching:** PostgreSQL, MySQL 8.x, Redis, Caffeine, InfluxDB, Elasticsearch, HikariCP
- **Frontend:** Angular (14 / 16), TypeScript, RxJS, Angular Material, Thymeleaf
- **Cloud, DevOps & Observability:** AWS (EC2, S3, RDS, ElastiCache), Azure, DigitalOcean, Docker, Docker Compose, Jenkins, GitHub Actions, Prometheus, Grafana, Zipkin, ELK Stack
- **Testing & Reporting:** JUnit 5, Mockito, JaCoCo, SonarQube, JasperReports, Apache POI, Swagger/OpenAPI, Maven, Gradle

---

## Public Repositories

- **[spring-cloud-microservices-patterns](https://github.com/Kt129673/spring-cloud-microservices-patterns)** — Event-driven order fulfillment reference system built with Java 17, Spring Boot 3.x, Spring Cloud Gateway, Eureka, Config Server, OpenFeign, Resilience4j, Apache Kafka, Choreography Saga, Dead Letter Topics, Zipkin, ELK Stack, and Docker Compose.
- **[financial-transaction-processor](https://github.com/Kt129673/financial-transaction-processor)** — Asynchronous batch transaction processor built with Java 21 and Spring Boot 3.4.4, featuring Stream-based validation, 2-second window deduplication, ordered `PESSIMISTIC_WRITE` account locking for deadlock prevention, a configurable `ThreadPoolTaskExecutor`, and 46 unit/integration tests with JaCoCo coverage.

---

## Projects & Systems

### Profile Sync Microservices Platform (`2025 – Present`)
Event-driven microservices platform implementing CQRS, Event Sourcing, and Saga orchestration for asynchronous profile synchronization.
- Composed of 8 independently deployable Spring Boot 3.x services behind Spring Cloud Gateway with Eureka service discovery.
- Uses Apache Kafka (6 partitions, replication factor 3) with Outbox fallback and Dead Letter Queue recovery, processing 2M+ events/day at 99.95% uptime and sub-150ms P99 latency.
- Separates command and query stores across PostgreSQL, Redis, and Elasticsearch, with Zipkin distributed tracing, ELK centralized logging, Prometheus/Grafana metrics, and Docker Compose orchestration.
- **Stack:** Java, Spring Boot 3.x, Spring Cloud, Apache Kafka, Resilience4j, PostgreSQL, Redis, Elasticsearch, Docker, Zipkin, Prometheus, Grafana

### ZP Work Management & Financial System (`2023 – 2026`)
Multi-department financial and work management system deployed for Maharashtra Zilla Parishad across 15 government departments.
- Processes Rs. 156 Cr+ in annual transaction volume and tracks Rs. 25+ Cr/year in budget expenditure with multi-level approvals and digital signatures.
- Improved SQL query response times by 60% through indexing and Redis/Caffeine caching (40% reduction in database hits) and automated 20+ statutory JasperReports, saving 30+ hours/week.
- Instrumented with Prometheus and Grafana; publishes event-driven notifications via Kafka.
- **Stack:** Java, Spring Boot, Angular 14, MySQL, Redis, Kafka, JasperReports, AWS, Prometheus, Grafana

### Government Cashbook Application (`2023 – 2024`)
Digital accounting ledger supporting 200+ concurrent government users and Rs. 100+ Cr in daily cash positions.
- Integrates bank API syncing, cheque tracking, receipt generation, automated daily balance reconciliation, multi-level payment approval with digital signatures, and automated month-end closing.
- Streams asynchronous audit logs over Kafka.
- **Stack:** Spring Boot, Spring Security, Angular 14, MySQL, Kafka, JasperReports, AWS (EC2, RDS)

### IoT Data Collection & Analytics Platform (`2024 – 2026`)
Telemetry ingestion and analytics platform collecting sensor data from 50+ industrial machines.
- Ingests 10,000+ sensor readings/minute through MQTT and Kafka pipelines, with automated retention rules reducing storage usage by 50%.
- Dual-database design (PostgreSQL and InfluxDB) with multi-level caching reduced database calls by 70%; packaged with an NSIS Windows installer for on-site deployments.
- **Stack:** Java 17, Spring Boot, Apache Kafka, InfluxDB, PostgreSQL, MQTT, DigitalOcean

### Online Examination Portal (`2024 – 2026`)
Assessment platform supporting 1,000+ concurrent candidates with live monitoring and randomized paper generation.
- Synchronizes live exam state over WebSockets across a 10,000+ question bank, with bulk candidate import, automated credential emails, and QR-verified digital certificates.
- **Stack:** Spring Boot, Angular 16, Redis, WebSocket, JWT, MySQL, AWS

### Ground Booking Management System (`2024 – 2025`)
Sports facility scheduling and billing platform serving 20+ grounds and processing Rs. 10+ Lakhs/month.
- Supports slot overlap detection, recurring bookings, automated reminders, dynamic peak/off-peak and seasonal pricing, Cash/UPI/Razorpay payments, loyalty tiers, and tournament brackets.
- **Stack:** Spring Boot, Angular 14, MySQL, Razorpay

### ITI Inventory Management System (`2022 – 2024`)
Asset lifecycle and inventory management application supporting 200+ users and 5,000+ tracked items.
- Includes Apache POI Excel bulk import (80% reduction in manual data entry), barcode/QR tracking, depreciation calculation, inter-branch transfers, low-stock/warranty alerts, and user audit trails.
- **Stack:** Spring Boot 2.5, Spring Security, MySQL, Thymeleaf, Apache POI

---

## Experience

**Senior Software Developer — AVICS, Pune (Remote)** · `Nov 2022 – Present`
- Built and maintained enterprise Spring Boot backend services at 99.9%+ availability and sub-200ms API latency.
- Reduced deployment duration from 1 hour to 10 minutes through automated Jenkins and GitHub Actions CI/CD pipelines.
- Maintained 85%+ unit test coverage using JUnit 5 and Mockito; led a team of 5 developers, conducted code reviews, and mentored 3 junior developers to mid-level roles.

**Quality Assurance Engineer — Schneider Electric, Ahmednagar** · `Feb 2018 – Nov 2021`
- Automated production quality reporting for medium-voltage systems, maintaining a 95%+ first-time pass rate.
- Applied 8D root-cause analysis and collaborated with R&D testing teams to complete 3 international product certifications.

---

## Education

- **B.E. in Electrical Engineering** — Sinhgad College of Engineering, Pune (`2012 – 2016`)
- **Java Full Stack Development** — Seed Infotech Pvt. Ltd. (`2021 – 2022`)

---

## Contact

- **Email:** [kirantilekar@icloud.com](mailto:kirantilekar@icloud.com)
- **LinkedIn:** [linkedin.com/in/kiran-tilekar-94173382](https://linkedin.com/in/kiran-tilekar-94173382)
- **GitHub:** [github.com/Kt129673](https://github.com/Kt129673)
- **Resume:** [Kiran_Tilekar_Resume.pdf](https://github.com/Kt129673/ResumeKt/blob/main/output/Kiran_Tilekar_Resume.pdf)
