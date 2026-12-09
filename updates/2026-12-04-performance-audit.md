---
schema_version: 1
type: asset
date: 2026-12-04
title: "Two-pass performance audit for local and staging stacks"
tags:
  - air-quality
work_strand: WS2
authors:
  - name: "Konstantinos Despoinidis"
    organisation: "Lioncode EE"
related_assets:
  - "https://github.com/LioncodeYourITPeople/GeoTwin-ELBG/blob/main/docs/platform/Validation.md"
---

Operators can now capture a structured before-and-under-load report
without ad-hoc shell scripting.

## What `make perf.audit` does

- Samples host load, memory (on Linux), and `docker stats` for GeoTwin
  containers, including optional sidecars such as VuLens when they run.
- Probes API hot paths, Keycloak, Scorpio, the dashboard, and sidecar
  health endpoints on an idle pass.
- Repeats container sampling while concurrent readers hit every service
  that answered, then writes JSON and a short Markdown summary under
  `.geotwin/perf/`.

This complements smoke tests and median latency budgets; it does not
replace municipal acceptance testing.