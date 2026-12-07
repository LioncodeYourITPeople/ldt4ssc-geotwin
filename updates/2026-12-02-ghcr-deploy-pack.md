---
schema_version: 1
type: milestone
date: 2026-12-02
title: "Server deploy: GHCR images and a minimal Compose bundle"
tags:
  - urban-planning
  - interoperability
work_strand: WS2
authors:
  - name: "Konstantinos Despoinidis"
    organisation: "LIONCODE PC"
related_assets:
  - "https://github.com/LioncodeYourITPeople/GeoTwin-ELBG/blob/main/docker/GHCR.md"
---

December work turns the local Compose stack into something a server can
run without a full git checkout of application source.

## What changed

- CI builds and publishes `app`, `dashboard`, and `postgres` images to
  GitHub Container Registry on `main`.
- `docker-compose.registry.yml` overlays image names so operators can
  `pull` and `up` without local builds.
- `scripts/bundle-deploy-pack` (and `make bundle-deploy-pack`) emits a
  dated archive with Compose files, Docker config, and `.env.example`.
- Compose and Keycloak fixes for repeatable full-stack bring-up on a
  single host (including Garage and realm URL alignment).

## What this is not

Images in GHCR do not mean Nestos or Sandanski are live. Municipal
UAT, DR, and production Keycloak mode are still open in `TODO`.