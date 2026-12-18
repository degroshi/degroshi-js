# Changelog

Versions follow semver; the major version follows the API's (v1). The API part of each entry comes from comparing the
public spec with the last release (oasdiff); the SDK part lists SDK-only changes.

## 1.0.0-beta.26 (2026-12-18)

### API

- A source’s `created_by` (`SourceResponse`, on `GET` and `POST /v1/sources` and `GET` and `PATCH /v1/sources/{id}`)
  and an account’s `user_id` (`AccountResponse` on `GET /v1/accounts/{id}`, `AccountListResponse` on
  `GET /v1/accounts`, `AccountWithConvertedBalance` in `by_account` of `GET /v1/accounts/net-worth`) are now typed
  `string | null` and optional. The API still sends the key every time; it is `null` only for an OAuth app reading
  another member’s source or account. 1.0.0-beta.25 and earlier type them as `string` and pass `null` through as it
  is.
- `EndpointApp` adds `suspended` (a boolean, always sent): the OAuth app behind the endpoint is suspended, so the
  endpoint gets nothing until that’s lifted, and events in between are skipped.
- Descriptions only: `shared_with` and `provider_data` say they are never sent to an OAuth app, and `GrantInfo.people`,
  `Event.data` and a transaction’s `created_by` and `spent_by` say what an OAuth app reads instead.

## 1.0.0-beta.25 (2026-12-11)

### API

- Webhook endpoints (`EndpointResponse`, on `GET /v1/webhooks`, `POST /v1/webhooks` in `endpoint`, `GET` and
  `PATCH /v1/webhooks/{id}` and the pause and resume responses) add optional, nullable `app` (`EndpointApp`:
  `client_id` and `name`), the OAuth app that made the endpoint; it is absent for the person’s own endpoints.
- `disabled_reason` has a new value, `grant_revoked`: an app’s endpoint stopped because the app’s access was revoked,
  moved to another space or narrowed. 1.0.0-beta.24 and earlier don’t list it in their types and return it as a
  plain string.
- `PATCH /v1/webhooks/{id}` and `POST /v1/webhooks/{id}/resume` document a `409` answer: `WHK_015` when the app that
  made the endpoint no longer has access to its space or data, `WHK_016` when a change would widen an app’s endpoint
  (it can only be narrowed: fewer spaces or event types, the same URL).
- `x-error-codes` adds `WHK_015` and `WHK_016` (409), `AUTH_070` (403) and `SYS_016` (503: a token’s access can’t be
  checked right now, retry later).

## 1.0.0-beta.24 (2026-12-07)

### API

- `GET /v1/budgets/{id}` adds `health`, where `total_spent` stands against `total_budget`: `ok`, `almost` from 80% (the
  budget alert’s threshold) or `over` past the total; with no total any spending is `over`. It also adds `left` (what is
  still under `total_budget`) and `over` (how far spending went past it) at the currency’s places, and `display` adds
  `left` and `over` in the display currency. `left` and `over` are 0 or more, and never both above 0. All of them are
  optional and nullable.
- Webhook events (`WebhookEvent` and every event type): `source` has a new value, `ai_client`, for a write an AI client
  connected over MCP made, also when the person approved it later. Such writes used to arrive as `app`. The field is
  still a string, and its description now names the new value.

## 1.0.0-beta.23 (2026-12-07)

### API

- `GET /v1/budgets/{id}` sends how much is spent as figures. The budget adds `percent`, how much of `total_budget` was
  spent as a whole percent rounded half up (60 for 7 200 of 12 000, over 100 past it, 0 without a total). Each limit in
  `allocations` adds its own `percent` of `amount`, `left` (what is still under `amount`) and `over` (how far spending
  went past it) at the currency’s places, and its `display` adds `left` and `over` in the display currency. `left` and
  `over` are 0 or more, and never both above 0. All of them are optional and nullable.
- `GET /v1/recurring-transactions/occurrences` takes an optional `currency` query parameter, a currency code such as
  `UAH`: `totals` and each occurrence’s `display` come in that currency, ahead of the `X-Display-Currency` header. A
  value that isn’t a currency code answers 400.

## 1.0.0-beta.22 (2026-12-07)

### API

