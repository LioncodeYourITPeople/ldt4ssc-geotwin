---
schema_version: 1
type: general
date: 2026-12-07
title: "Deploy pack ready, Toolbox sidecars wired, municipalities not live"
tags:
  - air-quality
  - urban-planning
  - interoperability
work_strand: WS2
authors:
  - name: "Konstantinos Despoinidis"
    organisation: "Lioncode EE"
related_assets:
  - "https://github.com/LioncodeYourITPeople/GeoTwin-ELBG/blob/main/TODO"
  - "https://github.com/LioncodeYourITPeople/ldt4ssc-geotwin/blob/main/docs/status.md"
---

After the November operations UI work, December focused on shipping and
LDT4SSC ecosystem alignment. The refreshed snapshot is in
[docs/status.md](../docs/status.md).

## Landed since November

- GHCR-published images, registry Compose overlay, and a minimal deploy
  archive for server operators.
- Optional EU LDT Data Modeller, Participate, and VuLens Compose
  projects with dashboard deep links.
- Performance audit script with idle and concurrent load passes.
- KServe Marketplace packages for the LSTM and Random Forest models,
  plus listing documentation.
- Implementation repository licence set to EUPL v1.2.

## Not claimed

- No Hetzner production deployment or municipal user-acceptance test.
- Co-design workshops with Nestos (8 October) and Sandanski (14 October)
  are recorded as event posts; Participate is integrated for optional
  citizen consultation later, not claimed as a held consultation.
- DR, parallel CAMS slot backfill, incompatible-model error messaging,
  and production SMTP remain open.
- Marketplace publication in the Toolbox registry is documented, not
  asserted as complete.

Open items stay in the implementation repository `TODO`.