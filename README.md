# Billing Engine: Design

Usage metering and billing backend for a SaaS AI app. Stack: Python, FastAPI, PostgreSQL (Docker), Alembic migrations with raw SQL, Stripe test mode. Built for the FlyRank Backend capstone.

## 1. Problem

AITech runs an AI app with Free and Pro plans. Its customers, Acme Corp and Globex Ltd, each use the app as a tenant. A typical service without the right protections has four failures. Each one is written as a sentence, then split into the five parts (Who, Trigger, Cause, Harm, Proof).

**1. Retry double charge.** When Acme's request succeeds but the response is lost and Acme retries, a service without idempotency records the retry as a new request, so Acme is billed twice for one action.
- Who: Acme (customer). Trigger: the response is lost, so Acme retries. Cause: the retry is recorded as a new request. Harm: Acme pays twice. Proof (example): 2,500 tokens used, 5,000 billed.

**2. Usage past the quota.** When Globex (Free plan) sends call number 1,001, a service without a quota check records the call, so AITech pays the model provider for it and earns $0.
- Who: AITech (owner). Trigger: Globex sends call 1,001 on the Free plan. Cause: no quota check. Harm: AITech pays the provider and earns nothing for the call. Proof: the Free limit is 1,000 calls.

**3. Forged webhook.** When someone sends a fake `checkout.session.completed` for Globex, a service without signature verification trusts it and sets Globex to Pro, so Globex gets Pro limits for $0 and AITech pays the model provider for the extra usage and earns $0 for it.
- Who: AITech (owner). Trigger: a fake `checkout.session.completed` arrives. Cause: the signature is not verified. Harm: Globex has Pro limits without paying. Proof: Globex paid $0.

**4. Wrong token pricing.** This failure has no customer action as its trigger. The trigger is the moment the monthly cost is calculated, and the victims depend on which way the mistake goes, so it is written as two sentences.
- When the cost of Acme's or Globex's month is calculated and the calculator prices cached input at the fresh rate ($2.00 instead of $0.50 per 1M tokens), Acme and Globex are billed more than the pinned price list. Proof (from the pinned prices): 400,000 cached tokens cost 800,000 micro-dollars instead of 200,000.
- When the cost is calculated and the calculator prices reasoning tokens at $0 instead of $8.00 per 1M, AITech pays the model provider for those tokens and earns nothing for them. Proof (from the pinned prices): 30,000 reasoning tokens cost 0 micro-dollars instead of 240,000.

The proof for failure 1 is an example, not a measured result. Real numbers go into `EVIDENCE.md` once the tests run.

## 2. Data model

Tenant data is isolated: every query filters on the tenant id, and the tenant comes from the caller's API key, never from the request body.

| Table | One row is one... | Owned by | Unique by |
|---|---|---|---|
| `tenants` | customer organization | itself | `id`; `api_key_hash` |
| `plans` | plan (Free, Pro) with its limits | none | `name` |
| `subscriptions` | tenant's current subscription (plan + status) | one tenant | one per tenant |
| `usage_events` | billable action by one tenant | one tenant | `(tenant_id, idempotency_key)` |
| `processed_events` | Stripe event already handled | none | `stripe_event_id` |

Draft columns (money and token counts are `BIGINT`, timestamps are UTC):
- `plans`: `name`, `api_call_limit`, `token_limit`. Free is 1,000 calls and 100,000 tokens per month. Pro limits are set in the README.
- `subscriptions`: `tenant_id`, `plan_id`, `status`, `stripe_subscription_id`.
- `usage_events`: `tenant_id`, `idempotency_key`, `call_count`, `fresh_input_tokens`, `cached_input_tokens`, `output_tokens`, `reasoning_tokens`, `created_at`. Each count has `CHECK (value >= 0)`.
- `processed_events`: `stripe_event_id`, `event_type`, `processed_at`.

Relationships: one tenant has one subscription and many usage events; one plan has many subscriptions.

Constraints and indexes:
- `usage_events`: `UNIQUE (tenant_id, idempotency_key)`, because a retry must not create a second event.
- `processed_events`: `UNIQUE (stripe_event_id)`, because Stripe can send the same event twice.
- `usage_events`: `INDEX (tenant_id, created_at)`, for the monthly rollup of one tenant.

Money rules:
- Prices are pinned in config as integer micro-dollars: call 1,000; fresh input 2,000,000; cached input 500,000; output 8,000,000; reasoning 8,000,000 (the last four per 1M tokens). Reasoning is billed as output.
- The monthly cost is never stored. `GET /usage` sums each category in SQL, then divides once with `//`.
- The token quota counts all four categories. A request that does not fit is rejected whole.

## 3. API surface

| Endpoint | Caller | What it does | Status codes |
|---|---|---|---|
| `POST /generate` | Customer (API key) | Records one billable action | 201 new, 200 replay, 401 no valid key, 422 invalid input or same key with different content, 429 Free tenant over quota, 402 Pro tenant with `past_due` |
| `GET /usage` | Customer (API key) | Returns `{ used, limit, cost }` for the month | 200, 401, 403 |
| `POST /checkout` | Customer (API key) | Creates a Stripe Checkout session, returns its URL | 200, 401, 422 |
| `POST /webhooks/stripe` | Stripe | Verifies signature, ignores replays, updates plan and status | 400 bad signature, 200 processed or replay |

Every blocked request returns a message that says why (used, limit, requested).

## 4. Layers and guarantees

```
routes/        read the API key, validate input, return the status code
services/      business rules; owns the database transaction
repositories/  SQL only; every function takes tenant_id
integrations/  Stripe client (sessions, webhook signature check)
jobs/          scheduled reconciliation job
migrations/    Alembic, raw SQL (tables, constraints, indexes)
```

| Guarantee | Where it lives |
|---|---|
| Consistency (UNIQUE, CHECK, foreign keys) | `migrations/` |
| Atomicity (all or nothing) | `services/`, one transaction per request |
| Isolation between requests (quota race) | `repositories/`, row lock on the tenant row inside that transaction |
| Tenant isolation (no data leaks) | every query in `repositories/`; tenant comes from the key in `routes/` |

Two transactions, both opened in the service:
- `POST /generate`: lock the tenant row, look up the key, compare the saved fields, sum this month's usage, check quota, insert the event. The `UNIQUE` rule is the backstop if two same-key requests arrive together.
- Webhook: verify the signature first. Then, in one transaction, insert `stripe_event_id` into `processed_events` and update plan and status. A duplicate id means a replay: stop and return 200.

Background job: a scheduled reconciliation job compares each tenant's plan and status with Stripe's view and fixes or logs any mismatch (a missed webhook). On failure it retries, then writes a failure alert to the log.

Secrets (Stripe key, `whsec_` secret) live in `.env`, which is git-ignored. `.env.example` has placeholders.

## 5. Non-goal

**Invoices.** The engine shows usage and cost through `GET /usage`. It does not create monthly invoices. Including them would need a statements table, a monthly bill with a line per usage type, and one rounding rule so each invoice matches `GET /usage`.