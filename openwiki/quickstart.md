---
type: guide
title: "Start here: Interactive Mechanics Lab"
description: "Start here: Interactive Mechanics Lab with maintained source references and explicit evidence limits."
tags: [local, documentation]
sources:
  - id: openwiki-source-e8e61d605125cac4d909755e
    resource: repo://docs/ARCHITECTURE.md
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

# Start here: Interactive Mechanics Lab

This educational preview lets you change a bicycle seatpost model, material and load, then compare calculated values with a 3D illustration. It is an analytical static-beam lesson, not a finite-element solver or certified engineering tool.

## Current evidence boundary

The README records publication preparation and outstanding owner manual acceptance. This wiki does not certify the public deployment, physical accuracy outside the stated model or hardware rendering. Scene triangles are graphics tessellation; a displayed deformation multiplier never changes the physical calculation.

## Small glossary

- **SI boundary**: Conversion from displayed units into the calculation units.
- **Visual scale**: An illustration-only deformation multiplier.
- **FMEA**: Curated educational failure-analysis examples, not a generated certification.

Read [architecture](architecture/system.md), [operations and evidence](operations/use-and-verify.md), and the original [README](../README.md). Maintained records remain authoritative; generation time is not a new test run.

## Repository notes and explained reviews

Use [repository notes](../REPO-NOTES.md) to find maintained authorities and
[the review contract](../REVIEW.md) for correctness/security evidence,
plain-language before/after explanations, draft fix tasks and human integration
review. These instructions do not enable inference or expand runtime permissions.
Queued reviews remain blocked while the local reviewer is unqualified.
