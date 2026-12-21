# Vinícius Rodrigues Silva

Backend Engineer working with **Java, Kotlin, and Spring** across B2C consumer financial platforms and backoffice billing and reporting systems.  
Focused on data accuracy, resilient asynchronous workflows, and distributed backend engineering transferable to any reliability-critical domain.  
**Open to international remote roles.**

[Portfolio](https://rsvinicius.github.io/portfolio/) · [Resume (PDF)](https://github.com/rsvinicius/resume/blob/main/pdf/Vinicius_Silva_CV_EN.pdf) · [LinkedIn](https://www.linkedin.com/in/rs-vinicius/) · [vrodrigues.code@gmail.com](mailto:vrodrigues.code@gmail.com)

---

## Selected Impact

- **Billing control:** Implemented a billing control protecting tens of thousands of dollars/month in contracted revenue.
- **Billing accuracy:** Fixed a discount calculation bug, eliminating tens of thousands of dollars/month in incorrect charges.
- **Settlement reporting:** Took technical ownership of billing and shipped a settlement and reconciliation reporting pipeline with safe retries and on-demand generation, enabling new merchants to adopt a new settlement model.
- **Team enablement:** Mentored new engineers through their first independent deliveries and shared billing domain knowledge to reduce single-person dependency.

## Experience

- **Trustly — Software Engineer** *(Jan 2026 – Present)*  
  Java backend development across Backoffice (merchant billing and settlement/reconciliation reporting with Spring Batch and Quartz), B2C Consumer Portal, and Consumer Gateway APIs for external chatbots and partners, integrating low-memory file streaming (PDF, ZIP, CSV) with other teams' AWS S3, Lambda, and SFTP delivery.
- **Alelo Brasil — Software Engineer** *(May 2021 – Jan 2026)*  
  Built core B2C card management services in Java and Kotlin (Spring Boot) for the Meu Alelo app (card listing, statements, invoices, balance transfers, lock/unlock), supporting millions of users with 99.99% availability during payday peaks. Decoupled synchronous bottlenecks with ActiveMQ and Spring Batch, applied Redis caching and circuit breakers, and ran zero-downtime schema changes on Oracle and MongoDB.

## Open Source & Projects

- **[MockK](https://github.com/mockk/mockk)** *(Merged Open-Source Contribution · [v1.14.0 release notes](https://github.com/mockk/mockk/releases/tag/1.14.0))*  
  Fixed state leakage in verification mechanisms for Kotlin's mocking library, preserving hermetic test isolation.
- **[dotme](https://github.com/rsvinicius/dotme)** *(Creator & Maintainer)*  
  Declarative dotfiles management CLI with atomic symlink reconciliation, pattern filtering, and syntax validation.
- **[Antifraud System](https://github.com/rsvinicius/antifraud-system)** *(PoC / Personal Project)*  
  Spring Boot backend proof of concept implementing 4-tier RBAC, IP/card blocklists, and heuristic validation rules with dynamic limit feedback.

## Stack & Production Practices

- **Languages & Frameworks:** Java, Kotlin, SQL, Bash · Spring Boot, Spring Batch, Spring Security, Quartz Scheduler
- **Data & Messaging:** PostgreSQL, MySQL, Oracle, MongoDB, Redis · ActiveMQ
- **Infrastructure & Observability:** AWS S3 & Lambda *(cross-team integration)*, OpenShift, Docker, Linux · Datadog, Dynatrace, Kibana
- **Proven Practices:** Safe retries and on-demand batch execution, low-memory file streaming, zero-downtime schema migrations, and hermetic automated testing (MockK, SonarQube, Veracode, Detekt).
