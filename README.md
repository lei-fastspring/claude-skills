# FastSpring Claude Code Skills

Shared Claude Code skills for FastSpring development.

## Installation

```bash
claude plugins add lei-fastspring/claude-skills
```

## Available Skills

| Skill | Description |
|---|---|
| `/fss-pr-label` | Auto-label PRs with domain, risk, size, and status labels based on changed files and diff content |

## Usage

After installing, use skills as slash commands in Claude Code:

```
/fss-pr-label                              # Auto-detect and apply labels to current PR
/fss-pr-label 22038                        # Label specific PR
/fss-pr-label list                         # Show current labels
/fss-pr-label add domain:billing           # Manually add label(s)
/fss-pr-label add domain:billing,risk:high # Add multiple labels
/fss-pr-label remove sub                   # Fuzzy remove (matches domain:subscription)
/fss-pr-label remove domain:*             # Remove all domain labels
/fss-pr-label remove risk:                 # Remove all risk labels
/fss-pr-label make risk:critical to risk:medium  # Swap labels
```
