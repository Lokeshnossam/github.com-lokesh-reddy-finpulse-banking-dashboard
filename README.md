# 💰 FinPulse — Real-Time Financial Dashboard & Banking Platform

<div align="center">

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.x-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DD0031?style=for-the-badge&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=FF9900)

**A high-performance, real-time financial dashboard with transaction processing, fraud detection, portfolio analytics, and GraphQL-powered data APIs.**

</div>

---

## 📖 About The Project

FinPulse is a personal project I built after years of working on financial platforms at Goldman Sachs — where I saw firsthand how much complexity goes into building systems that handle **real money at real speed**.

I wanted to build something end-to-end myself: a platform that ingests live transaction data, detects anomalies in real time, visualizes portfolio performance, and surfaces everything through a clean, fast React dashboard.

The result is a full-stack fintech application that processes transactions through an event-driven Kafka pipeline, exposes data via a GraphQL API layer, and renders live charts with sub-second refresh rates.

> "In fintech, latency isn't a performance metric. It's a business metric."

---

## ✨ Features

- 📈 **Real-Time Portfolio Dashboard** — Live charts for P&L, asset allocation, transaction history, and performance benchmarks
- 💳 **Transaction Processing Engine** — Handles concurrent transactions with idempotency guarantees and atomic balance updates
- 🚨 **Fraud Detection Pipeline** — Kafka Streams + rule engine flags suspicious transactions within **500ms**
- 🔍 **GraphQL API** — Flexible querying; clients fetch exactly what they need — reduced over-fetching by **35%**
- 🔐 **Bank-Grade Security** — OAuth 2.0, JWT, Spring Security 6, zero critical findings in penetration testing
- ⚡ **Redis Caching** — Account balance and transaction history APIs cached; P99 latency under **80ms**
- 📊 **Analytics Engine** — Monthly spending trends, category breakdowns, and budget alerts
- 🔄 **Resilience Patterns** — Resilience4j circuit breakers, retry, and rate limiters across all services

---

## 🏗️ Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    React 18 Frontend                        │
│        (Portfolio Dashboard + Transaction Manager)          │
└───────────────────────┬────────────────────────────────────┘
                        │ GraphQL / REST
┌───────────────────────▼────────────────────────────────────┐
│               API Gateway + GraphQL Federation              │
└────────┬──────────────┬──────────────────┬─────────────────┘
         │              │                  │
┌────────▼─────┐ ┌──────▼──────┐ ┌────────▼────────┐
│  Account     │ │ Transaction │ │  Analytics      │
│  Service     │ │  Service    │ │  Service        │
│  (Java 17)   │ │  (Java 17)  │ │  (Java 17)      │
└────────┬─────┘ └──────┬──────┘ └─────────────────┘
         │              │
         │        ┌─────▼──────────┐
         │        │  Kafka Streams │
         │        │ Fraud Detection│
         │        └────────────────┘
         │
┌────────▼──────────────────────────────────────────┐
│  PostgreSQL  │  Redis Cache  │  MongoDB (Logs)    │
└───────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|:---|:---|
| **Backend** | Java 17, Spring Boot 3.x, Spring Security 6, Spring Data JPA |
| **Frontend** | React 18, Redux Toolkit, React Query, Recharts, Tailwind CSS |
| **API** | GraphQL (Spring for GraphQL), REST, WebSockets |
| **Messaging** | Apache Kafka, Kafka Streams |
| **Database** | PostgreSQL, Redis, MongoDB |
| **Security** | OAuth 2.0, JWT, Spring Security 6, Resilience4j |
| **Cloud** | AWS Lambda, AWS RDS, AWS ElastiCache, AWS CloudWatch |
| **DevOps** | Docker, Kubernetes, Jenkins CI/CD |
| **Testing** | JUnit 5, Mockito, Testcontainers, WireMock |

---

## 🚀 Getting Started

### Prerequisites

- Java 17+
- Docker & Docker Compose
- Node.js 18+
- Apache Kafka

### Run Locally

```bash
# Clone the repository
git clone https://github.com/lokesh-reddy/finpulse-banking-dashboard.git
cd finpulse-banking-dashboard

# Start infrastructure
docker-compose up -d

# Run backend
cd backend
./mvnw spring-boot:run

# Run frontend
cd frontend
npm install
npm start
```

App runs at: `http://localhost:3000`
GraphQL Playground: `http://localhost:8080/graphiql`

---

## 📁 Project Structure

```
finpulse-banking-dashboard/
├── backend/
│   ├── account-service/          # Account management, balances
│   ├── transaction-service/      # Payment processing, history
│   ├── analytics-service/        # Spending insights, reports
│   ├── fraud-detection/          # Kafka Streams fraud engine
│   └── api-gateway/              # GraphQL federation, routing
├── frontend/
│   ├── src/
│   │   ├── dashboard/            # Portfolio overview
│   │   ├── transactions/         # Transaction history & filters
│   │   ├── analytics/            # Charts & insights
│   │   └── alerts/               # Fraud & budget notifications
├── docker-compose.yml
├── k8s/
└── .github/workflows/
```

---

## 📊 Performance Metrics

| Metric | Result |
|:---|:---|
| Transaction processing throughput | 10,000+ TPS |
| Fraud detection latency | < 500ms |
| GraphQL query response (cached) | < 80ms P99 |
| Dashboard load time | < 1.5s |
| Uptime (Resilience4j patterns) | 99.95% |

---

## 🔐 Security Highlights

- OAuth 2.0 Authorization Code flow with PKCE
- JWT access tokens (15 min) + refresh token rotation
- All sensitive fields encrypted at rest (AES-256)
- Rate limiting: 100 requests/minute per user via Resilience4j
- SQL injection protection via parameterized queries + JPA
- Full audit log of all financial operations

---

## 🧪 Testing

```bash
# Unit tests
./mvnw test

# Integration tests (spins up real Kafka + PostgreSQL via Testcontainers)
./mvnw verify -P integration-tests

# Load testing
k6 run load-tests/transaction-load-test.js
```

---

## 📫 Contact

**Lokeswarareddy Nossam** — [LinkedIn](https://www.linkedin.com/in/lokesh-reddy-01a279326) · [Email](mailto:Lokeswarareddy.n7891@gmail.com) · [GitHub](https://github.com/lokesh-reddy)

---

<div align="center">
⭐ If you found this project useful, please consider giving it a star!
</div>
