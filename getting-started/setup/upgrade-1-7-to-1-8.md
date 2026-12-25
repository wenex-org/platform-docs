---
title: "Upgrade 1.7.x to 1.8.x"
description: "Upgrade a Wenex Platform deployment from 1.7.x to 1.8.x without touching data: deploy libs and services from one release, raise MongoDB's transaction lifetime for long sagas, verify, and roll back."
---

# Upgrade 1.7.x → 1.8.x

1.8 changes no stored data, no index and no analyzer: a 1.7.x deployment needs no migrate or reindex step. What it changes is how the release is deployed and what a long-running saga needs from MongoDB. Follow the steps in order.

| Change | Since | Why it needs a step | Action |
| --- | --- | --- | --- |
| `libs` and `apps/services` are pinned together | 1.8.0 | The saga and payment fixes are split across both. A service built from one release against the other's code answers differently about a saga or a payment that has ended. | deploy 1.8.x as one release |
| A saga may keep its MongoDB transaction open for its whole `ttl`, up to 900 s | 1.8.0 | MongoDB ends a transaction after 60 s by default, so a longer saga is lost however long its `ttl`. The 1.8 compose files raise the limit to 960 s; your own servers need the same. | `transactionLifetimeLimitSeconds: 960` |
| `essential` opens its gRPC port after it has joined the Kafka group, and aborts its open sagas on a normal stop | 1.8.0 | The new instance is reachable only once it can take sagas; a stop aborts the sagas its instance holds. | give it time to become ready; stop it with no saga open |

::: info No data step
Nothing in 1.8 changes a collection, an index or a mapping. On a deployment already on 1.7.9, `mongo migrate --dry-run`, `elastic migrate --dry-run` and `elastic reindex --dry-run` all report `up-to-date`. If any reports anything else, the deployment has not finished [Upgrade 1.6.x → 1.7.x](./upgrade-1-6-to-1-7): finish that first.
:::

## Before You Start

- Plan a quiet window for `essential`. A normal stop aborts and unregisters the sagas that instance holds, waiting up to 15 s for a busy one: any operation inside such a saga, financial transactions among them, does not commit and its client gets `424`. Let open sagas commit or abort before stopping an instance.
- Raise MongoDB's transaction limit (step 2) before 1.8 starts a saga that outlives 60 s.
- Finish or abort pending payments before you switch the financial service. 1.8 stores a payment's hold in a new Redis key (`transaction:<wallet>:holds`, one field per payment and balance type). A hold written by a 1.7 financial service lives in `transaction:<wallet>:balance`, is not counted by 1.8, and expires on its own `ttl`.
- Run every command below from the **1.8.x release** (or 1.7.9, which has the same `command` tasks) with the deployment's environment (its `.env`).
  - **From source** — check out the release, then in the platform directory: `npm run command -- <command>`.
  - **Docker** — name the release image explicitly, with the settings the compose services use: `docker run --rm --network host --env-file .env wenex/platform:<1.8.x tag> npm run command -- <command>`. `docker compose run` would use whatever `wenex/platform:latest` is.
  - **Kubernetes** — run the command in a one-off pod or Job from the 1.8.x image, with the environment the platform pods use.

## 1. Check the Data Is on the 1.7 Schema

Three dry runs report what each migration command would do and change nothing:

```sh
npm run command -- mongo migrate --dry-run
npm run command -- elastic migrate --dry-run
npm run command -- elastic reindex --dry-run
```

Every verdict must be `up-to-date`:

```text
<prefix>-essential.sagas session_1: up-to-date, session_1 already migrated
<prefix>-conjoint-messages (alias <prefix>-conjoint-messages-20261005155844): up-to-date
<prefix>-content-posts (alias <prefix>-content-posts-20261005155845): up-to-date
<prefix>-career-products (alias <prefix>-career-products-20261005155847): up-to-date
```

A `replace`, `reindex`, `conflict` or `FAIL` line means the 1.6 → 1.7 migration is unfinished; complete that guide before continuing. 1.8 itself adds no migration.

## 2. Raise MongoDB's Transaction Limit

1.8 lets a saga stay open for its whole `ttl` (5 to 900 s) inside one MongoDB transaction, and lets a payment join that saga. MongoDB ends a transaction after 60 s by default, so set the limit on **every data-bearing replica-set member**, in the server's own configuration so that it outlives a restart:

