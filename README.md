# Vaibhav Khanna

**Backend and Full-Stack Engineer.** I build systems where concurrency and data correctness are the hard part, and I back each claim with a test that would fail if it were false.

SDE Intern at **TMRW, Aditya Birla Fashion & Retail** · B.Tech CSE at **IIIT Nagpur**, class of 2027 · Bangalore

[![Portfolio](https://img.shields.io/badge/Portfolio-vaibhav--khanna--portfolio-1E4D3B?style=flat-square)](https://vaibhav-khanna-portfolio.onrender.com)
[![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-B2541C?style=flat-square)](https://vaibhav-khanna-portfolio.onrender.com/vaibhav-khanna-resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-thevaibhavkhanna-1A1714?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/thevaibhavkhanna)
[![Email](https://img.shields.io/badge/Email-write%20to%20me-1A1714?style=flat-square&logo=gmail&logoColor=white)](mailto:bt23cse060@iiitn.ac.in)

---

## Right now

At **TMRW** I work on the commerce platform behind several D2C fashion brands: Node.js services on MongoDB, Redis and Kafka, and the React storefronts and React Native apps customers use.

- Built **warehouse enable/disable end to end across three services**, with Redis pub/sub cache invalidation, Kafka events and a background job that zeroes inventory off the request path.
- Consolidated duplicated Redis wiring into **one shared module** with a publisher/subscriber split and resubscribe-on-reconnect, so a dropped connection no longer leaves a service deaf to invalidations.
- Added **MongoDB projections** to the order and product APIs without loosening the checks that cart and checkout rely on.
- Cut **product-filter payloads by 60%** on listing pages, and shipped storefront features, flicker-free A/B bucketing and React Native crash fixes.

## Selected work

Every project below has a case study with an interactive figure on [my portfolio](https://vaibhav-khanna-portfolio.onrender.com/work).

### [QueueZero](https://github.com/Vaibhav-Khanna001/QueueZero) · clinic booking with no double-bookings
`React 19` `NestJS` `PostgreSQL 16` `Prisma` `TypeScript` `Docker` · [Live demo](https://queuezero-web.onrender.com) · [Case study](https://vaibhav-khanna-portfolio.onrender.com/work/queuezero)

When two patients click the same slot at the same moment, exactly one booking is created. The whole concurrency control is one conditional `UPDATE`, with a partial unique index as a second, independent layer.
**Tested by** an end-to-end test that fires 25 simultaneous bookings at one slot and expects one `201 Created` and twenty-four `409 Conflict`, on every push, against real PostgreSQL.

### [PulseBoard](https://github.com/Vaibhav-Khanna001/PulseBoard) · self-hosted uptime monitoring and status pages
`React 19` `NestJS 12` `PostgreSQL 16` `TypeORM` `Docker Compose` `Prometheus` · [Live demo](https://pulseboard-kpt0.onrender.com) · [Case study](https://vaibhav-khanna-portfolio.onrender.com/work/pulseboard)

Seven probe types, incident detection, latency analytics and public status pages. Several API replicas share one schedule with no queue and no coordinator: `FOR UPDATE SKIP LOCKED` lets PostgreSQL decide which replica checks which monitor. Alerts are sent only after commit, and user-supplied URLs pass an SSRF guard.
**Tested by** 217 tests; CI boots the full Docker stack and runs Playwright against it.

### Ledgerly · double-entry ledger and payments core
`Java 21` `Spring Boot 3.5` `PostgreSQL 17` `jqwik` `Prometheus` · [Case study](https://vaibhav-khanna-portfolio.onrender.com/work/ledgerly) · *private repository, walkthrough on request*

Money is never created, destroyed or silently rewritten, and the rules that guarantee it live in PostgreSQL rather than in application code. I benchmarked three overdraft-prevention strategies on one workload: ordered row locking reached **1,451 TPS** and shed **0 of 3,000** requests under 60% hot-row contention, where serializable-with-retry shed 478.
**Tested by** 100+ tests, including property-based tests.

### [Lifeline](https://github.com/Vaibhav-Khanna001/LifeLine) · emergency blood-donor matching · *in development*
`NestJS 12` `PostgreSQL 17 + PostGIS` `Socket.IO` `Testcontainers` `k6` · [Case study](https://vaibhav-khanna-portfolio.onrender.com/work/lifeline)

A hospital verifies each request; compatible, eligible donors nearby are alerted in widening 3 → 8 → 15 km waves, a unit is locked atomically on accept, and alerts stop once the need is met.

## Also built

| Project | What it is | Stack |
|---|---|---|
| [InductL](https://github.com/Vaibhav-Khanna001/InductL_Compiler) | A language where promises are part of the syntax: the compiler proves `ensure balance >= 0` on every path, or refuses to compile | C++ · Flex · Bison |
| [CodeSphere](https://github.com/Vaibhav-Khanna001/CodeSphere) | Online judge that runs untrusted C++, Java and Python in a locked-down Docker sandbox | React · Express · MongoDB · Docker |
| [Fraud Detection](https://github.com/Vaibhav-Khanna001/Fraud-Detection) | Four ways to handle rare fraud, compared on two datasets: 95% precision and 82% recall on real card payments | Python · XGBoost · scikit-learn |
| [SDE Prep Tracker](https://github.com/Vaibhav-Khanna001/SDE-DashBoard) | A 138-topic interview tracker, built as a test bed for the React Compiler | React 19 · TypeScript · Vite |
| [Portfolio](https://github.com/Vaibhav-Khanna001/MyPortfolio) | Interactive figures driven by tested models, ink and paper themes, 140+ tests | React 19 · Vite · Playwright |

## Toolbox

| | |
|---|---|
| **Backend** | Node.js · NestJS · Express · Spring Boot · REST API design · Microservices |
| **Data** | PostgreSQL · MongoDB · Redis · Kafka · Prisma · TypeORM · PostGIS |
| **Frontend** | React 19 · TypeScript · Next.js · TanStack Query · Tailwind CSS · React Native · Shopify Liquid |
| **Infrastructure** | Docker · GitHub Actions · Nginx · AWS EC2 · Prometheus · Grafana · Linux |
| **Testing** | Vitest · Jest · JUnit · Playwright · Testcontainers · jqwik · k6 |
| **Languages** | TypeScript · JavaScript · Java · C++ · Python · SQL |

## How I work

- **Invariants belong in the database.** Constraints keep holding when the code above them is rewritten.
- **Measure before choosing.** Percentiles and shed requests, not averages, picked Ledgerly's locking strategy.
- **Design the failure path with the feature.** A reschedule secures the new slot before it releases the old one.
- **Delete more than I add.** Merging two copies of the same Redis wiring was worth more than a new feature.

## Beyond the code

- **LeetCode Knight**: maximum contest rating 1920 (top 5%), 500+ problems solved.
- **IEEE ICCCMLA 2026**: co-author of *Cross-Domain Transferability of Chunking Strategies for Retrieval-Augmented Generation: A Meta-Analysis and Taxonomy* (accepted).
- **Head of Operations, TantraFiesta '25**: led a 30+ member team running 20+ hackathons and contests for 1,000+ participants.

---

Open to software engineering roles. The quickest way to reach me is [email](mailto:bt23cse060@iiitn.ac.in).
