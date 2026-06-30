---
name: deep-table-bugfix
description: Reproduce, classify, and minimally fix deep-table-server customer bugs. Use when handling a deep-table-server defect with a customer domain, project version or tag, curl/API input, VPN/proxy constraints, local reproduction, downstream-service attribution, Git history lookup, or patch verification requirements.
---

# Deep Table Bugfix

## Core Workflow

Use this skill to process a deep-table-server customer defect from evidence to conclusion:

1. Collect or extract the required inputs: defect id, customer short name, customer domain, project version, original curl or API input, expected result, actual result, VPN requirement, and proxy type/port.
2. If the curl/API input, project version, or customer domain is missing, stop and ask for the missing item before guessing at a fix.
3. Read `references/ai-bugfix-playbook.md` before touching the target repository. Follow it as the source of truth for branch creation, customer profile setup, VPN/proxy handling, curl rewriting, attribution, history search, minimal patching, restart, and verification.
4. Read `references/qa-bugfix-operation-guide.md` only when you need to help testers prepare inputs, explain what evidence to provide, handle `/save-info-zip`, or format a handoff/backlog record for QA.
5. Classify the issue before changing code: local environment problem, downstream service/data problem, deep-table-server bug, or unable to reproduce.
6. Only make code changes after evidence points to a deep-table-server bug. Keep the change minimal and avoid unrelated refactors.
7. After code/config/resource changes, restart the service with the same customer profile and rerun the rewritten local curl. Do not validate against a stale Spring Boot process.
8. Final output must include classification, evidence, changed files, restart status, curl verification result, test command result, and any residual risk.

## Hard Constraints

- Do not repair directly on `master`, `jdk21`, or detached tag checkout.
- Do not use destructive Git commands such as `git reset --hard` or `git checkout --` unless the user explicitly asks.
- Do not modify `application-local.yml` for customer-specific access. Copy it to `application-<customer>.yml`.
- Do not commit customer profiles, cookies, tokens, credentials, or customer data unless the user explicitly confirms they are sanitized and intended for commit.
- Do not change business code to compensate for VPN, proxy, login-state, dependency-download, or local port issues.
- Search Git history for an existing related fix before implementing a new one.

## Reference Routing

- `references/ai-bugfix-playbook.md`: full AI execution procedure for deep-table-server customer bugs. Load this for any actual debugging or fixing task.
- `references/qa-bugfix-operation-guide.md`: tester-facing input and handoff guide. Load this when preparing instructions for QA or interpreting tester-provided material.
