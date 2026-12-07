---
schema_version: 1
type: milestone
date: 2026-12-04
title: "EU LDT Toolbox: Data Modeller, Participate, and VuLens sidecars"
tags:
  - interoperability
  - urban-planning
  - air-quality
work_strand: WS2
authors:
  - name: "Konstantinos Despoinidis"
    organisation: "LIONCODE PC"
related_assets:
  - "https://github.com/LioncodeYourITPeople/GeoTwin-ELBG/blob/main/docs/References.md"
---

GeoTwin now wires optional EU LDT Toolbox components as separate
Compose projects so they do not collide with core Postgres and
Keycloak ports.

## Sidecars

- **Data Modeller** — own project on dedicated DB and UI ports; dashboard
  link at `/data-modeller` when the UI is up. Schemas can use the
  Modeller’s Marketplace submit flow.
- **Participate** — Decidim with Postgres and Redis; Nestos and
  Sandanski Keycloak clients (`geotwin-participate`); link at
  `/participate`.
- **VuLens** — NEVULA inference on host port 5020 (amd64 image); records
  and cluster views integrate into GeoTwin ML flows; link at `/vulens`.

Each sidecar is started with its own `make … .up` target. None of them
are part of `make infra.up`.

## What we are not claiming

Running Participate locally is not recorded as a citizen consultation
or co-design workshop. It is technical readiness for LDT4SSC and
Toolbox alignment.