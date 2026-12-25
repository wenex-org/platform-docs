---
title: "Upgrade 1.7.x to 1.8.x"
description: "Upgrade a Wenex Platform deployment from 1.7.x to 1.8.x: migrate Redis payment holds, deploy libs and services from one release, raise MongoDB's transaction lifetime for long sagas, verify, and roll back."
---

# Upgrade 1.7.x → 1.8.x

1.8 changes no MongoDB document, index or analyzer and no PostgreSQL table. Its one stored-format change is in Redis: a pending payment's hold moves to a per-payment hash, which `redis migrate` converts. What else changes is how the release is deployed and what a long-running saga needs from MongoDB. Follow the steps in order.

| Change | Since | Why it needs a step | Action |
| --- | --- | --- | --- |
| Payment holds move from `transaction:<wallet>:balance` (a JSON string) to `transaction:<wallet>:holds` (a hash, per payment and balance type) | 1.8.0 | 1.8 does not read the 1.7 hold, so a payment left `PENDING` across the switch loses its reservation and can be over-committed. | `redis migrate` (step 3), with `financial` stopped |
| `libs` and `apps/services` are pinned together | 1.8.0 | The saga and payment fixes are split across both. A service built from one release against the other's code answers differently about a saga or a payment that has ended. | deploy 1.8.x as one release |
| A saga may keep its MongoDB transaction open for its whole `ttl`, up to 900 s | 1.8.0 | MongoDB ends a transaction after 60 s by default, so a longer saga is lost however long its `ttl`. The 1.8 compose files raise the limit to 960 s; your own servers need the same. | `transactionLifetimeLimitSeconds: 960` |
| `essential` opens its gRPC port after it has joined the Kafka group, and aborts its open sagas on a normal stop | 1.8.0 | The new instance is reachable only once it can take sagas; a stop aborts the sagas its instance holds. | give it time to become ready; stop it with no saga open |

## Database Changes

| Store | What changes in 1.8 | What you run |
| --- | --- | --- |
| MongoDB | No collection, document shape or index change. Sagas, payments, wallets and audits keep their 1.7 shape. | Nothing; the `mongo migrate --dry-run` of step 1 must say `up-to-date` |
| Elasticsearch | No mapping or analyzer change. The watcher now writes an update as a full document, so an update to a document the index missed is indexed too. | Nothing; the elastic dry runs of step 1 must say `up-to-date` |
| PostgreSQL | No table, column or index change; existing audit rows and dispatcher stashes stay valid, and queued retry jobs keep their job ids. | Nothing |
| Redis — payment holds | `transaction:<wallet>:balance` (a JSON string of remaining balance per type) becomes `transaction:<wallet>:holds` (a hash, a field per pending payment and balance type). | `redis migrate --dry-run`, then `redis migrate` (step 3) |
| Redis — session index | `saga:index:<id>` is a new optional lookup. A session registered by 1.7 is still found by the registry scan, and removing it removes its index when one exists. | Nothing |
| Redis — other keys | `saga:units:*` is new and written only by 1.8 payments. Old `worker:cleaner:*` locks expire on their own (within an hour for the dispatcher stash locks, four hours for the essential stage locks). The old `worker:dispatcher:store` set is no longer read and has no expiry. Transfer locks keep their key and format. | Nothing required; after all dispatchers run 1.8, `npm run command -- redis flush -k 'worker:dispatcher:store'` removes the old set if you want |

::: info No MongoDB or Elasticsearch step
On a deployment already on 1.7.9, `mongo migrate --dry-run`, `elastic migrate --dry-run` and `elastic reindex --dry-run` all report `up-to-date`. If any reports anything else, the deployment has not finished [Upgrade 1.6.x → 1.7.x](./upgrade-1-6-to-1-7): finish that first.
:::

## Before You Start

- Plan a quiet window for `essential`. A normal stop aborts and unregisters the sagas that instance holds, waiting up to 15 s for a busy one: any operation inside such a saga, financial transactions among them, does not commit and its client gets `424`. Let open sagas commit or abort before stopping an instance.
- Raise MongoDB's transaction limit (step 2) before 1.8 starts a saga that outlives 60 s.
- Step 3 stops `financial` while the holds are migrated: payments cannot be created, verified, aborted or rolled back until 1.8 `financial` starts, so do it in the same quiet window.
- Decide what happens to payments that are `PENDING` when you switch `financial`: finish or abort them before the switch, or leave them and migrate their holds in step 3. A 1.7 hold in `transaction:<wallet>:balance` is not read by 1.8; the migration rebuilds a hold for each `PENDING` payment from its MongoDB document. Either way the old balance keys are left to expire on their own `ttl`.
- Run every command below from the **1.8.x release** with the deployment's environment (its `.env`). The 1.8.0 release carries `redis migrate`; earlier releases do not.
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

A `replace`, `reindex`, `conflict` or `FAIL` line means the 1.6 → 1.7 migration is unfinished; complete that guide before continuing. 1.8 itself adds no MongoDB or Elasticsearch migration; its only conversion is the Redis payment holds in step 3.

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

## 3. Migrate Redis Payment Holds

Stop the `financial` service, so no payment is created or released while the holds are converted:

```sh
docker compose stop financial
# Kubernetes:
kubectl scale deployment/<financial> --replicas=0
```

Plan first; `--dry-run` reads Redis and MongoDB and writes nothing:

```sh
npm run command -- redis migrate --dry-run
```

For every legacy `transaction:<wallet>:balance` key, the plan rebuilds a hold for each `PENDING` payment in `<prefix>-financial.transactions` from that payment's own `payers`. It never splits the legacy remaining balance: a 1.8 release deletes a hold by the payment id, so each field must belong to its payment. The legacy key's remaining life becomes the new field's expiry, and a field that already exists in `transaction:<wallet>:holds` is left as it is:

