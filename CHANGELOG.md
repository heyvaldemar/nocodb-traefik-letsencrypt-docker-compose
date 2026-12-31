# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.0.24] - 2026-12-31

### Changed

- **`nocodb/nocodb:2026.12.1` moved to `nocodb/nocodb:2026.12.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.23] - 2026-12-31

### Changed

- **`nocodb/nocodb:2026.12.0` moved to `nocodb/nocodb:2026.12.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.22] - 2026-12-29

### Security

- **`nocodb/nocodb:2026.11.0` moved to `nocodb/nocodb:2026.12.0`.** NocoDB says this release fixes a security incident that happened in NocoDB Cloud and recommends upgrading as soon as possible ([release notes](https://github.com/nocodb/nocodb/releases/tag/2026.12.0)).

### Upgrade notes

- **Back up before you upgrade.** 2026.12.0 converts existing API tokens to a hashed form. Going back to 2026.11.0 after that is not tested; restore the backup taken before the upgrade.
- **Integrations on a private host** (a local model server, for example) need `NC_SSRF_ALLOWED_CIDRS`. This template does not pass that variable from `.env`; add it to the `nocodb` service's environment in an override file.
- **Webhooks, attachments and Airtable imports no longer go through `HTTP(S)_PROXY`.** This matters only if you added a proxy yourself; the template sets none.
- **API clients:** a v3 write that sends a number to a has-many or many-to-many link now returns 422 instead of replacing every link. Webhooks with a body over `NC_WEBHOOK_MAX_BODY_SIZE` (10 MB) are not sent.

## [1.0.21] - 2026-12-19

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:6b645a37f49b…` to `sha256:19f8c410eb39…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:2c8b5bd9fc09…` to `sha256:1b1eb5b6a581…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.20] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.19] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:87c8b42f423b…` to `sha256:2c8b5bd9fc09…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.18] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.17] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337).

## [1.0.16] - 2026-12-05

### Changed

- **`nocodb/nocodb:2026.10.2` moved to `nocodb/nocodb:2026.11.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [1.0.15] - 2026-11-25

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:2e3eb11462c4…` to `sha256:6b645a37f49b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:b60e90042aa6…` to `sha256:87c8b42f423b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.14] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.13] - 2026-11-20

### Changed

- **`nocodb/nocodb:2026.10.1` moved to `nocodb/nocodb:2026.10.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:846a7ddaa67a…` to `sha256:b60e90042aa6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.12] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.11] - 2026-11-14

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:ff87138949ad…` to `sha256:846a7ddaa67a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.10] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.0.9] - 2026-11-07

### Security

- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:748a18a54d38…` to `sha256:ff87138949ad…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.8] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.7] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.6] - 2026-11-06

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:b6b6e3dc0c09…` to `sha256:2e3eb11462c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:3b0cda93be7c…` to `sha256:748a18a54d38…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.5] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.4] - 2026-11-01

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:31ba9c94a03a…` to `sha256:3b0cda93be7c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.3] - 2026-10-29

### Changed

- **`nocodb/nocodb:2026.10.0` moved to `nocodb/nocodb:2026.10.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.2] - 2026-10-28

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:bd28fff4b665…` to `sha256:b6b6e3dc0c09…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:17` was rebuilt upstream**; the pin moved from `sha256:b8faeff77126…` to `sha256:31ba9c94a03a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.1] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:44960b3100c4…` to `sha256:bd28fff4b665…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.0] - 2026-10-27

### Added

- **NocoDB 2026.10.0 on PostgreSQL 17, behind Traefik with Let's Encrypt**, every image pinned by tag and digest in the compose file's `x-images` block, with Redis as an opt-in compose profile.
- **The super admin from `.env`, before the site answers.** `NOCODB_ADMIN_EMAIL` and `NOCODB_ADMIN_PASSWORD` are required, so the first stranger to sign up is not made super admin, which is what NocoDB does without them. A stranger who signs up is a viewer who cannot make a base.
- **The secrets that would otherwise sit in every backup live in `.env`.** `NOCODB_JWT_SECRET` keeps the session-signing secret out of NocoDB's database, where NocoDB stores one it makes when none is given. `NOCODB_CONNECTION_ENCRYPT_KEY` encrypts the stored connections to the databases NocoDB fronts; without it, a backup held a connected database's password in clear text, and with it the password was nowhere in the backup and the connection still read. Both are required.
- **No data sources on private addresses** (`NOCODB_ALLOW_LOCAL_EXTERNAL_DBS=false`), which includes the stack's own PostgreSQL; signed, expiring attachment links only (`NC_SECURE_ATTACHMENTS`); `NC_TRUST_PROXY=1`, so the audit log records the client's address and not Traefik's; telemetry off.
- **A health check that reads the database.** NocoDB's `/api/v1/health` answered 200 with PostgreSQL stopped; the check here uses `/api/v2/meta/nocodb/info`, which answers 400 when the database cannot be read.
- **NocoDB as uid 1000 with no capabilities.** Its image runs as root and declares no volume; a one-shot `nocodb-init` container gives the data volume to uid 1000 with `CHOWN` alone, on no network.
- **Backups read back before they count**: a `pg_dump` checked with `gzip -t` and a `tar.gz` of the attachments checked with `tar -tzf`, each written as `.partial` and renamed only once it opens, with `OK`/`FAILED` log lines and pruning. `nocodb-restore-database.sh` and `nocodb-restore-application-data.sh`, the second unpacking into a staging directory first so a bad archive changes nothing.
- **Tests against the real stack, through Traefik**: `tests/e2e-security.sh` for every claim above, the "without this" ones both ways through test-only files in `tests/overrides/`; `tests/e2e-backup-restore.sh` for both restore scripts, judged through NocoDB: what was made before the backup comes back, what was made after it is gone, and NocoDB writes again. A second job runs the `redis` profile.
- `update.sh`, an upgrade drill from the previous release on the same volumes, Trivy scans, daily pin freshness, signed release assets with SLSA provenance, Dependabot with auto-merge after verification, OpenSSF Scorecard, LICENSE and SECURITY.md.

[Unreleased]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.24...HEAD
[1.0.24]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.23...v1.0.24
[1.0.23]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.22...v1.0.23
[1.0.22]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.21...v1.0.22
[1.0.21]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.20...v1.0.21
[1.0.20]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.19...v1.0.20
[1.0.19]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.18...v1.0.19
[1.0.18]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.17...v1.0.18
[1.0.17]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.16...v1.0.17
[1.0.16]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.15...v1.0.16
[1.0.15]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.14...v1.0.15
[1.0.14]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.13...v1.0.14
[1.0.13]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.12...v1.0.13
[1.0.12]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.11...v1.0.12
[1.0.11]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.10...v1.0.11
[1.0.10]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.9...v1.0.10
[1.0.9]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/heyvaldemar/nocodb-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