- `GET /v1/budgets/{id}` says where today, in your time zone, stands in the budget’s period: `phase` (`upcoming`,
  `running` or `ended`; a period asked for with a past `as_of` has ended), `day` (how many of the period’s days have
  started, today included), `days` (the period’s length in days), `days_left` (the days still to come, today included; 0
  once the period has ended) and `even_pace` (the share of the period passed, 0 to 1, rounded to 4 places; null outside
  a running period). It also adds `daily_allowance`, what can still go out each day left without breaking
  `total_budget`, at the currency’s places (2, or 8 for BTC and ETH; 0 once the budget is spent or the period has
  ended): for the budget, in `display.daily_allowance` in the display currency, and for each limit in `allocations` with
  its own `display.daily_allowance`. All of them are optional and nullable.
- `GET /v1/accounts`, `GET /v1/accounts/{id}` and the accounts in `GET /v1/accounts/net-worth`: the description of
  `connection.provider` (`AccountConnection`) no longer lists `saltedge`, as Salt Edge is gone and no account has that
  value. The field, its format and the other sources are unchanged.

## 1.0.0-beta.21 (2026-12-04)

### API

- Transactions in every response that carries them (`GET /v1/transactions`, `POST /v1/transactions`,
  `GET /v1/transactions/{id}`, `PATCH /v1/transactions/{id}`) and in the `transaction.created` and `transaction.updated`
  webhooks: each leg in `linked_activity.legs`, the fee in `linked_activity.fee` and the `portfolio_transfer` of a row
  of kind `portfolio_transfer` add `quantity_decimals`, how many decimals `quantity` shows, from 0 to 18: the asset's
  own when the source gives them (18 for ETH, 6 for USDC), else every digit of the exact value. Show `quantity` with at
  most that many decimals, without trailing zeros.

## 1.0.0-beta.20 (2026-12-04)

### API

