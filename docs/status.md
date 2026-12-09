# Status as of 7 December 2026

Snapshot of GeoTwin ELBG development. The dated record is in
[`updates/`](../updates/). The implementation is
[GeoTwin-ELBG](https://github.com/LioncodeYourITPeople/GeoTwin-ELBG),
with history from 18 June 2026 to 7 December 2026.

The pilot itself runs from 31 August 2026 to 29 February 2028 under
the grant agreement. This page describes the
software, not a production service in Nestos or Sandanski.

## What the platform contains

The core stack runs on Docker Compose for development and can be
pulled as pre-built images from GitHub Container Registry (GHCR). A
minimal deploy archive bundles Compose, registry overlay, and
`.env.example` without vendoring application source. Production plans
target EU hosting on Hetzner Cloud.

**Shared platform.** Postgres with TimescaleDB and PostGIS, Garage
object storage, Scorpio as the NGSI-LD broker, Keycloak realms
`nestos` and `sandanski`, a FastAPI API, and a Next.js dashboard.
Ingestion is Bonobo graphs (CAMS air quality, CAMS weather, Sentinel
STAC, openEO indicators, EEA, OSM, Eurostat, reference geodata) plus
a vendored host cron daemon. A Procrastinate worker runs scenario and
email jobs. The catalog speaks DCAT-AP 3.0. Satellite series have LDES
views. Datasets and inference entities carry a compact PROV-O bundle.
Map layers and reference geodata are served from PostGIS. Cross-pilot
sharing uses in-REST ODRL policies rather than a deployed EDC
connector.

**Service 1 — predictive environmental health.** LSTM forecasts at a
48–72 hour horizon, Random Forest risk scores, statistical
downscaling, SHAP attributions, model cards on the catalog, a fairness
check, and vulnerability facilities from municipal GIS. VuLens
(NEVULA) from the EU LDT Toolbox can run as an optional sidecar and
feed neighbourhood vulnerability workflows. The EEA comparison
report still uses synthetic references until live station measurements
are connected.

**Service 2 — policy what-if.** Scenarios, sensitivity studies with
confidence intervals, and a human review step before a recommendation
is treated as a decision. The dashboard is available in English, Greek,
and Bulgarian, with manuals in those languages.

**EU LDT Toolbox sidecars (optional).** Separate Compose projects, not
started with `make infra.up`: EU LDT Data Modeller (schema design and
Marketplace submit), Participate (Decidim consultations with Keycloak
from both realms), and VuLens inference. Dashboard links appear only
while each service is healthy.

**Operations and validation.** Programme validation steps 1–2 are
documented: API smoke and hot-endpoint performance tests, Playwright
critical-path and accessibility checks, CI workflows, and a two-pass
performance audit script (`make perf.audit`) that samples host and
container load under concurrent probes. The dashboard operations area
covers jobs, audit logs, system health, map workflows, backup and
restore, catalog, MLOps, and tools. Optional email delivery mirrors
in-app events through a portable messaging module (SMTP not wired for
production yet).

**Marketplace packaging.** LSTM and Random Forest risk models are
packaged as KServe custom containers with listing notes for the EU LDT
Toolbox Marketplace. Platform code remains the monorepo under EUPL
v1.2.

**Interoperability evidence.** An internal MIMs Plus review in early
October 2026 marked MIM0 (accessing data) and MIM2 (representing
data) as met. Other MIMs are not closed in that tracker. PD3 material
lives under `docs/pd3/` in the implementation repository.

NGSI-LD entities use AirQualityObserved, WeatherObserved, and
PointOfInterest, plus a small GeoTwin extension. See
[`data-models/README.md`](../data-models/README.md).

## What is not live

- No Hetzner production deployment and no municipal acceptance test.
- Online co-design workshops with each municipality: Nestos on 8 October
  2026 and Sandanski on 14 October 2026. See the
  [8 October](../updates/2026-10-08-codesign-workshop-nestos.md) and
  [14 October](../updates/2026-10-14-codesign-workshop-sandanski.md)
  event posts.
- Production disaster recovery is still open: off-site backups,
  monitoring alerts, Keycloak production mode, and a stated recovery
  point and recovery time.
- CAMS backfill inside one time slot is still sequential.
- Loading an incompatible older model file does not yet return a clear
  error.
- Production SMTP for municipal email alerts is not configured.
- Marketplace image push and notebook publication depend on registry
  credentials outside the public repo.
- The later communication and sustainability report is not written.

Open engineering items are listed in the implementation repository
`TODO`.
