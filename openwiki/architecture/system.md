---
type: architecture
title: "Components and data flow"
description: "Components and data flow with maintained source references and explicit evidence limits."
tags: [local, documentation]
verified:
  - by: openwiki/0.7.2
    at: 2026-10-19T15:42:21.777Z
sources:
  - id: openwiki-source-e8e61d605125cac4d909755e
    resource: repo://docs/ARCHITECTURE.md
generated: { by: "codex", at: "2026-10-18T12:13:04.549Z" }
---

# Components and data flow

Labelled display inputs cross an explicit SI-unit boundary into a deterministic, read-only beam engine. Immutable results feed the numerical interface and separate Three.js scene sampling. React owns presentation/session state. Versioned localStorage retains the last valid lesson; corrupt or unsupported state falls back safely. Learning and FMEA content are local deterministic data.

```mermaid
flowchart LR
 U[Labelled display inputs] --> SI[Explicit SI conversion]
 SI --> B[Deterministic beam engine]
 B --> N[Numerical results]
 B --> V[Scene sampling and visual scale]
 V --> G[Three.js view]
 P[Versioned localStorage] --> U
```

## Authorities and decisions

Read the [maintained architecture](../../docs/ARCHITECTURE.md) for component contracts, design reasons and restrictions. This page routes to that source; it is not a second independently editable architecture. Documentation generation does not release or merge the working tree.

[Start here](../quickstart.md) · [Operations](../operations/use-and-verify.md)
