---
name: laravel-quality-gates
description: >-
  Enforces mandatory automated quality gates before finishing any task, commit,
  or pull request in Laravel: executing Laravel Pint (--test), PHPStan/Larastan
  static analysis, and the Pest/PHPUnit test suite locally and reporting actual
  command output. Includes deep references for Larastan Level 9 and baseline
  discipline, high-signal PHPDoc generics/shapes, and Pint CI check mode. Use
  when finishing a coding task, preparing a commit, finalizing a PR, configuring
  CI, fixing PHPStan errors, writing PHPDoc types, or setting up Pint. Triggers
  on finish PR, quality gates, PHPStan, Larastan, Pint, PHPDoc generics,
  baseline errors, or pre-merge checks.
---

# Automated Quality Gates

**A change, commit, or pull request is unfinished while any quality gate is red or unrun.** Never claim a task is complete based on visual inspection alone — execute each gate command directly and report its actual exit status and summary output.

## Core Gate Protocol

### 1. Run All Three Gates Before Claiming Done
- **Rule**: Before marking any coding task finished or transitioning a pull request from Draft to Ready, execute all three project gates in sequence and paste/summarize the real terminal output:
  1. **Code Style (`Pint`)**: `vendor/bin/pint --test` (after applying `vendor/bin/pint --dirty` locally while editing).
  2. **Static Analysis (`PHPStan / Larastan`)**: `vendor/bin/phpstan analyse --memory-limit=1G` (or `composer analyse`).
  3. **Automated Tests & Arch Rules (`Pest / PHPUnit`)**: `php artisan test --parallel` (or `vendor/bin/pest --parallel`).
- **Why**: Agents and humans routinely introduce subtle type mismatches, unused imports, or broken arch rules on "one-line fixes" that only surface when all three tools execute together.

```bash
vendor/bin/pint --test \
  && vendor/bin/phpstan analyse --memory-limit=1G \
  && php artisan test --parallel
```

### 2. Report Honest Output — If Blocked, State Exactly What Could Not Run
- **Rule**: Report exact command names, exit codes, and counts (e.g., `Pint: PASS (42 files)`, `PHPStan: 0 errors (Level 9)`, `Pest: 118 passed, 412 assertions`). If an environment lacks `vendor/` or database drivers and cannot execute a gate, state explicitly that the gate **was not run** and why — never imply or assume it passed.
- **Why**: False "all tests pass" assurances erode engineering trust and push broken commits onto shared CI queues.

### 3. Fix Root Causes — Never Silence Gates With Suppressions
- **Rule**:
  - **Pint failures**: Run `vendor/bin/pint` and commit the formatted result; see [`references/pint.md`](references/pint.md).
  - **PHPStan failures**: Fix the underlying type contract, null guard, or PHPDoc generic shape. **Never** regenerate `phpstan-baseline.neon` to absorb errors in new or modified code, and never add `@phpstan-ignore` without an inline ticketed justification for an upstream third-party bug; see [`references/phpstan.md`](references/phpstan.md).
  - **PHPDoc typing**: Add PHPDoc strictly for generics (`Collection<int, Order>`), array shapes (`array{id: int, total_cents: int}`), and narrowings that native PHP 8.3+ syntax cannot express — never add redundant or stale docblocks that blind PHPStan; see [`references/phpdoc.md`](references/phpdoc.md).
  - **Test failures**: Fix the regression (or update an outdated test only when business requirements intentionally changed) — never comment out assertions, delete failing tests, or add `->skip()` to make CI green.
- **Why**: Suppressing a gate removes the guardrail permanently while leaving the runtime defect intact in production.

### 4. Mirror Local Gates 1:1 in Continuous Integration
- **Rule**: Configure CI (GitHub Actions / GitLab CI) to run the exact same read-only commands (`pint --test`, `phpstan analyse --no-progress`, `php artisan test --parallel`) on every pull request and block merging when any job exits non-zero.
- **Why**: Local-only gates drift across developer machines; CI is the authoritative merge contract.

## Progressive-Disclosure Reference Guides

Load the specific reference below whenever configuring or troubleshooting that tool:

- **[Larastan & PHPStan Playbook](references/phpstan.md)** — Incremental legacy adoption, one-way shrinking baseline rules, Level 9 + strict/deprecation extensions for new code, and custom AST rules.
- **[High-Signal PHPDoc Guide](references/phpdoc.md)** — Generics (`@template`, Eloquent `Relation` & `Collection` generics), committed `ide-helper:models --write` model docblocks, typed array shapes, safe `@var` vs `assert()` narrowing, and why stale docblocks hide real `TypeError`s.
- **[Laravel Pint Discipline](references/pint.md)** — Committed `pint.json` (`laravel` preset + `declare_strict_types`), local formatting workflow, check-only CI `--test`, and removing formatting debates from PR reviews.

## Anti-Patterns

```php
// BAD: Lying to PHPStan with a stale @var docblock and suppressing the remaining warning
/** @var \App\Models\Invoice $invoice */
$invoice = Invoice::query()->find($id);

/** @phpstan-ignore method.nonObject */
$invoice->markAsPaid();
```

- `Invoice::find($id)` returns `?Invoice`. The false `@var Invoice` comment blinds static analysis to the `null` branch, shipping an unhandled `Call to a member function markAsPaid() on null` fatal error in production.
- Replace with `Invoice::query()->findOrFail($id)` or an explicit `if ($invoice === null)` branch so PHPStan narrows the type honestly.

## Verification Checklist

- [ ] `vendor/bin/pint --test` exited `0` with zero unformatted files.
- [ ] `vendor/bin/phpstan analyse` exited `0` without adding entries to `phpstan-baseline.neon` or introducing unjustified `@phpstan-ignore` tags.
- [ ] New PHPDoc blocks express only generics, array shapes, or verified contracts that native PHP types cannot state, and match the live signature 100%.
- [ ] `php artisan test --parallel` (including `tests/Arch.php`) exited `0` with zero skipped regressions.
- [ ] Summary output from all three gate runs is included in the task completion or PR handoff message.
