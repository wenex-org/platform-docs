---
title: "Essential Service: Distributed Sagas"
description: "The Wenex essential service: distributed saga transactions across services, their per-step stages stored in MongoDB, and key saga behaviours."
---

# Essential

**Port:** REST `:3050` · gRPC `:5050`

Manages distributed saga transactions across multiple services. Sagas coordinate multi-step operations (e.g. a business creation that touches `logistic/locations`, `financial/accounts`, and `context/configs` atomically). Saga records and their per-step stages are stored in MongoDB.

## Collections

| Collection | Path | Purpose |
| --- | --- | --- |
| Sagas | `/essential/sagas` | Top-level orchestration record |
| Saga Stages | `/essential/saga-stages` | Per-step execution history |

## `essential/sagas`

Tracks the top-level orchestration unit for a long-running or distributed operation.

### Starting a Saga (Recommended)

Use the platform REST `start` endpoint — not the raw CRUD create:

```
POST /essential/sagas/start
{ "ttl": 900 }
```

The Platform manages `job`, `state`, and `session` automatically. This is the correct path for user-facing saga orchestration.

`ttl` is in seconds, from 5 to 900. The clock starts here, not at the last stage, and nothing extends it.

### Working Inside a Saga

Send the saga's id in the `x-saga-session` header with a create, read, update or delete of any service (not `cursor` reads, nor the `essential` collections themselves). The operation runs in the saga's one MongoDB transaction, so everything lands together at `commit` or not at all, also when a person takes minutes between two steps.

- **Until the commit, only requests with the header see what was written.** Without it the new rows answer `404`, and changed ones read as before.
- **The first writer of a row holds it until its saga ends.** Another saga that writes the row is refused at once with a write conflict (a `500` that names it) and is over: nothing it wrote is kept, its `commit` answers `424`, and it has to be started again. An ordinary write, without the header, waits: a row held for ten minutes keeps its other editors waiting for ten minutes. Leave the rows many people change (a shared wallet, a counter) to the last step, just before the commit.
- **Leave the saga's own row alone while it is open:** an update of `/essential/sagas/:id` meanwhile makes its commit fail.
- **A saga over a minute long needs MongoDB to allow it:** see [Transactions longer than a minute](../setup/configuration.md#transactions-longer-than-a-minute).

### Raw Create Fields (Advanced / Admin Use)

| Field | Required | Type | Description |
| --- | :---: | --- | --- |
| `ttl` | ✅ | number | Saga lifetime in seconds, 5 to 900 |
| `job` | ✅ | UUID | Saga job identifier — must be provided explicitly |
| `state` | ✅ | `SagaState` | `AWAITING`, `ABORTED`, `COMMITTED` |
| `session` | ✅ | hex string | Associated session identity |

### Special Operations (Platform REST only — no MCP equivalent)

| Operation | HTTP | Purpose |
| --- | --- | --- |
| `start` | `POST /essential/sagas/start` | Initiate a saga (preferred) |
| `add` | `POST /essential/sagas/add` | Append a stage to an in-flight saga; `424` once it has ended (committed, aborted or expired), `503` while an earlier operation on it has not answered |
| `abort` | `GET /essential/sagas/:id/abort` | Abort an in-flight saga; read `state` in the answer: it is `COMMITTED` when a commit took first, and `503` means that is not known yet |
| `commit` | `GET /essential/sagas/:id/commit` | Commit a completed saga; `409` while a payment in it is half written (ask again when its `verify` has answered; if that failed, abort), `424` once it has been aborted or has expired, `503` while it is not known whether the commit took |

## `essential/saga-stages`

Records one step within a saga, including what was attempted and what came back.

> `essential/saga-stages` is callable via the MCP shared CRUD tools, as well as over platform REST.

### Required Create Fields

| Field | Required | Type | Description |
| --- | :---: | --- | --- |
| `saga` | ✅ | MongoId | Parent saga ID |
| `bucket` | ✅ | `Collection` enum | Target collection for this stage |
| `action` | ✅ | `SagaStageAction` | `COUNT_DOCUMENTS`, `INSERT_MANY`, `FIND_ONE`, `FIND`, `FIND_ONE_AND_UPDATE`, `FIND_ONE_AND_DELETE`, `UPDATE_MANY` |
| `req` | ✅ | object | Captured request payload |

### Population

`essential/saga-stages` supports `saga` → `EssentialSaga` plus common population.

## Key Behaviors

- Sagas are typically backend-driven. Client code starts them with `start`, records work with `add`, and ends them with `commit` or `abort`.
- If a saga's TTL expires before it is committed, the essential service's own `SagasProcessor` (BullMQ) triggers compensation (rollback) of all recorded stages.
- The primary cross-service consumer is `financial/transactions` — every transaction is saga-linked.
