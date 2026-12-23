---
type: operations
title: "Standalone use, recovery and verification"
description: "Standalone use, recovery and verification with maintained source references and explicit evidence limits."
tags: [local, documentation]
sources:
  - id: openwiki-source-4fd0cfa2fb5ba397934a9a42
    resource: repo://docs/PROJECT-HISTORY-AND-MANUAL-TESTING.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-d0a3e0a562bf9618b0522155
    resource: repo://REPO-NOTES.md
  - id: openwiki-source-8963e00a520ba6fd54c2ab71
    resource: repo://REVIEW.md
generated: { by: "codex", at: "2026-10-19T15:25:11.666Z" }
verified:
  - by: openwiki/0.7.2
    at: 2026-10-19T15:42:21.777Z
---

# Standalone use, recovery and verification

## Install and run

The README specifies Node 24 and pnpm 11.25.0. Use the existing PowerShell 7 scripts/project.ps1 launcher for install, build, dev, preview and tests so caches stay project-local. Development is loopback port 5179; preview is 4179. Direct file:// opening of dist/index.html is unsupported. The built application needs no backend, account or runtime AI.

## Stop and recover

Stop the owning development/preview terminal normally. Invalid saved lesson state is handled by the versioned session parser; numerical output remains available through the documented WebGL fallback. Check the living testing record for executed unit/browser/geometry evidence and remaining manual work before interpreting screenshots as numerical validation.

## Actual evidence and proposed work

Read [setup](../../README.md) and [testing/status](../../docs/PROJECT-HISTORY-AND-MANUAL-TESTING.md). Commands listed here are instructions, not claims that this documentation task executed them. Existing blockers, unchecked manual tests and historical test dates remain intact. Proposed work never replaces verified behavior.

This wiki was generated through the official OpenWiki Codex lifecycle. Viewing requires no model or OmniLAB. A separate scoped local documentation library can render these same approved Markdown pages with ordinary search and local diagram assets. Native viewer limitations and tool-installation details belong to the shared documentation-tool guide. No chat history or personal memory belongs in a project wiki.

[Start here](../quickstart.md)

## Repository notes and explained reviews

Use [repository notes](../../REPO-NOTES.md) to find maintained authorities and
[the review contract](../../REVIEW.md) for correctness/security evidence,
plain-language before/after explanations, draft fix tasks and human integration
review. These instructions do not enable inference or expand runtime permissions.
Queued reviews remain blocked while the local reviewer is unqualified.
