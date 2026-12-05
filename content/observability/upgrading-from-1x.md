---
title: "Upgrading from 1.x"
menuTitle: "Upgrading from 1.x"
date: 2026-12-06T10:00:00+07:00
draft: false
weight: 3
---

#### Quick access
- [Before you start](#before-you-start)
- [Moving to a tenant Id](#moving-to-a-tenant-id)
- [The unspecified environment](#the-unspecified-environment)
- [Keeping the legacy notification data](#keeping-the-legacy-notification-data)

The database upgrades itself on start. 2.0 drops the legacy notification tables, so rolling back means restoring the backup taken before: a 1.x build
cannot run on an upgraded database. The full steps are in the
[deployment guide](https://github.com/PavellisLabs/Juice.Observability/blob/release/2.0/docs/deployment.md#upgrading-from-1x-to-20).

## Before you start

- Take a backup (`scripts/backup.sh` and `scripts/backup-telemetry.sh`).
- Run `scripts/init.sh` (or `scripts/integration-token.sh init`) **before** `docker compose up`. 2.0 mounts `secrets/integration-otlp-tokens` into the
  Collector as a file; without it Docker creates a directory at that path and the Collector does not start.
- Without the private modules, use the core image and remove `Agents:Enabled`, or the host refuses to start. With them, use a distribution image: each module's
  first migration adopts the 1.x tables, and enrolled agents reconnect with no re-enrolment.

## Moving to a tenant Id

A deployment installed before the tenant pattern names its tenant (`local-dev`, say). The pattern makes the tenant its Id, a GUID that does not depend on the
name, and the API refuses a name as `Platform:TenantKey`. Every default 1.x install therefore moves once, before 2.0 runs:

1. **Back up:** `scripts/backup.sh` and `scripts/backup-telemetry.sh`.
2. **In `.env`:** set `JUICE_PLATFORM_PREVIOUS_TENANT_ID` to the old name, and `JUICE_PLATFORM_TENANT_ID` to the tenant's Id.
3. **Keycloak:** the platform's clients issue `platform_tenant` from `JUICE_PLATFORM_TENANT_ID`, so update the shared Keycloak's realm the same way. A token
   still naming the old tenant gets 403 until then.
4. **Restart:** `docker compose up -d`, every API replica together. A replica still running with the old name finds no tenant once the rename lands. The
   Collector stamps the Id from now on, and the API renames the tenant at start: it is the same row, so every rule, SLO, alert and audit record stays, and
   the rename is recorded as `tenant.rekey`.
5. **Rewrite the stamped telemetry, right after the restart:** `scripts/rekey-tenant.sh <old name> <Id>` rewrites the telemetry stamped with the old name,
   on every table that carries the stamp.
   - Until it has run, the workers (rules, health, discovery) see no history under the Id: rules may fire on missing data, and services may look
     silent. On a large deployment, turn the workers off until it is done.
   - **Traces, logs and metrics reappear when it finishes**, so run it right after the restart.
   - A second run finds nothing to do.
6. **Agents:** an agent that holds the old tenant is told the new one by the agents module, whose guide also says when
   `JUICE_PLATFORM_PREVIOUS_TENANT_ID` can go.
7. **Backups taken before the move** still carry the old name. Restore one, then run `rekey-tenant.sh` again.

## The unspecified environment

Telemetry from a host that does not send `deployment.environment.name` is filed under an environment called `unspecified`. After upgrading, that
environment appears in the list if your hosts send such telemetry. Set `deployment.environment.name` (the older `deployment.environment` is not read) to
file it under a real environment.

## Keeping the legacy notification data

The migration `RemoveLegacyNotifications` drops `webhook_endpoints`, `webhook_allowlist`, `webhook_deliveries`, `webhook_attempts` and `alert_escalations`,
and an escalation policy's `steps` and `stop_on_acknowledge`, and copies none of it into the pipeline. With the modules, a 1.x escalation policy therefore
arrives without its steps. To keep the data, export it before upgrading, in `deploy/local` with the 1.x stack running:

```bash
for t in webhook_endpoints webhook_allowlist webhook_deliveries webhook_attempts alert_escalations escalation_policies; do
  docker compose exec -T postgres psql -U juice -d juice_observability -c "\copy public.$t TO STDOUT WITH (FORMAT csv, HEADER)" > "1x-$t.csv"
done
```

Then re-create what you still need in the provisioning file, or on the Notifications admin pages:

- Each row of `webhook_endpoints` becomes an integration with a target, and routes to that target. A webhook's `url` is the target's `address`; a Slack or Teams
  `url` is itself a secret, so it goes in an environment variable named by `addressRef`. `secret_ref` is already `env:NAME` or `file:/path` and carries over as
  `secretRef`. A route's `match` takes `events` as `type` (`alert.firing` becomes `observability.alert.firing`), and `rule_keys` and `environments` as the `rule`
  and `environment` labels; one route per severity from `minimum_severity` up.
- Each row of `webhook_allowlist` (`destination`, `ports`) is an `allowlist` entry.
- `webhook_deliveries`, `webhook_attempts` and `alert_escalations` are history and running state: keep the files as the record; nothing re-creates them.

1.x stored no signing secret, only the reference, so the files hold none. Treat them as private all the same: a Slack or Teams `url`, `recipients` and the
deliveries' `payload` are in them.
