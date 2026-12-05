+++
title = "Pavellis Observability"
date = 2026-12-06T10:00:00+07:00
weight = 6
chapter = true
pre = "<b>6. </b>"
draft = false
+++

Pavellis Observability turns OpenTelemetry from any application into a resource model, health, rules, alerts and investigation workflows. It is
OpenTelemetry-native, and it also reads Prometheus targets that the same Collector scrapes. It runs on your own infrastructure.

The **public core** is MIT-licensed and holds what one site needs to collect telemetry, see health, be alerted and stay secure, offline: OTLP ingest
through the Collector, discovery and the resource model, health, topology, rules and alerts, silences, basic incidents, change events and the timeline,
notifications (signed webhook and email), trace, log and metric search, the Console, and the security basics. Features that add analysis, automation,
scale or convenience are modules in private editions.

The source is at [PavellisLabs/Juice.Observability](https://github.com/PavellisLabs/Juice.Observability/tree/release/2.0).

### In this section

- [Quickstart]({{< ref "/observability/quickstart" >}}): run the stack with `docker compose up` and send your own application's telemetry.
- [What's new in 2.0]({{< ref "/observability/whatsnew-2.0" >}}): the editions, the new alerts, the investigation changes and the Notifications pin.
- [Upgrading from 1.x]({{< ref "/observability/upgrading-from-1x" >}}): the tenant move, the `unspecified` environment and the legacy notification tables.

Package, image and repository names keep their identifiers: `Juice.Observability.*`, `@juice-js/observability` and
`ghcr.io/pavellislabs/juice-observability`.
