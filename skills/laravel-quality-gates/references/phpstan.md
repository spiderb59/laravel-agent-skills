# PHPStan & Larastan Static Analysis Playbook

Use `larastan/larastan` so PHPStan understands Eloquent magic properties, scopes, facades, relationships, and container bindings natively.

## 1. Greenfield vs. Legacy Adoption

### Greenfield Projects: Start at Level 9
New Laravel 12–13 applications start at **Level 9** (strict `mixed` enforcement — you cannot call methods, access offsets, or pass `mixed` into typed parameters without narrowing it first), paired with strict and deprecation rule packages:

```bash
composer require --dev larastan/larastan phpstan/phpstan-strict-rules phpstan/phpstan-deprecation-rules
```

```neon
# phpstan.neon.dist
includes:
    - vendor/larastan/larastan/extension.neon
    - vendor/phpstan/phpstan-strict-rules/rules.neon
    - vendor/phpstan/phpstan-deprecation-rules/rules.neon

parameters:
    paths:
        - app/
        - config/
        - database/
        - routes/
    level: 9
    checkOctaneCompatibility: true
    checkModelProperties: true
```

### Legacy Codebases: Ratchet Up With a Shrinking Baseline
Never stall static analysis adoption waiting for a month-long rewrite:
1. Install Larastan at a manageable level (e.g., Level 5 or 6) where core call signatures and undefined symbols are caught.
2. Generate `phpstan-baseline.neon` **once** (`vendor/bin/phpstan analyse --generate-baseline`) to snapshot existing legacy debt.
3. Gate every pull request in CI immediately (`vendor/bin/phpstan analyse --no-progress --memory-limit=1G`).
4. Ratchet the baseline **downward toward empty** as files are touched, raising `level` one step at a time once the baseline shrinks.

## 2. Non-Negotiable Baseline Discipline

**`phpstan-baseline.neon` is an archive for OLD code only — never a trash can for NEW code.**

- **Fail review on baseline growth**: Any PR that runs `--generate-baseline` to bury errors introduced in newly written or modified code fails review immediately.
- **Keep stale baseline entries disallowed**: Leave `reportUnmatchedIgnoredErrors: true` active (PHPStan's default) so fixing a legacy bug forces the author to remove its dead baseline entry in the same PR, ensuring the line count in `phpstan-baseline.neon` moves strictly downward.
- **No drive-by `@phpstan-ignore`**: Inline `@phpstan-ignore <identifier>` requires an adjacent comment explaining why a third-party vendor stub is wrong. Never use blanket `@phpstan-ignore-next-line` without the specific error identifier.

## 3. Custom PHPStan Rules for Recurring Project Mistakes

When the same architectural violation appears in code review more than twice (for example: calling `env()` outside `config/`, calling `BackedEnum::from()` inside `App\Http\Controllers`, or calling `DB::beginTransaction()` manually instead of `DB::transaction()`), encode a custom `PHPStan\Rules\Rule` so CI rejects it automatically:

```php
<?php

declare(strict_types=1);

namespace App\Support\PHPStan;

use PhpParser\Node;
use PhpParser\Node\Expr\FuncCall;
use PhpParser\Node\Name;
use PHPStan\Analyser\Scope;
use PHPStan\Rules\Rule;
use PHPStan\Rules\RuleErrorBuilder;

/**
 * @implements Rule<FuncCall>
 */
final class ForbidEnvOutsideConfigRule implements Rule
{
    public function getNodeType(): string
    {
        return FuncCall::class;
    }

    public function processNode(Node $node, Scope $scope): array
    {
        if (! $node->name instanceof Name || $node->name->toLowerString() !== 'env') {
            return [];
        }

        $normalizedPath = str_replace('\\', '/', $scope->getFile());
        if (str_contains($normalizedPath, '/config/')) {
            return [];
        }

        return [
            RuleErrorBuilder::message('Call config() instead of env() outside config/*.php files.')
                ->identifier('laravel.envOutsideConfig')
                ->build(),
        ];
    }
}
```
