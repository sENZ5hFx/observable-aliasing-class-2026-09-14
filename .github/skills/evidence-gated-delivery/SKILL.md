---
name: evidence-gated-delivery
description: Use when implementing, testing, reviewing or preparing changes with reproducible evidence.
---
Inspect project instructions, manifests, lockfiles and CI. Make isolated changes. Run applicable checks in an authorized environment and record commands, runtime versions, exit codes and evidence. Keep failures and missing evidence visible. Merge or deploy only after required independent review and verification.

When acting as a read-only reviewer (for example the `portfolio-verifier` agent), do not make changes or run commands: inspect the existing evidence and report missing checks, the commands that would reproduce them, and any unverified claims.
