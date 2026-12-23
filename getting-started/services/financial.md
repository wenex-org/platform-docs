---
title: "Financial Service: Accounts and Wallets"
description: "The Wenex financial service: accounts, currencies, invoices, saga-linked transactions and wallets, plus the shared Pay object."
---

# Financial

**Port:** REST `:3060` · gRPC `:5060`

Manages the full financial lifecycle: accounts group wallets, wallets hold balances, invoices represent obligations, and transactions record atomic monetary movements. All transactions are saga-linked.

## Collections

| Collection | Path | Purpose |
| --- | --- | --- |
| Accounts | `/financial/accounts` | Groups one or more wallets |
| Currencies | `/financial/currencies` | Fiat, virtual, and chain currency definitions |
| Invoices | `/financial/invoices` | Billing documents with payees, line items, and optional recurrence |
| Transactions | `/financial/transactions` | Atomic monetary movement records |
| Wallets | `/financial/wallets` | Balance-holding wallet tied to one account and currency |

## `financial/accounts`

Groups one or more wallets and defines ownership semantics.

### Required Create Fields

| Field | Required | Type | Description |
| --- | :---: | --- | --- |
| `type` | ✅ | `AccountType` | `CHECKING`, `SAVINGS`, `FIXED_DEPOSIT`, `MONEY_MARKET`, `JOINT`, `STUDENT`, `BUSINESS` |
| `ownership` | ✅ | `AccountOwnership` | `COMMON`, `PERSONAL`, `GOVERNMENT` |

### Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `members` | MongoId[] | User IDs with access |

## `financial/currencies`

Fiat, virtual, and blockchain-related currency metadata.

### Required Create Fields

| Field | Required | Type | Description |
| --- | :---: | --- | --- |
| `symbol` | ✅ | string | Display symbol |
| `type` | ✅ | `CurrencyType` | `REAL`, `VIRTUAL` |
| `precision` | ✅ | integer ≥ 0 | Decimal precision |

### Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `code` | string | Short code |
| `name` | string | Display name |
| `countries` | string[] | ISO 3166-1 Alpha-3 codes |
| `token` | string | Token identifier |
| `network` | string | Blockchain network |
| `contract` | string | Contract address |
| `category` | `CurrencyCategory` | `COIN`, `TOKEN` |
| `lib` | `CurrencyLib` | Integration library |
| `nodes` | string[] | RPC node URLs |
| `subunits` | `CurrencyUnit[]` | Nested unit definitions |

## `financial/invoices`

Represents a financial obligation with payees, optional payers, line items, and optional recurrence.

### Required Create Fields

| Field | Required | Type | Description |
| --- | :---: | --- | --- |
| `amount` | ✅ | number ≥ 0 | Total invoice amount |
| `payees` | ✅ | `Pay[]` | Non-empty recipient array |

### Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `type` | `InvoiceType` | `TRANSACTION`, `REPEATABLE`, `REPLICATION`, `SUBSCRIPTION` |
| `title` | string | Invoice title |
| `payers` | `Pay[]` | Payment source wallets |
| `currency` | MongoId | `financial/currencies` |
| `items` | `InvoiceItem[]` | Line items |
| `discount` | number | Discount amount |
| `expires_at` | date | Expiration time |
| `subscription` | cron string | Recurrence rule (for `SUBSCRIPTION` type) |

### Special Operation

| Operation | HTTP | Purpose |
| --- | --- | --- |
| `payment` | `GET /financial/invoices/:id/payment` | Convert invoice into a transaction flow |

> Invoice payment is a special operation, not a generic update. It requires the `payment:financial:invoices` scope.

### Population

| Path | Collection |
| --- | --- |
| `currency` | `financial/currencies` |
| `payees.wallet` | `financial/wallets` |
| `payers.wallet` | `financial/wallets` |

## `financial/transactions`

Atomic monetary movement. Every transaction is linked to a saga.

> **`create` (raw CRUD) vs `init` (platform REST) are different operations.** Use `init` for normal payment flows.

### `init` — Recommended for Payment Flows

```
POST /financial/transactions/init
```

| Field | Required | Type | Description |
| --- | :---: | --- | --- |
| `reason` | ✅ | `TransactionReason` | `SYNC`, `DEPOSIT`, `TRANSFER`, `WITHDRAW`, `PAYMENT` |
| `amount` | ✅ | number ≥ 0 | Amount |
| `saga` | — | MongoId | Ignored — always overwritten. To join an existing saga send its id in the `x-saga-session` header |
| `payers` | — | `Pay[]` | Source wallets |
| `payees` | — | `Pay[]` | Destination wallets |
| `invoice` | — | MongoId | Linked invoice |

