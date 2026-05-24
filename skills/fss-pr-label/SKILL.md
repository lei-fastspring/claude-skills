---
name: fss-pr-label
description: Auto-label FastSpring PRs with domain, risk, size, and status labels. Supports auto-detect, manual add, manual remove, and list modes. Use when creating or updating PRs in any FastSpring repo.
---

# Auto-Label FastSpring PRs

Label PRs in any FastSpring repo by analyzing changed files and diff content against domain detection rules.

**Repo detection:** Auto-detect the current repo from git remote. All `gh` commands target the detected `OWNER/REPO`. If `GH_TOKEN` env var causes auth errors, prefix commands with `GH_TOKEN= ` to use keyring auth instead.

## Modes

Parse the argument to determine mode:

| Argument | Mode | Example |
|---|---|---|
| (none) or `<PR#>` | **auto** | `/fss-pr-label` or `/fss-pr-label 22038` |
| `add <label> [<PR#>]` | **add** | `/fss-pr-label add domain:billing` or `/fss-pr-label add domain:billing 22038` |
| `remove <label> [<PR#>]` | **remove** | `/fss-pr-label remove risk:critical` |
| `list [<PR#>]` | **list** | `/fss-pr-label list` or `/fss-pr-label list 22038` |

Multiple labels can be comma-separated: `add domain:billing,risk:critical`

### Mode: list

Show current labels on the PR:

```bash
gh pr view <PR> --json labels -q '.labels[].name'
```

### Mode: add

Add specified labels:

```bash
gh pr edit <PR> --add-label "<labels>"
```

Report which labels were added.

### Mode: remove

Supports **fuzzy matching** — user doesn't need exact label name.

1. First, fetch current labels on the PR:
   ```bash
   gh pr view <PR> --json labels -q '.labels[].name'
   ```

2. Match the user's input against current labels using these rules (in priority order):
   - **Exact match**: `domain:subscription` → `domain:subscription`
   - **Prefix match**: `domain:sub` → `domain:subscription`
   - **Contains match**: `sub` → `domain:subscription`
   - **Category match** (remove all in category): `domain:*` or `domain:` → all `domain:*` labels; `risk:*` or `risk:` → all `risk:*` labels

3. If multiple labels match a fuzzy input, list all matches and ask user to confirm which to remove.

4. If no match found, report "No labels matching '<input>' found on this PR" and list current labels.

5. Remove confirmed labels:
   ```bash
   gh pr edit <PR> --remove-label "<labels>"
   ```

Report which labels were removed.

**Examples:**
- `/fss-pr-label remove sub` → removes `domain:subscription`
- `/fss-pr-label remove risk:` → removes all risk labels
- `/fss-pr-label remove critical` → removes `risk:critical`
- `/fss-pr-label remove domain:*` → removes all domain labels

### Mode: auto

Run the full auto-detection flow (Steps 1-10 below).

## Input (all modes)

**Step 0: Detect repo** from git remote:

```bash
gh repo view --json nameWithOwner -q '.nameWithOwner'
```

This gives `OWNER/REPO` (e.g. `FastSpring/fastspring-system`). Use `--repo OWNER/REPO` on all subsequent `gh` commands if not in the repo directory.

Accept an optional PR number as argument. If not provided, detect from the current branch:

```bash
gh pr view --json number -q '.number'
```

## Step 1: Fetch PR Metadata

Run these commands to collect PR data:

```bash
# PR metadata
gh pr view <PR> --json title,headRefName,body,files,additions,deletions,changedFiles

# File list
gh pr view <PR> --json files -q '.files[].path'

# Diff (for content-based detection)
gh pr diff <PR>
```

## Step 2: Domain Detection (Path-Based)

Match each changed file path against these rules. A domain fires if ANY file matches ANY of its patterns.

