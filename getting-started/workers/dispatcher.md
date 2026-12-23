---
title: "Dispatcher Worker: CQRS Webhooks"
description: "The dispatcher worker delivers CQRS webhooks: it reads MongoDB change events from Kafka and posts them to each subscribed client's webhook URL."
---

# Dispatcher

**Port:** `:4010`  
**Source:** `apps/workers/dispatcher/`

The dispatcher is the CQRS webhook delivery worker. It listens to MongoDB change stream events from Kafka, resolves which clients are subscribed via CQRS configs stored in Redis, and delivers the payload to each client's registered webhook URL.

## Responsibilities

1. **Dispatch** — on every Kafka MongoDB change event, look up all `clients[]` on the document, fetch their `context/configs` CQRS entry from Redis, and emit a scoped payload to each configured webhook via Kafka (`DISPATCHER_TRANSFER_TOPIC`).
2. **Transfer** — consume the transfer topic and POST the payload to each client's webhook URL. If the webhook is unreachable, returns an error or does not answer within 10 seconds, stash the payload in PostgreSQL for retry. While a client's webhook is failing, its events go straight to the stash, so it does not hold up other clients.
3. **Retry** — a BullMQ queue (backed by Redis) holds delayed retry jobs. One job stands for everything that waits for one client on one topic. A background task (`AppTask.promoter`) finds the clients with stashes every second and, when their webhook accepts connections, brings their jobs forward — a job that has just failed no sooner than 10 seconds later. A run sends up to 500 stashes and gives up early after 20 refusals; a retried request may take the full `TIMEOUT`.
4. **Disable** — after `DISPATCHER_RETRY_TTL` without a successful delivery, the CQRS config in `context/configs` is automatically set to `INACTIVE`.

## Architecture

```mermaid
sequenceDiagram
    accTitle: Dispatcher webhook delivery
    accDescr: The dispatcher reads a change event from Kafka, fetches each client's CQRS config from Redis, emits the scoped payload and posts it to the webhook. On failure it stashes the payload in PostgreSQL and retries through a delayed BullMQ job.
    participant Kafka
    participant Dispatcher
    participant Redis
    participant Webhook
    participant PostgreSQL
    participant BullMQ

    Kafka->>Dispatcher: MongoSourcePayload (change event)
    Dispatcher->>Redis: get CQRS configs for each client[]
    Dispatcher->>Kafka: emit scoped payload (TRANSFER topic)
    Dispatcher->>Webhook: POST payload
    alt Webhook alive
        Webhook-->>Dispatcher: 2xx OK
        Dispatcher->>Redis: del retry TTL key
    else Webhook unreachable / error
        Dispatcher->>PostgreSQL: upsert Stash record
        Dispatcher->>BullMQ: add RETRY job (delayed)
    end
    BullMQ->>Dispatcher: retry job fires
    Dispatcher->>Webhook: POST payload (retry)
```

## Delivery Guarantees

- **At least once.** A webhook may receive the same event twice, for example when its answer was lost; make the handler idempotent.
- **In order per document.** A change never overtakes an earlier one of the same document. Changes of different documents may arrive in any order.
- **Latest state, not every step, after an outage.** A stash holds one row per document: a later change replaces the one that waits.
- **A refused event holds back no others.** Any answer outside `2xx` keeps the event stashed and it is sent again; the rest go on.
- **Nothing is sent to an `INACTIVE` config.** Changes made meanwhile are not kept, and one that waited from before may still arrive after it is active again. Read the current data once after reactivating a webhook.

## CQRS Config Registration

Clients register a webhook by creating a `context/configs` entry:

```typescript
await platform.context.configs.create({
  key: 'CQRS',                             // ConfigKey.CQRS
  eid: '<client_id>',                      // the OAuth client's MongoDB _id
  value: { webhook: 'https://your-app/cqrs' },
});
```

The dispatcher resolves these configs from Redis (populated by the [watcher](./watcher) worker).

## BullMQ Dashboard

The dispatcher exposes a BullMQ Board UI at `/bullmq` for inspecting queue state, delayed/failed jobs, and retry counts.

## Infrastructure Dependencies

| Dependency | Usage |
|---|---|
| Kafka | Consumes change events; produces transfer topic messages |
| Redis | CQRS config cache lookups; retry TTL state; BullMQ backend |
| MongoDB | Reads `context/configs` at startup via MongoHelper |
| PostgreSQL | Stores `Stash` records for failed webhook deliveries |

## Key Files

| File | Purpose |
|---|---|
| `app.service.ts` | `dispatch()`, `transfer()`, `disable()`, `stash()` |
| `app.processor.ts` | BullMQ `@Process()` handler — sends what waits for a client on a topic, or invokes `disable()` |
| `app.task.ts` | `@Timeout` `promoter()` — re-queues stashed jobs when webhook is alive |
| `app.controller.ts` | `/status`, `/metrics`, `/bullmq` |
| `entities/app.entity.ts` | `Stash` TypeORM entity (PostgreSQL) |
