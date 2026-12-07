# GeoTwin ELBG platform

The implementation of the pilot: ingestion, NGSI-LD broker integration,
both services, the dashboard, and local deployment scripts.

- **Purpose.** Neighbourhood-scale air-quality forecasts and policy
  what-if scenarios for Nestos and Sandanski, using Copernicus and open
  EU data.
- **State.** In active development. Runs locally with Docker Compose;
  GHCR images and a minimal deploy bundle support server bring-up.
  Production target is Hetzner Cloud in the EU; not deployed for either
  municipality yet. See [docs/status.md](../docs/status.md).
- **Licence.** EUPL v1.2 in the implementation repository. This pilot
  record stays Apache 2.0 for code pointers and CC BY 4.0 for
  documentation. Dependencies keep their own licences; see [foss.md](foss.md).
- **Location.** <https://github.com/LioncodeYourITPeople/GeoTwin-ELBG>

Source is not copied into this repository. See
[src/README.md](../src/README.md).
