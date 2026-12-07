# Laravel Pint Formatting Discipline

Code formatting is a mechanical gate, never a human code-review discussion. If a formatting preference matters to the team, encode it in `pint.json`; otherwise, whatever `vendor/bin/pint` outputs is canonical.

## 1. Commit `pint.json` at the Repository Root

Commit an explicit `pint.json` built on the `laravel` preset so local development, AI agents, and CI runners apply identical rules regardless of Pint minor-version defaults:

```json
{
    "preset": "laravel",
    "rules": {
        "declare_strict_types": true,
        "fully_qualified_strict_types": true,
        "ordered_imports": {
            "sort_algorithm": "alpha"
        }
    }
}
```

*(Note: Enable `"declare_strict_types": true` in `pint.json` on greenfield apps or once legacy files have been verified under strict types; on mixed legacy codebases, keep `"preset": "laravel"` and enforce `declare(strict_types=1);` on every new/modified file.)*

## 2. Local Workflow vs. CI Check Mode

### Local Editing (Write Mode)
Run Pint on modified files before staging commits so style diffs never pollute subsequent bugfix commits:

```bash
vendor/bin/pint --dirty
```

### Continuous Integration (Read-Only Check Mode)
CI must run Pint strictly with `--test`:

```bash
vendor/bin/pint --test
```

- `--test` exits non-zero and prints the diff whenever any file violates `pint.json`, without mutating the runner worktree.
- **Never** configure CI to auto-commit formatting changes back to pull request branches — automated bot commits desynchronize the author's local branch, force rebases/pulls mid-work, and re-trigger duplicate CI runs.

## 3. Isolate Repo-Wide Pint Updates

When upgrading `laravel/pint` or adding a rule to `pint.json` that reformats existing untouched files:
1. Apply the config update and run `vendor/bin/pint` in its **own dedicated PR** containing zero functional changes.
2. Add that formatting commit SHA to `.git-blame-ignore-revs` so `git blame` continues attributing business logic to its real authors.