Platform manages `state`, `failed_at`, `verified_at`, `canceled_at` — never set these manually during `init`.

How `init`, `verify` and the TTL fit together:

- **Saga binding** — `init` reads only the `x-saga-session` header. With it, the transaction joins that saga (which must be open) and inherits its `ttl`; without it, `init` starts a new saga (`ttl` from `x-saga-ttl`, 5 to 900 seconds, else 300). Either way it writes the saga id into `saga`, replacing any body value.
- **`init`** reserves the payers' money (`406` when a wallet cannot cover it beside its other pending payments; the debit in `verify` checks again), stores the transaction as `PENDING`, and schedules a rollback job to fire after the saga `ttl`.
- **`verify`** is what commits: it marks the transaction `VERIFIED`, executes the transfer, and cancels the rollback job. Without an `x-saga-session` header it then commits the transaction's saga; with one (which must equal the transaction's `saga`) the saga is left for its owner to commit. A failed transfer marks the transaction `FAILED` and aborts the saga. A `503` says that the commit was sent and its outcome is not known yet: read the transaction again before paying anew. A `CANCELLED` transaction is refused (start a new `init`), and one already `VERIFIED`, or being verified by another request, answers `409`: its money moves once.
- **TTL expiry cancels** — if neither `verify` nor `abort` runs before the `ttl` elapses, the rollback job marks the transaction `CANCELLED` and releases the reserved money. It touches only a `PENDING` transaction.

**In a saga of your own** (`x-saga-session` on `init`), the payment is one part of the saga and lands with the rest of it:

- The transaction is written inside the saga. Until the saga commits, only requests with the header find it, so `verify` and `abort` need the same header (`404` without it).
- `verify` moves the money inside the saga; `GET /essential/sagas/:id/commit` makes it final. Committing without `verify` moves nothing and leaves a `PENDING` transaction, which is canceled later.
- A `verify` that fails aborts the whole saga, the rows written elsewhere included, and leaves no `FAILED` transaction behind: the answer to `verify` is the record of it.
- The payers' money stays reserved until the payment is verified or aborted, or for the saga's whole `ttl` counted from `init`, also when the saga itself ended earlier. The cancel of an unverified payment comes at that same time.
- `verify` locks the wallets until the commit; another payment verified on one of them meanwhile becomes `FAILED` and needs a new `init`. Call it last, after the person has decided, wait for its answer, and commit right away. A commit sent before the answer is refused with `409` once the payment is being written, and before that stores the saga without the payment. If `verify` fails or never answers, abort the saga. `verify` is itself refused with a write conflict when a wallet has changed since the saga's first operation, whatever that was; start a new saga then.

### Special Operations

| Operation | HTTP | Purpose |
| --- | --- | --- |
| `abort` | `GET /financial/transactions/:id/abort` | Abort a pending/in-flight transaction; `409` once it is `VERIFIED`. In a saga of your own it cancels the payment only, and the saga goes on |
| `verify` | `GET /financial/transactions/:id/verify` | Verify a transaction |

### Population

| Path | Collection |
| --- | --- |
| `saga` | `essential/sagas` |
| `invoice` | `financial/invoices` |
| `payees.wallet` / `payers.wallet` | `financial/wallets` |

## `financial/wallets`

Digital wallet tied to one account and one currency.

### Required Create Fields

| Field | Required | Type | Description |
| --- | :---: | --- | --- |
| `account` | ✅ | MongoId | `financial/accounts` |
| `currency` | ✅ | MongoId | `financial/currencies` |
| `amount` | ✅ | number | Primary balance |

### Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `blocked` | number | Reserved / frozen balance |
| `internal` | number | Internal ledger balance |
| `external` | number | External ledger balance |
| `address` | string | Wallet address |
| `private` | string | Private key — write-only, never returned |

### Population

| Path | Collection |
| --- | --- |
| `account` | `financial/accounts` |
| `currency` | `financial/currencies` |

## `Pay` — Shared Nested Object

Used in both invoices and transactions for wallet payment entries.

| Field | Required | Type | Description |
| --- | :---: | --- | --- |
| `type` | ✅ | `PayType` | `AMOUNT`, `BLOCKED`, `INTERNAL`, `EXTERNAL` |
| `wallet` | ✅ | MongoId | Target wallet |
| `amount` | — | number | Fixed amount |
| `fraction` | — | number | Proportional fraction (0–1) |

Use either `amount` or `fraction` for a given entry — not both.
