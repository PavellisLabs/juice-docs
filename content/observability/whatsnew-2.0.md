---
title: "What's new in 2.0"
menuTitle: "What's new in 2.0"
date: 2026-12-06T10:00:00+07:00
draft: false
weight: 2
---

#### Quick access
- [Editions](#editions)
- [Alerting gaps closed](#alerting-gaps-closed)
- [Investigation](#investigation)
- [Quickstart](#quickstart)
- [Notifications 0.2.x](#notifications-02x)

## Editions

2.0 splits Pavellis Observability in two.

**Free (the public core, MIT).** What one site needs to collect telemetry, see health, be alerted and stay secure, offline. Every 1.x release keeps its
licence, including the code that 2.0 moved out.

**Pro (a private edition).** It adds modules, compiled into a distribution's image, for:

| Module (`GET /api/v1/modules`) | What it adds |
|---|---|
| `slos` | SLOs, error budgets, burn-rate alerts (the `SloBurn` rule template) and the SLO pages |
| `correlation` | correlation suggestions on alerts and incidents |
| `capacity` | the capacity calculator and view, load runs and their analysis, the calibrated capacity panel on the Overview |
| `escalation` | escalation policies and their selection; Slack and Teams delivery |

Agents, action requests, approvals, remediation and diagnostic bundles are the `agents` module of a separate private edition, Observability Agent.

Change events, the timeline, silences, basic incidents, webhook and email delivery, the dead-man alarm and the Console's inbox stay in the core. A site
without a module sees the feature absent and its data untouched; the module adopts the rows the day it is added. API routes of the moved features now
follow `/api/v1/tenants/{id}/{module}/…`.

New in the core with 2.0: the module contract and `GET /api/v1/modules`, integration instances and external references, retention of finished rows
(off until enabled), incident assignment, and the identity provider settings `Auth:RoleClaim`, `Auth:NameClaim` and `Auth:TenantClaim`, so any OpenID
Connect provider that issues JWT access tokens works.

The core image, `ghcr.io/pavellislabs/juice-observability`, is public and signed keyless with cosign, with an SPDX SBOM and SLSA provenance.

## Alerting gaps closed

Three rules ship in `rules.json`, enabled, so the platform tells you when telemetry, scrapes or its own health stop:

| Rule | Severity | Fires when |
|---|---|---|
| `service-down` | Critical | a service and environment whose health is Offline, about 10 minutes after its last telemetry. When no service in an environment has fresh telemetry, one alert for the environment replaces the per-service alerts (a dead Collector does not page once per service). |
| `scrape-target-down` | Warning | a Prometheus target's scrapes all failed (`up` 0) for 3 minutes. One alert per job and target. |
| `platform-health-stalled` | Critical | no health pass has completed for 5 minutes (an unreadable ClickHouse or a stopped health worker). It reads PostgreSQL only, and it holds `service-down` meanwhile. |

Health that was not evaluated recently counts as no data: nothing fires or resolves, and the alert shows `held`. A service that has been Offline for more than a
day opens no new alert, so an upgrade with long-dead services stays quiet. Each rule can be disabled in your copy of `rules.json`. A Critical alert reaches
people through a route that matches `severity: critical`; there is no default route.

Rolling back to a build before these templates needs their three rules and alerts deleted first, because an older build cannot read a rule row it does not know. The
statement is in the [deployment guide](https://github.com/PavellisLabs/Juice.Observability/blob/release/2.0/docs/deployment.md#service-down).

## Investigation

- An alert's page is titled with its rule's name and links to the rule.
- The alert's explanation and the inbox text use names and units, and show times in the viewer's time zone.
- Rule templates in the rules file show their conditions, their name, and why one is not offered.
- The Overview says it is waiting for first telemetry when no service has been seen.
- The Overview's health cards grey out under a stale banner when every health row is stale.
- Related changes are ranked on an alert's page, labelled as correlation, not diagnosis.

## Quickstart

`docker compose up` in the repository's `quickstart` folder starts the whole stack for trying the product, with no Keycloak, certificates or secrets to set up.
See the [quickstart]({{< ref "/observability/quickstart" >}}), which also lists the zero-code OpenTelemetry setup for .NET, Java, Node and Python.

## Notifications 0.2.x

Alerts are delivered by the embedded Juice.Notifications pipeline, now a stable 0.2 release pinned in the core with no prerelease left (0.2.1 on nuget.org and
npm), and the Console pins `@juice-js/notifications-admin` 0.2.2 for the admin pages. 2.0 removes the legacy 1.x webhooks, so the pipeline is the only way
the platform notifies; the 1.x data is covered under [Upgrading from 1.x]({{< ref "/observability/upgrading-from-1x" >}}#keeping-the-legacy-notification-data).

The full list is in the [2.0 release notes](https://github.com/PavellisLabs/Juice.Observability/blob/release/2.0/docs/release-notes-2.0.md).