- `GET /v1/accounts`, `GET /v1/accounts/{id}` and the accounts in `GET /v1/accounts/net-worth` send an account's terms
  as figures, in `current_balance`'s currency and rounded once. With `goal_amount`, a savings account adds
  `progress_percent` (the whole percent saved, rounded down, at most 100) and `goal_left` (what is still missing, 0 once
  reached), and with `goal_date` also `monthly_pace` (`goal_left` over the months to that date, the current month
  counting as one; absent once reached or past the date). A credit card or credit line adds `debt` (the balance below
  zero as a positive amount, 0 with own funds) and `minimum_due` (`minimum_payment_percent` of the debt, at least
  `minimum_payment_amount` and at most the debt; absent without either term or without a debt). With `term_end_date`, an
  account adds `months_left`: the whole months from today, in your time zone, to that date (12 March to 11 April is 0,
  to 12 April is 1; 0 once it's reached).
- `GET /v1/accounts/net-worth` adds `account_count`, how many accounts net worth counts (the rows of `by_account`). With
  `board=true`, `board` adds `assets`, the accounts with money on them as the overview shows them: `parts`, the open
  accounts net worth counts above zero, the largest first (all of them up to six, else the five largest), each with
  `account_id`, `amount` (what it counts for in `base_currency`, a shared account's part), `share_percent` (a whole
  percent of `total_assets`), `own_amount` and `own_currency`; `other`, the rest folded together, with `amount`,
  `share_percent` and `count` (null with six or fewer); `account_count` (the accounts with money on them, the folded
  ones included), `excluded_count` (open accounts left out of net worth) and `is_partial` (an account without a rate is
  left out of the rows).
- `GET /v1/analytics/net-worth` with `account_ids` naming one credit card or credit line gives each point
  `credit_available` (the limit plus the balance, never below 0) and `credit_debt` (the credit used: the balance below
  zero as a positive amount), rounded once. Other series don't send them.

## 1.0.0-beta.19 (2026-12-03)

### API

- `GET /v1/accounts`, `GET /v1/accounts/{id}` and the accounts in `GET /v1/accounts/net-worth` send `credit` for a
  credit card or credit line with a limit above zero: how much of the limit is used, in the account's own currency. It
  holds `debt` (the credit used: the balance below zero, else 0), `available` (the limit plus the balance, below zero
  past the limit), `limit`, `used_percent` (the debt as a percent of the limit, two places, at most 100) and
  `over_limit` (how far the debt is past the limit, sent only then). A shared account adds `share_percent`: its
  `share_amount` as a whole percent of `current_balance`, sent with `share_amount` while the balance is above zero.
- `GET /v1/accounts/net-worth`: each account in `by_account` adds `asset_share_percent`, its counted amount as a percent
  of `total_assets` (one place; sent when it has a rate and counts above zero). An optional `board=true` query parameter
  adds `board`, the accounts page laid out with its totals, every amount in `base_currency`. `sections` (`debit`,
  `credit`, `savings`, `ewallet`, `investment`, `accounts`, `loans`, in the page's order) list their entries (an account
  or a folder) with `total` (what net worth counts in the section), `is_partial` (an account without a rate is left out)
  and `is_approximate` (an account in another currency was converted). `folders` (one bank's or site's accounts, and
  your own folders) carry `total` (what net worth counts), `own_balance` (the positive balances it counts),
  `balance_total` (every balance with its sign) and their credit accounts' `debt`, `available` and `limit`. `credit`
  sums up the credit: the cards and lines net worth counts, the most used first, their `debt`, `limit`, `available` and
  a whole `used_percent`, beside `other_debt` (debts by nature, such as a loan or a mortgage), `overdrawn` (an everyday
  account below zero) and `lent` (what you're owed on loans you gave).
- `GET /v1/analytics/net-worth` adds `range_change`: the last point against the first, as `amount` and `percent` (of the
  first point's size, one place; absent when the first point is zero). It's absent without points.
- `GET /v1/analytics/summary` adds `savings_rate_percent`: `net_savings` as a percent of `total_income` (one place, "0"
  without income). `GET /v1/analytics/cashflow` adds `total_net` (`total_income` less `total_expenses`) and each point's
  `savings_rate_percent`, its net as a percent of its income.
- `GET /v1/analytics/categories` adds `expense_side` and `income_side`, each side's header: `amount` (the rows' money),
  `rows` (how many rows have money on that side) and `count` (their operations). Each category adds
  `own_percentage_of_parent_income` and `own_percentage_of_parent_expenses` (the share of its figure booked to the
  category itself, 100 without subcategories), and `uncategorized` adds `percentage_of_income` and
  `percentage_of_expenses` (its share of `total_income` and `total_expenses`). With `top`, `rest_income` and
  `rest_expenses` hold everything past the `top` largest rows, where the spending without a category counts as one row,
  and `rest_percentage_of_income` and `rest_percentage_of_expenses` their share of the totals.
- Every percentage in `GET /v1/analytics/categories` and `GET /v1/analytics/spending` now comes to one decimal place,
  rounded once from the exact share; before, it wasn't rounded. `change_24h.percent` in `GET /v1/accounts/net-worth` now
  has one decimal place instead of two.

## 1.0.0-beta.18 (2026-12-03)

### API

- `GET /v1/analytics/categories` sends each category's shares ready to show: `own_income` and `own_expenses`
  (what is booked to the category itself, beside its children), `percentage_of_categories_income` and
  `percentage_of_categories_expenses` (its share of every category's figure) and `percentage_of_parent_income` and
  `percentage_of_parent_expenses` (a subcategory's share of its parent, 0 for a top-level category). The response
  adds `categories_income` and `categories_expenses`: the period's totals less the operations without a category.
- `GET /v1/analytics/categories` takes an optional `top` query parameter (1 to 50). With it, `others_income` and
  `others_expenses` carry the top-level categories past the `top` largest, and
  `others_percentage_of_categories_income` and `others_percentage_of_categories_expenses` their shares. Without `top`
  they are omitted.

## 1.0.0-beta.17 (2026-11-30)

### API

- A refund linked to the purchase it gives back names that purchase: `refund_of_id` on `GET /v1/transactions`,
  `GET` and `PATCH /v1/transactions/{id}`, `POST /v1/transactions`, and the `transaction.created` and
  `transaction.updated` webhooks. It is omitted when there is no link.
- A webhook endpoint whose signing secret was found in public code gets a new secret by itself and says so:
  `secret_leak` (`at`, and the `url` where it was found when the report named one) on `GET /v1/webhooks`,
  `POST /v1/webhooks` (in `endpoint`), `GET` and `PATCH /v1/webhooks/{id}`, and the pause and resume responses. The
  secret shown since is the new one.

## 1.0.0-beta.16 (2026-11-26)

### API

- `DELETE /v1/transactions/{id}` takes an optional `as_duplicate_of` query parameter: the id of the transaction kept
  when this one is deleted as its duplicate.

## 1.0.0-beta.15 (2026-11-25)

### API

- An account that is the archived copy of your part of a shared account, after access to it ended, says so:
  `keeps_share_history` on `GET /v1/accounts`, `GET /v1/accounts/{id}` and the accounts in
  `GET /v1/accounts/net-worth`. Such an account stays archived; it can only be deleted for good.
- A transaction booked at the card's rate carries the correction it was booked with, in basis points from our rate
  (460 = +4.6%): `fx_correction_bps` on `GET /v1/transactions`, `GET` and `PATCH /v1/transactions/{id}`,
  `POST /v1/transactions`, and the `transaction.created` and `transaction.updated` webhooks.

## 1.0.0-beta.14 (2026-11-22)

### API

- An account shared for writing (the «Переглядати й додавати операції» role) says which operations the person may
  change: `grant.edit_scope` (`own` or `all`) on `GET /v1/accounts`, `GET /v1/accounts/{id}` and the account lists that
  carry a grant.
- Every transaction says whether the caller may change it: `editable` on `GET /v1/transactions`,
  `GET`, `POST` and `PATCH /v1/transactions/{id}`, and in the `transaction.created` and `transaction.updated` webhooks.

## 1.0.0-beta.13 (2026-11-21)

### API

- A transaction on an account shared as pooled money can say whose spending it is: `spent_by` (a user id) and
  `spent_by_name` on `GET /v1/transactions`, `GET` and `PATCH /v1/transactions/{id}`, `POST /v1/transactions` and in
  the `transaction.created` and `transaction.updated` webhooks. `PATCH /v1/transactions/{id}` takes `spent_by` (a user
  id, or null to make it shared again), and `GET /v1/transactions` and `GET /v1/transactions/day-totals` filter by
  `spent_by`.
- Pushed items in `POST /v1/sources/{id}/transactions/batch` can carry `transfer: {account}`: the transaction is one leg
  of a transfer, and `account` is another account of the source (its `external_id`) or any account of the space (its
  `id`). Such an item links to the other leg on that account (the same amount the other way within 3 days; in another
  currency, the only one the other way). If none is there yet, it waits up to 3 days for one. Degroshi never creates the
  other leg.

## 1.0.0-beta.12 (2026-11-21)

### API

- A recurring rule can be a transfer. `kind` gains `transfer`, and the responses now list `standard` and
  `loan_payment` explicitly. A transfer rule names `to_account_id`, plus `to_amount` when the target account is in
  another currency (unset, the amount converts at the payment day's rate). `GET /v1/recurring-transactions/occurrences`
  items carry `kind`, `to_account_id` and `to_account_name`, so a transfer's occurrence names both accounts. Transfers
  count in no income or spending total.

## 1.0.0-beta.11 (2026-11-20)

### API

- `GET /v1/accounts`, `GET /v1/accounts/{id}` and `GET /v1/accounts/net-worth` (`by_account.items`) carry
  `archived_at`, the moment an archived account was closed. It is present only on archived accounts, so a client can
  show when an account was closed. Nothing else changed.

## 1.0.0-beta.10 (2026-11-19)

### API

- `GET /v1/transactions` takes `count=false` together with a cursor (`after`): the page skips counting every
  matching row, so `meta.total` and `total_pages` are 0, while `has_next` and `next_cursor` work as before. Without
  `after` the parameter is ignored and the page counts as it always did. Read the total from the first page and pass
  `count=false` on the pages after it when scrolling a long list.

## 1.0.0-beta.9 (2026-11-19)

### API

- A transaction's inline `place` (create and update) takes `{"ref": "online"}`: the space's one place for purchases
  online, found or made the first time (kind `online`, no name), the same place bank rows bought online get.
- `GET /v1/analytics/merchants` takes `group_by=category` with `limit_per_category` (1 to 20, default 3): one row
  per merchant and category (the one the operation was booked to), the largest of each category, and the new `others`
  (always present, empty without `group_by`) with what each category's rows leave, so a category's rows plus its
  `others` make its spending in `GET /v1/analytics/categories`.
- `GET /v1/analytics/merchants` takes `exclude_recurring=true`: the operations a recurring rule created or matched
  (a split part with its parent's) are left out.

## 1.0.0-beta.8 (2026-11-18)

### API

- `GET /v1/accounts/net-worth` adds `change_24h`: the net worth now against 24 hours earlier (`since`), with
  `previous_net_worth`, `amount` (`net_worth` minus `previous_net_worth`) and `percent` of the earlier net worth
  (absent when that was zero). The earlier net worth replays every counted balance back to `since`, a wallet,
  exchange or broker account at its value of that day, at that day's exchange rates, so market moves count. The field
  is absent when a rate of that day is missing.

## 1.0.0-beta.7 (2026-11-17)

### API

- `GET /v1/transactions` pages by cursor: `meta.next_cursor` (absent on the last page) is the place after the page's
  last row, and `after` starts the next page right after it, with the same filters and `sort` (another sort is a 400).
  Rows added or removed meanwhile don't repeat or skip a row the way `page` numbers do; `page` works as before. The
  amount sorts compare at the latest rates, so a rate change between pages can move a row across the cursor: dedupe
  by id, or walk a date sort.

### SDK

- `transactions.iterate()` walks by `next_cursor` once the API gives one, so a list that changes while it reads no
  longer repeats or skips a row; with an older API it still pages by number.

## 1.0.0-beta.6 (2026-11-17)

### API

- Webhook event `sandbox.reset`: the developer sandbox went back to its demo data (`origin` `api` or `app`, the new
  `seeded_at` and `seed_version`). Only the sandbox sends it; it needs `transactions:read`.
- `fx_basis` on transactions (reference, card or bank): how `amount` was found from `original_amount`. Send `bank`
  when `amount` is what the account was charged: the account learns its own rate from it, and payments the server
  converts for it (an edit of the original, the assistant's drafts) use our rate times that correction.

## 1.0.0-beta.5 (2026-11-17)

### API

- `GET /v1/transactions` and `GET /v1/transactions/day-totals` take `merchant_key`: one merchant's rows, by the key
  analytics gives a merchant (`p:<brand id>`, or `n:<text>` for an unbranded one: the merchant text, lower-cased with
  single spaces).

## 1.0.0-beta.4 (2026-11-16)

### API

- The developer sandbox: a sandbox key starts with `dg_test_` and reaches only its owner's «Пісочниця», a space of
  invented demo data. `POST /v1/sandbox/reset` puts it back to that data (sandbox keys only, else 403 `SBX_004`; 20 a
  day, 429 `SBX_003`); change-feed cursors then get 410. `GET /v1/me/spaces` gains `is_sandbox`. New codes `SBX_001`
  to `SBX_009`.
- `RecurringResponse.day_changes`: the days a monthly rule's occurrences moved to, oldest first (`day`, and `from`,
  the first date on the new day). Omitted while the rule keeps its start date's day.
- `AccountResponse.instalment_plan_id`: a loan account's instalment plan, the active one else the latest; null for an
  account that never had one.

### SDK

- `degroshi.sandbox.reset()` resets the sandbox with a sandbox key (`dg_test_`).

## 1.0.0-beta.3 (2026-11-16)

### API

- Webhook endpoints can be managed with a token that holds `webhooks:manage` (the `full` preset has it):
  `GET`/`POST /v1/webhooks`, `GET`/`PATCH`/`DELETE /v1/webhooks/{id}`, `pause`, `resume`, `rotate-secret`, `test`,
  `resend`, `stats`, `deliveries` and a delivery's `resend`, plus `GET /v1/webhooks/event-types`. A token manages the
  endpoints of the request's space alone whose every event type its scopes read; `space_ids` may be left out on
  create (it can name only that space, else 403 `WHK_009`), and an event type the token can't read answers 403
  `AUTH_007` with `details.required_scope`. The answers to creating and rotating carry the secret; a token can't
  read it back. `CreateEndpointRequest.space_ids` is no longer required.
- `GET /v1/transactions/day-totals`: every day and the response carry `count`, how many rows the list shows for the
  same filters (transfers and cancelled rows included). A day with rows but no money (transfers alone) now appears
  with `spent` and `earned` at 0. Every list filter it already took is now documented on it: places, project,
  counterparty, recurring rule, import, tax review, `include_portfolio_transfers` and `one_row_per_transfer`.
- `GET /v1/analytics/net-worth` takes `share`. With `account_ids` (an account's own chart), `whole` shows those
  accounts as they are: the whole balance and every operation, an account shared with you included. Without
  `account_ids`, net worth counts your part, as before.
- `share` on the analytics endpoints and `GET /v1/transactions/day-totals` is documented: `mine` (your part of an
  account shared with you, the default) or `whole` (the whole account). It used to read "Reserved".
- `AccountBrand.color`: our swatch (a hex colour) for a curated bank or exchange domain, which a provider's folder
  uses as its tint; absent for other domains.
- A refused key gets a code that says why: `AUTH_041` (not a whole key), `AUTH_042` (no such key), `AUTH_043`
  (expired, `details.expired_at`) and `AUTH_044` (revoked, `details.revoked_at`). They all used to be `AUTH_048`,
  which now covers only the remaining cases; all of them are still 401. A key is also accepted as
  `Authorization: Bearer dg_pat_…`.
- New webhook signing secrets start with `dg_whsec_`; secrets starting with `whsec_` keep working.
- A shared account says who has access: `grant.people` (on an account shared with you) lists the owner first, then
  everyone with access, with `user_id`, `name` (the owner's full name, everyone else's first name), `first_name`,
  `avatar_url`, `role` (`owner`, `balance`, `view` or `write`) and `is_owner`; `shared_with` (on your own account)
  gains `user_id` and `avatar_url` once a person accepts. The account sharing fields are no longer marked reserved.

### SDK

- `degroshi.webhooks` manages endpoints: `eventTypes`, `list`, `get`, `create`, `update`, `delete`, `pause`, `resume`,
  `rotateSecret`, `sendTest`, `stats`, `deliveries`, `iterateDeliveries` (follows `meta.next_cursor`), `delivery`,
  `resendDelivery` and `resend`, beside `verify`. `create` isn't retried: a second try could make a second endpoint.

## 1.0.0-beta.2 (2026-11-14)

### API

- Every operation documents its `429 Too Many Requests` answer (error code `BIZ_080`) with the `Retry-After` and
  `X-RateLimit-*` headers.
- The operations that convert money (accounts, transactions, budgets, recurring occurrences, analytics) document the
  optional `X-Display-Currency` header.
- The reference reads in English throughout: descriptions and examples no longer quote the app's Ukrainian labels,
  and name fields by their JSON names. `x-error-codes` lists only the codes the API answers with, each with its HTTP
  statuses.
- `GET /v1/changes`: the change feed, everything that changed since a cursor, deletions included.
- Transactions carry `linked_activity`: the crypto wallet or exchange activity a row was recorded from (network, hash,
  explorer link, amount and fee legs, status), on reads and in the `transaction.created` / `transaction.updated`
  webhooks.
- Recurring payments can wait for confirmation: a rule's `mode` gains `confirm`, an occurrence's `status` gains
  `awaiting_confirmation`, and `POST /v1/transactions` takes `recurring_occurrence` to record a waiting payment.
- Transactions have a place: `place`, `place_id` and `place_source` on reads and writes, and the list filters `city`,
  `country`, `online` and `place_id`. Places aren't switched on yet, so these stay empty for now.

### SDK

- `changes.list()` and `changes.iterate()`: a `ChangeFeed` that pages the feed and keeps `cursor` for the next read.
- `recurring.list()` and `get()`, `analytics.summary()`, `spending()` and `trends()`, and `sources.list()`, `get()`,
  `create()`, `update()` and `upsertAccount()` return their response types instead of `unknown`.
- A delete retried after a lost answer (a dropped connection, a timeout, a 5xx) that then finds nothing (404) counts
  as done: the earlier try deleted it. The stand-in answer is a 204 with `X-Degroshi-Retried-Delete: true`
  (`RETRIED_DELETE_HEADER`). A 404 on the first try still throws `NotFoundError`.

## 1.0.0-beta.1 (2026-11-13)

### API

- `GET /v1/transactions` takes the new optional filters `types`, `statuses`, `category_ids` and
  `treatment_classes`.
- `GET /v1/transactions/day-totals` takes the new optional filters `types`, `statuses` and `category_ids`.

### SDK

- `require("degroshi")` works on Node 20.19+ and 22.12+: the package exports a `default` condition next to
  `import`. It stays an ES module.

## 1.0.0-beta.0 (2026-11-12)

### API

- Every operation and webhook of the public API v1: accounts, transactions, categories, budgets, recurring
  payments, analytics, custom sources and events.

### SDK

- `new Degroshi({ apiKey })` with resource methods, typed errors, retries with backoff for requests that are safe to
  repeat, an `Idempotency-Key` on creates, page and cursor iterators, and `webhooks.verify`.
