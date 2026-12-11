# AGENTS.md

## Temporary Codex pull request review policy

These instructions apply to automated Codex PR reviews, not to implementation tasks.

- Report only high-confidence **P0 (critical)** or **P1 (high)** regressions introduced or exposed by the PR. P0 means a credible risk of catastrophic impact, such as widespread outage, irreversible data loss, or broad unauthorized disclosure. P1 means a concrete, serious production, security, privacy, or data-integrity regression, such as a broken core workflow or a material authorization failure.
- Review the diff first. Read only the nearby callers, tests, or configuration needed to confirm a candidate. Skip formatting, style, refactors, speculative concerns, unrelated baseline issues, and P2/P3 findings. Missing tests alone are not a finding.
- Leave one concise inline comment per distinct root cause. Include the priority, the concrete condition, and the user or system impact. If nothing qualifies, do not post finding comments. Do not request additional review passes.