| Filter Key | Domain Label | Risk | Path Patterns |
|---|---|---|---|
| config | `domain:config` | medium | `**/settings/StoredSetting.java`, `**/settings/CachedStoredSettingManager.java`, `**/settings/FeatureFlag.java`, `sqlScripts/dynamodb/**` |
| store-config | `domain:store-config` | medium | `**/site/SiteProperties.java`, `**/site/SiteProperty*.java` |
| db-migration | `domain:db` | high | `com.fastspring.database/src/main/resources/db/mybatis/scripts/*.sql` |
| billing | `domain:billing` | critical | `com.brightmarket.engine/src/com/brightmarket/engine/pricing/**`, `com.brightmarket.engine/src/com/brightmarket/engine/tax/**`, `com.brightmarket.engine/src/com/brightmarket/engine/taxengine/**`, `com.brightmarket.engine/src/com/brightmarket/engine/coupon/**` |
| payment | `domain:payment` | critical | `com.brightmarket.engine/src/com/brightmarket/engine/payment/**`, `com.brightmarket.store/src/com/brightmarket/store/v1/checkout/PaymentResource.java` |
| checkout | `domain:checkout` | critical | `com.brightmarket.store/src/com/brightmarket/store/v1/checkout/**` |
| api-v1 | `domain:api-v1` | critical | `com.brightmarket.api/src/com/brightmarket/api/v1/**` |
| api-v2 | `domain:api-v2` | critical | `com.brightmarket.api/src/com/brightmarket/api/v2/**` |
| job | `domain:job` | medium | `com.brightmarket.job/**` |
| notifications | `domain:notifications` | medium | `com.brightmarket.engine/src/com/brightmarket/engine/notifications/**` |
| subscription | `domain:subscription` | critical | `**/*Subscription*.java`, `**/*Renewal*.java`, `**/*Rebill*.java`, `**/*Dunning*.java` |
| build | `domain:build` | medium | `pom.xml`, `**/pom.xml`, `apiSpecs/**` |
| ci | `domain:ci` | medium | `.github/**` |

**Matching rules:**
- `**` matches any directory depth
- `*` matches any characters within a single path segment
- Patterns are case-sensitive
- A file can trigger multiple domains

## Step 3: Content-Based Detection

### Logging Detection (`domain:logs`, risk: medium)

Scan the diff for added lines (lines starting with `+`) in non-test `.java` files. If any added line matches this regex, fire the `domain:logs` label:

```
(LOG|log)\.(info|debug|warn|error|trace|fatal)\(
```

Exclude files matching `**/test/**` or `*Test.java` or `*Tests.java`.

### Shared Library Detection (`depends:shared-lib`)

Check if any changed `pom.xml` file's diff contains `fastspring.library.version` or `fastspring.shared.library.version` in added lines. If so, apply `depends:shared-lib`.

## Step 4: Sensitive Money-Path Detection (Warning Only)

Check the diff for changes to sensitive pricing/tax files and identifiers. Do NOT apply a label -- report as warnings.

**File patterns** (check if any changed file matches):
- `OrderSessionPricing(Extended)?\.java$`
- `OrderSessionItemExtended\.java$`
- `DefaultPricingContextWithTax\.java$`
- `pricing/PriceDomainMapper\.java$`
- `/taxengine/`
- `/tax/avalara/`
- `TaxIdValidation\.java$`

**Identifier patterns** (check added lines in those files for):
- `pricingExtended`
- `(is)?[Tt]axExempt`
- `(get|set|calculate|compute|recalc|update)(Sub)?[Tt]otal`
- `(get|set|calculate)Subtotal`
- `(grand|net|gross)Total`
- `roundingMode`
- `discountTotal`
- `lineItemTotal`

Report each hit as a warning with file path, line content, and matched pattern.

## Step 5: Determine Risk Level

Risk = maximum across ALL triggered domain rules:

- `risk:critical` > `risk:high` > `risk:medium`

Apply the single highest risk label. If no domains triggered, apply no risk label.

## Step 6: Determine Size Label

Based on the number of changed files:

| Changed Files | Label |
|---|---|
| 30-49 | `size:M` |
| 50-74 | `size:L` |
| 75+ | `size:XL` |
| < 30 | (no size label) |

## Step 7: Status Labels

- `status:needs-dba-review` -- apply when `domain:db` was triggered
- `status:no-jira` -- apply when NO JIRA key (pattern: `[A-Z]+-\d+`, e.g. `TNP-12345`) is found in PR title, branch name, or body

## Step 8: Report Labels

Before applying, display a summary table:

```
| Label                    | Triggered By                        |
|--------------------------|-------------------------------------|
| domain:checkout          | com.brightmarket.store/.../checkout/ |
| domain:subscription      | FooSubscription.java                |
| risk:critical            | max(checkout=critical, ...)         |
| size:L                   | 62 files changed                    |
| status:needs-dba-review  | domain:db triggered                 |
```

If there are sensitive money-path warnings, list them separately:

```
WARNING: Sensitive money-path changes detected:
- OrderSessionPricingExtended.java:+45: setGrossTotal(...)  [matched: (get|set)Total]
```

## Step 9: Apply Labels

Collect all labels into a comma-separated list and apply:

```bash
gh pr edit <PR> --add-label "domain:checkout,domain:subscription,risk:critical,size:L"
```

If no labels to apply, report "No labels matched" and skip.

## Step 10: Final Report

Confirm labels applied and list any warnings. Example:

```
Applied 4 labels to PR #1234:
  domain:checkout, domain:subscription, risk:critical, size:L

Warnings:
  - Sensitive money-path: OrderSessionPricingExtended.java (setGrossTotal)
```