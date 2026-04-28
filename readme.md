# 🔗 URL Shortener

> A **production-grade, horizontally scalable URL Shortener** built with **Java & Spring Boot**, designed using real system-design principles rather than tutorial shortcuts.

This project focuses on **scalability, performance, resilience, and clean architecture**, demonstrating how real backend systems are built for high availability.

## 🌍 Live Demo
Swagger UI: [http://ec2-13-219-183-180.compute-1.amazonaws.com:8080/swagger-ui/index.html](http://ec2-13-219-183-180.compute-1.amazonaws.com:8080/swagger-ui/index.html)

---

## 🚀 Features

- **Short URL Generation:** Converts long URLs to short, shareable links.
- **Fast Redirection:** Read-heavy optimized architecture for extremely low latency.
- **Distributed-Safe ID Generation:** Uses Redis `INCR` and Base62 encoding for globally unique IDs.
- **High Performance Caching:** Redis-based cache-aside pattern to reduce database load.
- **Rate Limiting:** Redis-backed sliding window IP-based throttling.
- **Horizontal Database Scaling:** Custom MySQL sharding with hash-based routing.
- **Graceful Degradation:** Fail-open strategy to maintain availability if Redis goes down.

---

## 🛠️ Tech Stack

- **Backend:** Java 17, Spring Boot, Spring Web, Spring JDBC
- **Database:** MySQL (Sharded)
- **Cache & Rate Limiting:** Redis
- **Infrastructure:** Docker (for Redis / MySQL instances)

---

## 🏗️ System Architecture

### High-Level Flow
```mermaid
graph TD
    Client[Client] --> LB[Load Balancer]
    LB --> App[Stateless Spring Boot Application]
    App --> Redis[(Redis: Cache | Rate Limiter | ID Gen)]
    App --> ShardRouter{Shard Router}
    ShardRouter --> DB1[(MySQL Shard 1)]
    ShardRouter --> DB2[(MySQL Shard 2)]
    ShardRouter --> DB3[(MySQL Shard N)]
```

### Core Design Principles

#### 1️⃣ Stateless Application Layer
The application servers are completely stateless (no session or in-memory state). This allows the application to be horizontally scaled simply by adding more instances behind the load balancer.

#### 2️⃣ Distributed ID Generation
In-memory counters fail in distributed systems, and UUIDs are too long for short URLs.
- **Approach:** `Redis INCR` → Numeric ID → Base62 Encoding → Short Code
- **Benefits:** Restart-safe, globally unique across multiple app instances, and yields short, URL-friendly strings.

#### 3️⃣ Database Horizontal Scaling (Sharding)
To prevent a single MySQL instance from becoming a bottleneck, the database is horizontally scaled using sharding.
- **Shard Key:** `shortCode`
- **Routing Strategy:** `shardId = abs(hash(shortCode)) % N`
- **Implementation:** Spring Data JPA was intentionally avoided in favor of `JdbcTemplate` to maintain full control over the shard routing at the application layer. Each shard is an independent MySQL instance with an identical schema. This mirrors how sharded systems are implemented in real production environments.

#### 4️⃣ Caching Strategy
Optimized for a read-heavy workload using the **Cache-Aside Pattern**.
- **Key:** `shortCode → longUrl`
- **Flow:** `GET /{shortCode}` → Redis (Hit? Redirect) → (Miss?) MySQL → Redis → Redirect

#### 5️⃣ Resilience & Rate Limiting
- **Rate Limiting:** Applied to `POST /shorten` using a Redis-backed sliding window to throttle requests by IP, returning HTTP `429 Too Many Requests` when exceeded.
- **Fail-Open Strategy:** Redis is treated as an optimization layer, not a single point of failure. If Redis is unavailable, requests fail-open and fall back to MySQL, ensuring the application remains available (Availability over optimization).

---

## 🧪 Testing & Validation

- **APIs:** Tested comprehensively using Swagger and `curl`.
- **Shard Routing:** Verified by inspecting multiple independent MySQL instances to ensure deterministic data distribution.
- **Resilience:** Chaos testing performed by stopping the Redis container to validate graceful fallback mechanisms.

---

## 🎯 Interview-Ready Summary

> Built a URL Shortener with a stateless Spring Boot backend, Redis for caching, rate limiting, and distributed ID generation, and horizontally scaled the database using hash-based sharding across multiple MySQL instances. The system gracefully degrades when Redis is unavailable to ensure high availability.

---

## 📌 Project Status

**Completed (v1):**
- ✅ Core functionality
- ✅ Scalability
- ✅ Safety
- ✅ Resilience
- ✅ Horizontal DB scaling

The project is **feature-complete and interview-ready**.

---

## 📄 License

This project is for learning and demonstration purposes.
