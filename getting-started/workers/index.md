---
title: "Workers: Background Kafka Consumers"
description: "Wenex background workers consume Kafka events from the microservices: what each worker does, their shared structure and health checks."
---

# Workers

Workers are internal background processes that consume Kafka events produced by the platform's microservices. They have no public REST API — each exposes `GET /status` (health check) and `GET /metrics` (Prometheus); the dispatcher additionally serves its BullMQ dashboard at `/bullmq` and Swagger at `/api`.

## Overview

```mermaid
graph TD
    accTitle: Workers overview
    accDescr: Microservices publish change events to Kafka for the dispatcher, observer, watcher, publisher and logger workers, which write to webhooks, MongoDB, Redis, Elasticsearch, EMQX and PostgreSQL. The preserver serves EMQX over gRPC and the cleaner purges MongoDB, PostgreSQL and Redis.
    subgraph Services
        SVC["microservices\n:3020–:3150"]
    end

    subgraph Infrastructure
        KAFKA[(Kafka)]
        MONGO[(MongoDB)]
        REDIS[(Redis)]
        ES[(Elasticsearch)]
        PG[(PostgreSQL)]
        EMQX[(EMQX / MQTT)]
    end

    subgraph Workers
        DISP["dispatcher :4010"]
        OBS["observer :4020"]
        PRES["preserver :4030"]
        WATCH["watcher :4040"]
        PUB["publisher :4050"]
        LOGG["logger :4060"]
        CLN["cleaner :4070"]
    end

    SVC -->|change events| KAFKA
    KAFKA --> DISP
    KAFKA --> OBS
    KAFKA --> WATCH
    KAFKA --> PUB
    KAFKA --> LOGG
    DISP -->|webhooks| SVC
    OBS --> MONGO
    WATCH --> REDIS & ES
    PUB --> EMQX
    LOGG --> PG
    PRES -->|ExHook gRPC| EMQX
    CLN --> MONGO & PG & REDIS
```

## Worker Summary

| Worker | Port | Role |
|---|---|---|
| [Dispatcher](./dispatcher) | 4010 | Routes MongoDB change events to client webhooks via BullMQ retry queues |
| [Observer](./observer) | 4020 | Aggregates create/update/delete statistics into `special/stats` |
| [Preserver](./preserver) | 4030 | EMQX ExHook gRPC server — handles MQTT auth and session lifecycle |
| [Watcher](./watcher) | 4040 | Syncs grants, APTs, clients, users and configs into Redis, and products, messages and posts into Elasticsearch |
| [Publisher](./publisher) | 4050 | Publishes MQTT messages to EMQX for entity owner/share/client topics |
| [Logger](./logger) | 4060 | Persists audit log entries from Kafka to PostgreSQL |
| [Cleaner](./cleaner) | 4070 | Purges expired records from MongoDB, PostgreSQL, and Redis |

## Events That Fail

A consumer reads a failed event again until it succeeds, and every later event of that partition waits behind it. That is right for a dependency that is away: nothing is lost, and the backlog drains when it returns. An event that can never succeed is logged as an error and dropped instead, with its topic, partition and offset — `dropped <id> of <topic> [<partition>] at <offset>: <reason>`. Dropped are:

- a value PostgreSQL refuses for its column (SQLSTATE class `22`, or `23502` for a missing required one);
- a document its Mongoose schema refuses;
- a document Elasticsearch, or a message EMQX, refuses with `400`;
- a delete that arrives without its before-image, when the worker cannot act on the id alone.

Alert on `dropped` in the worker logs: each line is one event whose effect is missing. Two of them need an action:

- **A dropped delete of a grant, APT or client** (`before` is missing when MongoDB no longer holds the pre-image) leaves it cached in Redis, so the permission stays in force until you remove the key.
- **`Limit of total fields … has been exceeded`** means search is missing that document. Raise the limit of the index, then reindex from MongoDB.

## Internal Structure

Most workers share this layout:

```
apps/workers/<name>/src/
├── main.ts              # HTTP health server + Kafka consumer bootstrap
├── app.module.ts        # Root module — DB connections, BullMQ, Kafka clients
├── app.controller.ts    # HTTP: /status, /metrics
├── app.service.ts       # Core business logic invoked by processor/controller
├── app.processor.ts     # @Process() — BullMQ job handler (dispatcher only)
├── app.task.ts          # @Timeout()/@Cron() — scheduled tasks
└── modules/
    └── <domain>/
        └── <entity>/    # Domain-scoped sub-modules
```

## Health Check

Every worker exposes `/status`:

```bash
curl http://localhost:4010/status    # dispatcher
curl http://localhost:4020/status    # observer
curl http://localhost:4030/status    # preserver
curl http://localhost:4040/status    # watcher
curl http://localhost:4050/status    # publisher
curl http://localhost:4060/status    # logger
curl http://localhost:4070/status    # cleaner
```

Possible dependencies reported: `redis`, `mongo`, `pgsql`, `kafka`.