```text
transaction:<wallet>:balance (expires in 212s):
  hold <transaction id>:amount 30 -> transaction:<wallet>:holds, expires in 212s
transaction:<other wallet>:balance (expires in 60s):
  no pending payment holds this wallet; the legacy key is left to expire
```

A `skip` line names a balance type the legacy key never held, or a payment with nothing held. A malformed legacy key stops the command before it writes anything. Then run it for real:

```sh
npm run command -- redis migrate
```

The command writes each missing field with `HSETNX`, keeps the new hash alive at least as long as the legacy key (without shortening a longer expiry a 1.8 payment may already have set), and reads every field back before it reports `Redis migrated ;)`. It is safe to run again: a second run reports `already held` for every field and changes no hold (it may refresh the hash expiry by less than a second from TTL rounding). The legacy `transaction:<wallet>:balance` keys are not deleted, so a rollback to 1.7.9 still sees them until their `ttl`; once the upgrade is settled, `npm run command -- redis flush -k 'transaction:*:balance'` removes what has not expired.

## 4. Deploy 1.8.x as One Release

Deploy one 1.8.x release for everything: the gateway, the 14 services, the workers, and the `libs` they are built with. The two halves of the saga and payment fixes live in `libs` and `apps/services`: move both to the same tag or image, never one at 1.7.9 and the other at 1.8.0.

- **Docker** — replace every service and worker with the `wenex/platform:<1.8.x tag>` image; `latest` is not a release.
- **Source** — check out the 1.8.x tag and build, or update both `libs` and `apps/services` to that tag; do not pull only one.
- **Kubernetes** — roll every deployment to the release image in one change.

Keep `essential`'s lifecycle rules:

- It opens its HTTP and gRPC ports only after it has joined the Kafka consumer group (a join took up to 28 s here), so give a new instance time to become ready before the old one is retired. `ecosystem.config.js` sets `listen_timeout: 90_000` and `kill_timeout: 20_000`; carry at least those values into any supervisor or pod spec you wrote yourself.
- On a normal stop it aborts and unregisters the sagas it holds, waiting up to 15 s for a busy one. Do not send `SIGKILL` to skip that, and do not stop an instance while its sagas are open (see Before You Start).
- Compose now restarts `essential` when it crashes (`restart: on-failure`), so an instance that dies comes back instead of staying down.
- A service whose Kafka consumer dies on an error starts it again after 5 s; workers and services recover on their own.

## 5. Verify

- `transactionLifetimeLimitSeconds` reads `960` on every data-bearing member (step 2).
- The three dry runs from step 1 still report `up-to-date`.
- `npm run command -- redis migrate --dry-run` lists every pending payment as `already held` (or reports no legacy holds left); no line proposes a new `hold ... ->`.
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
| `redis migrate` stops on a malformed legacy key | Nothing written for that run | Fix or delete that legacy key by hand (it is a 1.7 hold, not yet a 1.8 one); no 1.8 hold was written from it |
| `redis migrate` fails halfway | Earlier holds are already written and verified; a rerun skips them | Run `redis migrate` again; it only adds missing fields |
| A payment was left `PENDING` and its hold was not migrated | The legacy key stays until its `ttl`; 1.8 does not count it | Run `redis migrate` (with `financial` stopped) or let the payment's rollback job cancel it and start a new payment |
| MongoDB cannot raise the limit | No document or index changed | Keep sagas shorter than MongoDB's limit; one left open past it loses its transaction |
| 1.7.9 and 1.8.0 builds ran side by side | No document or index changed; Redis holds are not shared across the two formats | Roll every service, worker and library to the same release; finish or cancel payments opened during the overlap |
| Deployment stopped halfway | No document or index changed | Finish rolling to 1.8.x, or roll every part back to 1.7.9; never leave `libs` and `apps/services` on different releases |
| `essential` stopped while sagas were open | Those sagas are aborted and their writes rolled back | Clients get `424` on commit or add and start a new saga; an unverified payment is canceled at its `ttl`. Nothing to repair by hand |
| A client got `409` or `424` | The saga or payment already ended or is busy | `424`: start a new saga; a payment `init` that joined it is gone with it. `409`: read the row; a `VERIFIED` payment moved its money once, and a commit waiting on `verify` retries after it answers |
| A client got `503` | The commit was sent and its outcome is not known | Read the transaction or saga again before retrying; do not pay anew |
| Roll back to 1.7.9 | No MongoDB or Elasticsearch schema, index or document changed; legacy Redis balance keys are kept until their `ttl` | Redeploy all of 1.7.9 (services, workers, libs). Leave MongoDB's higher limit or restore it; it is harmless to 1.7. Holds written by 1.8 (`transaction:<wallet>:holds`) are ignored by 1.7 and expire at their `ttl`; the legacy keys the migration did not delete still hold 1.7's reservations |

## What the Release Guarantees

- **MongoDB and Elasticsearch untouched** — nothing in 1.8 rewrites a collection, an index or a mapping; the data dry runs stay `up-to-date` and a rollback needs no restore.
- **Redis payment holds converted, not dropped** — `redis migrate` plans first, rebuilds every pending payment's hold from its own document, writes missing fields only (`HSETNX`), verifies them, and leaves the legacy keys to expire; a rerun changes no hold.
- **One release** — `libs` and `apps/services` ship from the same tag, so every service agrees on how a saga and a payment end.
- **A truthful ending** — an ended saga answers `424`, a conflict `409`, an unknown outcome `503`; money moves once.
- **A clean stop, a survivable crash** — a normal stop aborts and unregisters open sagas; a crashed `essential` or a dead Kafka consumer starts again on its own.
