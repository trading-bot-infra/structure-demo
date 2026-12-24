# Distributed Crypto Trading Platform

> **A distributed, event-driven cryptocurrency trading platform for real-time market data processing and cross-exchange trading execution.**

Built with **Go, Python, NestJS, Next.js, Kafka, Redis, gRPC, PostgreSQL and Kubernetes**.

---

## Project Goal

The goal of this project is not only to implement a trading strategy, but to demonstrate how a real-world distributed trading system can be designed and operated.

## Architecture

The system is composed of five core services:

* **Trading Console** — Web interface for strategy control and visualization
* **User Service** — API, authentication and persistent data management
* **Market Data Service** — Real-time market data collection and normalization
* **Strategy Service** — Cross-exchange trading strategy and execution orchestration
* **Exchange Service** — Unified exchange interface through gRPC

## Services

| Service                 | Technology              | Responsibility                               |
| ----------------------- | ----------------------- | -------------------------------------------- |
| **Trading Console**     | Next.js                 | Web UI, strategy control and visualization   |
| **User Service**        | NestJS                  | API, authentication and persistence          |
| **Market Data Service** | Python / FastAPI        | Receiving real-time data and normalization   |
| **Strategy Service**    | Go / Gin                | Trading strategy and execution orchestration |
| **Exchange Service**    | Python / FastAPI / gRPC | Exchange abstraction and order execution     |

## Failure Handling

Cross-exchange arbitrage requires two orders on different exchanges. If one leg fails, the position becomes unhedged.

| Scenario | Handling |
| --- | --- |
| Partial fill | adjust the opposite leg to the filled quantity |
| Order rejected / timeout | cancel or reverse the filled leg |
| Exchange disconnect | stop new orders, retry with backoff |
| Price moves before second leg | hedge at market within a loss limit |

## Engineering Decisions

### Why Redis?

Market data changes continuously and has a very short useful lifetime.

Redis is used as the real-time data layer between Market Data Service and Strategy Service.

Strategy only needs the latest price, so Redis Pub/Sub provides low-latency fan-out without the overhead of durable storage.

---

### Why Kafka?

Trading events need to be decoupled from database persistence.

Kafka allows the Strategy Service to publish trading events while the User Service consumes and persists them independently.

Trade records must not be lost. Kafka provides durability and replay, so the User Service can recover from downtime without losing events.

---

### Why gRPC?

The Exchange Service provides a strongly typed internal API for trading operations.

This allows the trading strategy to remain independent from exchange-specific APIs.

Protobuf contracts and lower latency than REST suit synchronous order calls where the strategy needs the execution result immediately.

**Service contract** ([full definition](https://github.com/trading-bot-infra/proto/blob/main/exchange/v1/exchange.proto)):

```protobuf
service ExchangeService {
    rpc GetAccount    (GetAccountRequest)    returns (GetAccountResponse);
    rpc PlaceOrder    (PlaceOrderRequest)    returns (PlaceOrderResponse);
    rpc QueryOrder    (QueryOrderRequest)    returns (QueryOrderResponse);
    rpc CancelOrder   (CancelOrderRequest)   returns (CancelOrderResponse);
    rpc GetMarket     (GetMarketRequest)     returns (GetMarketResponse);
    rpc SetLeverage   (SetLeverageRequest)   returns (SetLeverageResponse);
    rpc SetMarginMode (SetMarginModeRequest) returns (SetMarginModeResponse);
}
```

---

### Why Go?

The Strategy Service handles concurrent market data processing and trading execution.

Go provides lightweight concurrency primitives and is well suited for building high-concurrency backend services.

---

### Why Kubernetes?

All services are independently deployable and run as containerized workloads.

Kubernetes provides service discovery, health checks, rolling deployments and workload management.

---

## Detailed Architecture

For the detailed architecture diagram, including service boundaries, infrastructure and communication paths, see the draw.io architecture diagram below.

<p align="center">
    <img width="1232" height="842" alt="trading-architecture-k8s drawio" src="https://github.com/user-attachments/assets/f5e864d7-d984-413e-ae44-3e137a757689" />
</p>
