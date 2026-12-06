# Distributed Typeahead Engine

A containerized, low-latency **Search Autocomplete & Typeahead Engine** built with **Spring Boot 3 (Java 17)**, **Redis**, **PostgreSQL**, and **React**.

Designed to model production autocomplete pipelines, the system combines **Consistent Hashing** for cache shard routing, a **Cache-Aside** read path for sub-5ms prefix lookups, and **In-Memory Write Aggregation** to reduce database write amplification by up to 90%.

---

## Architecture

```mermaid
flowchart TD
    Client["React Dashboard (Nginx)"] -->|"GET /api/suggestions?q=prefix"| API["Spring Boot API"]
    Client -->|"POST /api/search"| API

    API -->|"1. Route prefix key"| Ring["Consistent Hashing Ring"]
    Ring -->|"2. Lookup shard"| Redis[("Redis Cache")]
    Redis -.->|"Cache Miss Fallback"| Postgres[("PostgreSQL")]
    Postgres -.->|"Populate Cache"| Redis

    API -->|"3. Aggregate search count"| Buffer["ConcurrentHashMap Buffer"]
    Buffer -->|"4. Batch flush every 30s"| Postgres
```

### Core Components

1. **Consistent Hashing Ring (`ConsistentHashingService`)**
   - Maps cache keys across simulated Redis shards (`RedisNode1`, `RedisNode2`, `RedisNode3`) with dynamic node registration and ring inspection endpoints.
   - Limits key redistribution to $1/(N+1)$ on scale-out instead of full-cache invalidation.

2. **Cache-Aside Prefix Lookup (`SuggestionService` & `TrendingSearchService`)**
   - Serves hot prefix queries directly from Redis in **2–5 ms** and falls back to indexed PostgreSQL queries on cold misses.
   - Tracks real-time hit/miss telemetry via `CacheStatsService`.

3. **Aggregated Write Buffering (`SearchSubmissionService` & `BatchWriteScheduler`)**
   - Buffers incoming search submissions in a thread-safe `ConcurrentHashMap`.
   - Flushes aggregated frequency increments to PostgreSQL every **30 seconds** in a single batch transaction, cutting write transactions by ~90% under high QPS.

---

## Project Structure

```text
distributed-typeahead-engine/
├── backend/
│   ├── src/main/java/com/example/typeahead/
│   │   ├── config/          # Redis, scheduler, and CORS configuration
│   │   ├── controller/      # REST APIs (/api/suggestions, /api/search, /api/cache, /api/hashing)
│   │   ├── model/           # JPA QueryEntry entity
│   │   ├── repository/      # Prefix query & frequency persistence
│   │   └── service/         # Consistent hashing, cache-aside, write buffer, batch scheduler
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   ├── schema.sql
│   │   └── data.sql
│   ├── pom.xml
│   └── Dockerfile
├── frontend/
│   ├── src/                 # React autocomplete UI, hash-ring visualizer, cache telemetry
│   ├── nginx.conf
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
└── PERFORMANCE_REPORT.md
```

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/suggestions?q={prefix}` | Fetch top ranked autocomplete suggestions for a prefix |
| `GET` | `/api/suggestions/trending` | Fetch top trending search queries |
| `POST` | `/api/search` | Submit a search query into the in-memory write buffer |
| `GET` | `/api/cache/stats` | Retrieve cache hit/miss metrics and hit ratio |
| `POST` | `/api/cache/reset` | Reset cache telemetry counters |
| `GET` | `/api/hashing/ring` | Inspect the consistent hashing ring state |
| `GET` / `POST` | `/api/hashing/nodes` | List or dynamically add cache nodes to the ring |
| `GET` | `/api/hashing/route?key={k}` | Inspect which node owns a given cache key |
| `GET` | `/api/hashing/buffer` | Inspect current pending in-memory write buffer |

---

## Quick Start

### Run with Docker Compose

```bash
git clone https://github.com/Rabari9999/distributed-typeahead-engine.git
cd distributed-typeahead-engine
docker compose up --build
```

- **Frontend Dashboard**: `http://localhost:8081`
- **Backend API**: `http://localhost:8080`
- **PostgreSQL**: `localhost:5432` (`typeahead_db`)
- **Redis**: `localhost:6379`

---

## Performance Benchmarks

See [PERFORMANCE_REPORT.md](PERFORMANCE_REPORT.md) for detailed latency comparisons, cache hit-rate modeling, write-batching math, and failure trade-off analysis:

- **Redis Cache Hit**: **2 ms – 5 ms**
- **PostgreSQL Indexed Miss**: **45 ms – 80 ms**
- **Write Amplification Reduction**: **~90%** via 30s in-memory aggregation
