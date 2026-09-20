# structure-demo

# 🚀 Distributed Crypto Trading Platform

> **A distributed, event-driven cryptocurrency trading platform for real-time market data processing and cross-exchange trading execution.**

Built with **Go, Python, NestJS, Next.js, Kafka, Redis, gRPC, PostgreSQL and Kubernetes**.

---

## 🏗️ Architecture

The system is composed of five core services:

* **Trading Console** — Web interface for strategy control and visualization
* **User Service** — API, authentication and persistent data management
* **Market Data Service** — Real-time market data collection and normalization
* **Strategy Service** — Cross-exchange trading strategy and execution orchestration
* **Exchange Service** — Unified exchange interface through gRPC

### High-Level Architecture

```mermaid
flowchart TB

    User["👤 User"]

    Console["🖥️ Trading Console<br/>Next.js"]

    UserService["👤 User Service<br/>NestJS"]

    Strategy["⚡ Strategy Service<br/>Go"]

    MarketData["📊 Market Data Service<br/>Python / FastAPI"]

    ExchangeService["🔌 Exchange Service<br/>Python / FastAPI<br/>gRPC / CCXT"]

    Redis[("🔴 Redis<br/>Real-Time Market Data")]

    Kafka[("🟠 Kafka<br/>Trading Events")]

    PostgreSQL[("🐘 PostgreSQL<br/>Persistent Storage")]

    ExchangeA["🏦 Exchange A"]
    ExchangeB["🏦 Exchange B"]

    User -->|"Web UI"| Console

    Console -->|"HTTP API"| UserService

    UserService -->|"SQL"| PostgreSQL

    ExchangeA -->|"Market Data"| MarketData
    ExchangeB -->|"Market Data"| MarketData

    MarketData -->|"Normalized Bid / Ask"| Redis

    Redis -->|"Real-Time Data"| Strategy

    Strategy -->|"gRPC"| ExchangeService

    ExchangeService -->|"Exchange API"| ExchangeA
    ExchangeService -->|"Exchange API"| ExchangeB

    Strategy -->|"Trading Events"| Kafka

    Kafka -->|"Consume Events"| UserService
```

---

## 🔄 Data Flow

### Market Data Flow

```mermaid
flowchart LR

    A["Exchange A"]
    B["Exchange B"]

    M["Market Data Service<br/>Python / FastAPI"]

    R[("Redis")]

    S["Strategy Service<br/>Go"]

    A -->|"Market Data"| M
    B -->|"Market Data"| M

    M -->|"Normalize<br/>Bid / Ask"| R

    R -->|"Real-Time Data"| S
```

**Flow:**

`Exchange → Market Data Service → Normalize → Redis → Strategy`

The Market Data Service abstracts exchange-specific market data formats and provides a unified real-time data stream to the Strategy Service.

---

### Trading Flow

```mermaid
sequenceDiagram

    participant S as Strategy Service
    participant E as Exchange Service
    participant X as Exchange
    participant K as Kafka
    participant U as User Service
    participant DB as PostgreSQL

    S->>E: Place Order (gRPC)
    E->>X: Exchange API
    X-->>E: Order Result
    E-->>S: Order ID / Status

    S->>K: Publish Trading Event

    K-->>U: Consume Event

    U->>DB: Persist Trading Record
```

The Strategy Service is responsible for deciding **when and where to trade**, while the Exchange Service provides a unified interface for interacting with different exchanges.

---

## 🔁 Trading Lifecycle

```mermaid
flowchart LR

    Opportunity["💡 Opportunity"]

    Submitted["📤 Submitted"]

    Partial["⏳ Partial"]

    Filled["✅ Filled"]

    Hedge["🛡️ Hedge / Retry"]

    Result["📈 Trading Result<br/>PnL / Slippage / Fee"]

    Opportunity --> Submitted

    Submitted --> Filled

    Submitted --> Partial

    Partial --> Filled

    Partial --> Hedge

    Filled --> Result

    Hedge --> Result
```

The trading lifecycle records the execution status of each trading operation and allows the system to track the complete execution process.

---

## 🧩 Service Responsibilities

| Service                 | Technology              | Responsibility                               |
| ----------------------- | ----------------------- | -------------------------------------------- |
| **Trading Console**     | Next.js                 | Web UI, strategy control and visualization   |
| **User Service**        | NestJS                  | API, authentication and persistence          |
| **Market Data Service** | Python / FastAPI        | Market data collection and normalization     |
| **Strategy Service**    | Go                      | Trading strategy and execution orchestration |
| **Exchange Service**    | Python / FastAPI / gRPC | Exchange abstraction and order execution     |

---

## 💡 Engineering Decisions

### Why Redis?

Market data changes continuously and has a very short useful lifetime.

Redis is used as the real-time data layer between Market Data Service and Strategy Service.

---

### Why Kafka?

Trading events need to be decoupled from database persistence.

Kafka allows the Strategy Service to publish trading events while the User Service consumes and persists them independently.

---

### Why gRPC?

The Exchange Service provides a strongly typed internal API for trading operations.

```text
Strategy Service
       │
       │ gRPC
       ▼
Exchange Service
       │
       ├── Exchange A
       ├── Exchange B
       └── Exchange C
```

This allows the trading strategy to remain independent from exchange-specific APIs.

---

### Why Go?

The Strategy Service handles concurrent market data processing and trading execution.

Go provides lightweight concurrency primitives and is well suited for building high-concurrency backend services.

---

### Why Kubernetes?

All services are independently deployable and run as containerized workloads.

Kubernetes provides service discovery, health checks, rolling deployments and workload management.

---

## 📊 Persistence Model

Trading records are organized into three levels:

```mermaid
flowchart TB

    Run["Run<br/>Strategy Execution"]

    Trace["Trace<br/>Individual Trading Trace"]

    Log["TradingLog<br/>Execution Events"]

    Run --> Trace
    Trace --> Log
```

This structure allows the system to trace a trading execution from a strategy run down to individual execution events.

---

## 🔐 Reliability & Failure Handling

The system records trading events and order lifecycle information to support failure analysis and recovery.

Key scenarios include:

* Order execution failure
* Partial fills
* Slippage
* Exchange API errors
* Service restart
* Kafka consumer restart
* Unknown order result after timeout

For an unknown order result, the system should reconcile the actual exchange order state before retrying the operation to avoid duplicate execution.

---

## 📐 Detailed Architecture

For the detailed architecture diagram, including service boundaries, infrastructure and communication paths, see the draw.io architecture diagram below.

<p align="center">
 <img width="1077" height="669" alt="截圖 2026-09-20 下午4 21 20" src="https://github.com/user-attachments/assets/fb4e47b6-5b2f-4f19-8e49-ad7f767126bd" />

</p>

---

## 🚀 Key Features

* ⚡ Real-time market data processing
* 🔄 Cross-exchange arbitrage strategy
* 🔌 Exchange abstraction through gRPC
* 📡 Event-driven trading records with Kafka
* 🔴 Redis-based real-time data distribution
* 📊 Trading lifecycle and trace tracking
* 🐳 Containerized microservices
* ☸️ Kubernetes deployment
* 🔁 CI/CD pipeline with automated testing and deployment

---

## 🎯 Project Goal

The goal of this project is not only to implement a trading strategy, but to demonstrate how a real-world distributed trading system can be designed and operated.
