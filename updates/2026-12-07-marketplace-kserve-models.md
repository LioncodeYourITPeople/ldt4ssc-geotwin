---
schema_version: 1
type: asset
date: 2026-12-07
title: "LSTM and Random Forest packaged for the LDT Marketplace"
tags:
  - air-quality
  - interoperability
work_strand: WS2
authors:
  - name: "Konstantinos Despoinidis"
    organisation: "LIONCODE PC"
related_assets:
  - "https://github.com/LioncodeYourITPeople/GeoTwin-ELBG/blob/main/docs/marketplace/Listing.md"
  - "https://github.com/LioncodeYourITPeople/ldt4ssc-geotwin/blob/main/assets/marketplace.md"
---

Service 1 models trained in GeoTwin are now packaged as KServe custom
containers with Open Inference Protocol routes and deployment
manifests, following the same pattern as Toolbox VuLens.

## Contents

- `kserve/lstm-forecast` — PM2.5 and NO2 encoder-decoder forecast.
- `kserve/random-forest-risk` — health risk class without using the
  current pollutant reading.
- Listing text in `docs/marketplace/Listing.md` describing algorithms,
  platform code, and publish steps.

## Limits

Pushing to the integration model registry and completing **Publish to
Marketplace** in the EU LDT AI Notebook needs credentials outside this
repository. We document the path; we do not claim the models are live
on the public catalogue yet.