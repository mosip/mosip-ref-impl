# Pre-registration (moved out of mosip-ref-impl)

This folder has no code. It records which pre-registration services and files used to live in `mosip-ref-impl`, when they were moved, and where they are now.

**Everything pre-registration now lives in [mosip/pre-registration](https://github.com/mosip/pre-registration)** (and the older Angular UI in [mosip/pre-registration-ui](https://github.com/mosip/pre-registration-ui)). Do not add pre-registration modules, charts or CI jobs back to `mosip-ref-impl`.

## Contents

- [Summary of what moved](#summary-of-what-moved)
- [pre-registration-booking-service](#pre-registration-booking-service)
- [prereg-booking Helm chart](#prereg-booking-helm-chart)
- [Booking CI jobs](#booking-ci-jobs)
- [pre-registration-ui](#pre-registration-ui)
- [Original pre-registration modules (2018–2019)](#original-pre-registration-modules-20182019)
- [Where pre-registration lives now (1.4.x)](#where-pre-registration-lives-now-14x)
- [What is left in mosip-ref-impl](#what-is-left-in-mosip-ref-impl)

## Summary of what moved

| Item | Was in mosip-ref-impl | Removed | Now in |
|---|---|---|---|
| `pre-registration-booking-service` (Spring Boot booking REST) | `pre-registration-booking-service/` (added 2020-09-18) | `d97eba3257`, 2026-12-16, `[issue-1633] spring upgrade (#1136)` | mosip/pre-registration, merged into `pre-registration/pre-registration-service` (package `io.mosip.preregistration.booking`) |
| Booking CI jobs (Maven build, Docker build, Nexus publish) | `.github/workflows/push-trigger.yml` | `d97eba3257`, 2026-12-16 | mosip/pre-registration CI (builds `pre-registration-service`) |
| `prereg-booking` Helm chart | `helm/prereg-booking/` (added 2025-09-30) | `209a218b3d`, 2026-12-23, `[issue-1633] Remove prereg-booking Helm chart` | mosip/pre-registration `helm/prereg-service` |
| `pre-registration-ui` (Angular portal) | `pre-registration-ui/` (2019-07-08) | `b7ba24de5e`, 2022-04-19 | [mosip/pre-registration-ui](https://github.com/mosip/pre-registration-ui); mosip/pre-registration also has a `ui/` folder |
| Original pre-registration modules (demographic, document, booking, datasync, notification, login, …) | `pre-registration/` (added 2018-09-10) | 2019-07-08, during the module restructure (`d557add5c1` "Re-structured modules") | mosip/pre-registration |

## pre-registration-booking-service

The booking service let the pre-registration portal check slot availability at registration centres and book, update, cancel and look up appointments.

| | Before (in mosip-ref-impl) |
|---|---|
| Path | `pre-registration-booking-service/` |
| Spring application name | `pre-registration-booking-service` |
| Port / context path | `9095`, `/preregistration/v1` |
| REST paths (under `/preregistration/v1`) | `GET /appointment/availability/{registrationCenterId}`, `POST /appointment`, `POST /appointment/{preRegistrationId}`, `GET /appointment/{preRegistrationId}`, `PUT /appointment/{preRegistrationId}`, `PUT /batch/appointment/{preRegistrationId}`, `DELETE /appointment`, `GET /appointment/preRegistrationId/{registrationCenterId}`, `GET /appointment/registrationCenterId/{registrationCenterId}` |
| Java packages | `io.mosip.preregistration.booking.*` (`controller`, `service`, `repository`, `entity`, `dto`, `config`, `exception`, …) |
| Config | `pre-registration-default.properties` and `application-default.properties` from [mosip-config](https://github.com/mosip/mosip-config) via config-server |
| Docker image | `mosipqa/pre-registration-booking-service` (tags up to `1.3.x`; no `1.4.x` tag exists) |
| Removed with it | Java sources and tests, `pom.xml`, `Dockerfile`, `run-local` scripts, module `README.md` |

**Move history**

1. `f61270eb25` (2026-11-04, branch `issue-1633`): "moved pre-registration-booking-service to pre-registration repo for consolidation".
2. `d97eba3257` (2026-12-16, `release-1.4.x`): the Spring upgrade (#1136) brought that change into `release-1.4.x` and deleted the module from this repo.

**Now (1.4.x)**: booking is no longer a separate service. It is part of the consolidated `pre-registration-service` in mosip/pre-registration:

- Source: `pre-registration/pre-registration-service/src/main/java/io/mosip/preregistration/booking/` (for example `controller/BookingController.java`)
- Same REST paths: `/preregistration/v1/appointment/**`, served by `pre-registration-service` on port `9090`
- Image: `mosipdev/pre-registration-service`

## prereg-booking Helm chart

| | |
|---|---|
| Path | `helm/prereg-booking/` |
| Added | 2025-09-30 (`[MOSIP-43017] Added prereg-booking helm chart`) |
| Removed | `209a218b3d`, 2026-12-23 |
| Why removed | It pointed at `mosipqa/pre-registration-booking-service:1.4.x`, an image tag that does not exist, and its Istio route `/preregistration/v1/appointment` clashes with `prereg-service`, which already serves that route |
| Replacement | `helm/prereg-service` in mosip/pre-registration (routes `/preregistration/v1/appointment` and `/preregistration/v1/appointment/booking-service`) |

## Booking CI jobs

`d97eba3257` removed these jobs from `.github/workflows/push-trigger.yml`:

- `build-maven-pre-registration-booking-service`
- `build-dockers-pre-registration-booking-service`
- `publish_to_nexus_pre-registration-booking-service`

mosip/pre-registration's own CI now builds and publishes `pre-registration-service`.

## pre-registration-ui

The Angular pre-registration portal lived in `pre-registration-ui/` from the 2019 restructure until `b7ba24de5e` (2022-04-19). That commit moved several module folders out of mosip-ref-impl into their own repositories, including `pre-registration-ui` → [mosip/pre-registration-ui](https://github.com/mosip/pre-registration-ui).

## Original pre-registration modules (2018–2019)

When MOSIP started (`b4bfbc5d25`, 2018-09-10), this repository held all MOSIP modules, including a `pre-registration/` folder. Its main modules were:

- `pre-registration-core`
- `pre-registration-demographic-service`
- `pre-registration-document-service`
- `pre-registration-booking-service`
- `pre-registration-datasync-service`
- `pre-registration-batchjob-service` / `pre-registration-batchjob`
- `pre-registration-notification-service`
- `pre-registration-translitration-service`
- `pre-registration-generateqrcode-service`
- `pre-registration-login-service`
- `pre-registration-auth-service`
- `pre-registration-acknowledgement-service`
- `pre-registration-ui`

These left in the 2019-07-08 module restructure and continued in mosip/pre-registration. The booking service was later added back here as a reference implementation (2020-09-18) and has now moved again, as described above.

## Where pre-registration lives now (1.4.x)

[mosip/pre-registration](https://github.com/mosip/pre-registration), branch `release-1.4.x`:

| Component | Path | Helm chart | Notes |
|---|---|---|---|
| `pre-registration-service` | `pre-registration/pre-registration-service` | `helm/prereg-service` | Consolidated service: `application`, `booking`, `captcha`, `datasync`, `demographic`, … Serves `/preregistration/v1/` `login`, `applications`, `documents`, `appointment`, `sync`, `captcha`, `notification`, `qrCode`, `transliteration`, `uispec`, … |
| `pre-registration-core` | `pre-registration/pre-registration-core` | — | Shared library (DTOs, utilities) |
| `pre-registration-batchjob` | `pre-registration/pre-registration-batchjob` | `helm/prereg-batchjob` | Scheduled jobs (for example booking status checks) |
| `pridgenerator-service` | `pre-registration/pridgenerator-service` | `helm/pridgenerator` | Pre-registration ID generator |
| UI | `ui/` | `helm/prereg-ui` | Pre-registration portal |
| DB scripts | `db_scripts/`, `db_upgrade_scripts/`, `db_release_scripts/` | — | Pre-registration database |

## What is left in mosip-ref-impl

- No pre-registration code, Dockerfiles, Helm charts or CI jobs.
- This folder (`pre-registration/README.md`) and the "Moved: pre-registration-booking-service" section of the root [README](../README.md).
- `registration-processor-external-stage/src/main/resources/application-local.properties` maps the `prereg` app id to the `preregistration` Keycloak realm. That is an auth setting for local runs, not a pre-registration service.
