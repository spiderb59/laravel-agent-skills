---
name: laravel-feature-lifecycle
description: >-
  Enforces end-to-end feature delivery workflow in Laravel projects: pre-code
  design notes for non-trivial changes, red-green failing tests first in git
  history, single-feature branches and pull requests, structured PR inventories
  (migrations, routes, config/env keys, UI screenshots), green quality gates
  before Ready status, and independent code review. Use when planning a feature,
  sequencing commits, opening or finalizing a pull request. Triggers on new
  feature workflow, design notes, TDD commit sequence, PR descriptions, or PR
  readiness.
---

# Feature Delivery Lifecycle & Pull Request Discipline

Ship features in small, reviewable, single-concern increments backed by a brief upfront design note, red-to-green test commits, and a complete operational inventory on every pull request.

## Core Rules

### 1. Write a Short Design Note Before Non-Trivial Code
- **Rule**: Before writing production code for any multi-file feature, state transition, external integration, or schema change, write a concise design note (10–25 lines in the task plan, issue, or PR draft) covering:
  1. **Entry points & flows**: routes, controllers, screens, or commands affected.
  2. **Data & schema**: new/altered tables, columns, indexes, and enum states.
  3. **Authorization**: which Policy abilities gate each actor role.
  4. **Failure & edge cases**: absent sync fields, concurrent double-submits, webhook replays, rollbacks, and timeouts.
- **Why**: Catching a missing composite index, tenant IDOR vector, or non-idempotent retry in a 15-line note costs two minutes; catching it after writing migrations, Actions, and UI costs hours.

### 2. Failing Tests First, Visible in Git History
- **Rule**: Express new behavior and bug fixes as failing feature or unit tests **before** writing the implementation (`red → green → refactor`). Where practical, commit the failing test (or test + minimal stub) cleanly before or alongside the implementation step so git history proves the test actually fails without the fix.
- **Why**: Tests written exclusively *after* implementation routinely pass by accident (asserting the wrong status or hitting an early return) without ever proving they catch regressions.

### 3. One Feature per Branch and Pull Request
- **Rule**: Scope every branch (`feat/<concise-topic>`, `fix/<concise-bug>`) and pull request to **one cohesive change**. Never bundle unrelated boy-scout refactors, package upgrades, or repo-wide formatting sweeps into a feature PR — extract prerequisites or cleanups into their own standalone PRs.
- **Why**: A 40-file PR mixing a billing logic fix with directory renames makes review superficial and forces an all-or-nothing revert when a production regression surfaces.

### 4. Structured Operational Inventory in Every PR Description
- **Rule**: Every pull request body must explicitly document operational surface area so reviewers and deployers never hunt through diffs for hidden infrastructure requirements:
  - **Summary & Why**: 2–3 sentences stating the problem and the chosen approach.
  - **Migrations**: exact filenames (`database/migrations/2026_...php`), rollback verification, and lock/backfill notes (`None` if zero schema changes).
  - **Routes**: every added or modified route (`POST /api/v1/orders/{order}/refunds → RefundOrderController`).
  - **Config & Environment Keys**: new `config/*.php` entries and `.env.example` keys (with required deploy steps, e.g., registering a webhook URL).
  - **Queues & Schedule**: new `ShouldQueue` jobs, queue names, or `routes/console.php` scheduled commands.
  - **Screenshots / Recordings**: required before/after captures for any Blade, Livewire, Inertia, or email template UI change.
- **Why**: Undocumented `.env` keys or queue names are the number-one cause of broken production deploys immediately after a green CI merge.

```markdown
## Summary
Adds partial and full invoice refund initiation via `RefundInvoiceAction`, gated to `Owner` and `BillingAdmin` organization roles.

## Operational Inventory
- **Migrations**: `2026_05_14_120000_create_invoice_refunds_table.php` (`down()` verified)
- **Routes**: `POST /api/v1/organizations/{organization}/invoices/{invoice}/refunds` → `RefundInvoiceController`
- **Config / Env**: `services.stripe.refund_webhook_secret` (`STRIPE_REFUND_WEBHOOK_SECRET` added to `.env.example`)
- **Queues / Schedule**: Dispatches `SyncRefundReceiptJob` on `billing` queue (`ShouldDispatchAfterCommit`)
- **UI**: API-only (`N/A`)
```

### 5. All Quality Gates Green Before Marking Ready; Never Self-Merge
- **Rule**:
  - Open pull requests in **Draft** while work is in progress. Transition a PR from Draft to **Ready for Review** only after Pint, PHPStan/Larastan, and the full test suite run green locally and in CI (`laravel-quality-gates`).
  - **The author of the code is never the only reviewer of it**: human authors get peer review, and an AI coding agent **never** merges its own pull request unless explicitly instructed as a post-review human gate action.
- **Why**: Marking broken PRs Ready burns reviewer attention on issues tools already catch, and unreviewed self-merges bypass the final human sanity check on business intent and deploy timing.

## Anti-Patterns

- Opening a 1,400-line PR titled `"Misc updates and fixes"` containing three features, two edited historical migrations, an undocumented `env('NEW_API_KEY')` call, and a body that says `"Updated order flow"`.
- Writing implementation code, pasting `"You should add tests for the edge cases"`, and marking the PR Ready without running `pint --test`, `phpstan`, or `pest`.

## Verification Checklist

- [ ] Non-trivial work began with a written design note covering flows, schema, authorization, and failure edges.
- [ ] New behavior or bug fixes were verified to fail first before passing with the implementation.
- [ ] Branch and PR contain strictly one feature or fix, with zero unrelated refactors bundled in.
- [ ] PR description explicitly lists migrations, routes, config/`.env.example` keys, queues/schedules, and UI screenshots (when visual).
- [ ] All quality gates (`pint --test`, `phpstan`, `pest`) were executed and reported green before marking the PR Ready, and merge authority remains with an independent human reviewer.