```yaml
setParameter:
  transactionLifetimeLimitSeconds: 960
```

On a running server, until its next restart:

```sh
mongosh --uri "<mongo-uri>" --eval 'db.adminCommand({ setParameter: 1, transactionLifetimeLimitSeconds: 960 })'
```

Check the value back on every member; it must answer `transactionLifetimeLimitSeconds: 960`:

```sh
mongosh --uri "<mongo-uri>" --eval 'db.adminCommand({ getParameter: 1, transactionLifetimeLimitSeconds: 1 })'
```

The compose files do this at every `up`, in the one-shot `mongodb-options` service; after restarting MongoDB alone, run `docker compose up -d mongodb-options`. That one-shot exists only in the compose stack (`docker/docker-compose.mg.yml` and `docker-compose.yml`); Kubernetes and other self-hosted deployments must set it themselves: see [Transactions longer than a minute](./configuration#transactions-longer-than-a-minute).

### Kubernetes with Percona Helm Charts

If MongoDB runs on Kubernetes from the Percona Operator for MongoDB, installed with the `percona/psmdb-db` Helm chart, there is no `mongodb-options` one-shot to run. Put the same setting in the chart's values, in the `configuration` block of every replica set that holds data. The chart renders that block into the `PerconaServerMongoDB` resource, and the operator writes it into each member's `mongod.conf`, so it survives every restart and pod reschedule:

```yaml
# my-values.yaml, passed to percona/psmdb-db
replsets:
  rs0: # your replica set name; MONGO_HOST points at this set
    configuration: |
      setParameter:
        transactionLifetimeLimitSeconds: 960
```

Apply it with the values file you already installed the release with (Helm keeps a chart release tied to its values; avoid `--reuse-values` on the upgrade):

```sh
helm upgrade <release> percona/psmdb-db --namespace <namespace> -f my-values.yaml
```

If the `PerconaServerMongoDB` resource is managed outside Helm (for example by Argo CD), add the same block under `spec.replsets[].configuration` on the resource instead; do not edit the pods' `mongod.conf` or call `setParameter` in a one-off pod, because both are lost when a member restarts. If your chart enables sharding, set the same block under `sharding.configrs.configuration` in the chart values as well; the chart renders it as `spec.sharding.configsvrReplSet.configuration` on the resource, and each shard replica set takes it under its own `configuration`.

Let the operator finish rolling the replica set, then read the value back on **every** member with the `getParameter` check above before you start 1.8. Do not set it only at runtime: the operator reconciles the members from the resource, and a replaced pod falls back to the chart's `mongod.conf`.

::: warning The price of a long transaction
When an `essential` instance is killed without warning, the rows its open sagas had written stay locked for up to 16 minutes instead of one. A normal stop releases them at once.
:::

## 3. Deploy 1.8.x as One Release

Deploy one 1.8.x release for everything: the gateway, the 14 services, the workers, and the `libs` they are built with. The two halves of the saga and payment fixes live in `libs` and `apps/services`: move both to the same tag or image, never one at 1.7.9 and the other at 1.8.0.

- **Docker** — replace every service and worker with the `wenex/platform:<1.8.x tag>` image; `latest` is not a release.
- **Source** — check out the 1.8.x tag and build, or update both `libs` and `apps/services` to that tag; do not pull only one.
- **Kubernetes** — roll every deployment to the release image in one change.

Keep `essential`'s lifecycle rules:

- It opens its HTTP and gRPC ports only after it has joined the Kafka consumer group (a join took up to 28 s here), so give a new instance time to become ready before the old one is retired. `ecosystem.config.js` sets `listen_timeout: 90_000` and `kill_timeout: 20_000`; carry at least those values into any supervisor or pod spec you wrote yourself.
- On a normal stop it aborts and unregisters the sagas it holds, waiting up to 15 s for a busy one. Do not send `SIGKILL` to skip that, and do not stop an instance while its sagas are open (see Before You Start).
- Compose now restarts `essential` when it crashes (`restart: on-failure`), so an instance that dies comes back instead of staying down.
- A service whose Kafka consumer dies on an error starts it again after 5 s; workers and services recover on their own.

## 4. Verify

- `transactionLifetimeLimitSeconds` reads `960` on every data-bearing member (step 2).
- The three dry runs from step 1 still report `up-to-date`.
- A saga starts and aborts cleanly. `POST /essential/sagas/start` answers with an `id`:

  ```sh
  curl -X POST "$API/essential/sagas/start" -H 'Content-Type: application/json' -d '{"ttl": 300}'
  ```

  and `GET /essential/sagas/<id>/abort` answers with its `state` as `ABORTED`:

  ```sh
  curl "$API/essential/sagas/<id>/abort"
  ```

- A single-row update, delete or destroy that names no row answers `404` on every collection; on 1.7.x it answered an empty `200`.
- Run one payment inside a saga end to end: `init` with `x-saga-session`, `verify` with the same header, then commit the saga. The transaction is `VERIFIED` and its money moved once.

## What Changes for Clients

No endpoint or field is renamed. These answers change; review the handlers that treat a non-2xx as a hard failure:

| Request | 1.7.x | 1.8.x |
| --- | --- | --- |
| a single-row update, delete or destroy matching no row | empty `200` | `404` on every collection |
| `GET /essential/sagas/:id/commit` on an aborted or expired saga | `200` with the aborted row | `424` |
| commit while a payment in the saga is half written | stored the half-written state | `409` — wait for its `verify`, then commit or abort |
| `POST /essential/sagas/add` once the saga has ended | written outside the transaction | `424`; `503` while an earlier operation on it has not answered |
| `verify`, `commit` or `abort` whose commit outcome is not known | answered as failed or committed | `503` — read the row again before retrying |
| `GET /financial/transactions/:id/verify` on a `VERIFIED` transaction, or one another request is verifying | could move money again | `409`; the money moves once |
| `GET /financial/transactions/:id/abort` after the money moved | could abort a verified payment | `409` |
| shared-file download with a `token` containing a Redis wildcard (`*`) | could match another link | refused (`400`, `invalid token`) |

In a saga of your own, a payment whose `init` carried `x-saga-session` now lands or vanishes with that saga: `verify` moves the money inside the saga's transaction, and the saga's `commit` makes it final. A `409` or `424` means the saga or payment has ended or is busy; start a new one (or, for a commit waiting on `verify`, retry once `verify` answers). A `503` means the outcome is not known yet: read the saga or transaction again before paying anew.

## Recovery

| Situation | State | What to do |
| --- | --- | --- |
| A dry run reports anything but `up-to-date` | Nothing changed | Finish the [1.6 → 1.7 upgrade](./upgrade-1-6-to-1-7) first |
| MongoDB cannot raise the limit | No document or index changed | Keep sagas shorter than MongoDB's limit; one left open past it loses its transaction |
| 1.7.9 and 1.8.0 builds ran side by side | No document or index changed; Redis holds are not shared across the two formats | Roll every service, worker and library to the same release; finish or cancel payments opened during the overlap |
| Deployment stopped halfway | No document or index changed | Finish rolling to 1.8.x, or roll every part back to 1.7.9; never leave `libs` and `apps/services` on different releases |
| `essential` stopped while sagas were open | Those sagas are aborted and their writes rolled back | Clients get `424` on commit or add and start a new saga; an unverified payment is canceled at its `ttl`. Nothing to repair by hand |
| A client got `409` or `424` | The saga or payment already ended or is busy | `424`: start a new saga; a payment `init` that joined it is gone with it. `409`: read the row; a `VERIFIED` payment moved its money once, and a commit waiting on `verify` retries after it answers |
| A client got `503` | The commit was sent and its outcome is not known | Read the transaction or saga again before retrying; do not pay anew |
| Roll back to 1.7.9 | No schema, index or document changed | Redeploy all of 1.7.9 (services, workers, libs). Leave MongoDB's higher limit or restore it; it is harmless to 1.7. Holds written by 1.8 are ignored by 1.7 and expire at their `ttl` |

## What the Release Guarantees

- **No data migration** — nothing in 1.8 rewrites a collection, an index or a mapping; the dry runs stay `up-to-date` and a rollback needs no restore.
- **One release** — `libs` and `apps/services` ship from the same tag, so every service agrees on how a saga and a payment end.
- **A truthful ending** — an ended saga answers `424`, a conflict `409`, an unknown outcome `503`; money moves once.
- **A clean stop, a survivable crash** — a normal stop aborts and unregisters open sagas; a crashed `essential` or a dead Kafka consumer starts again on its own.
