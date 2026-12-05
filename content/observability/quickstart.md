---
title: "Quickstart"
menuTitle: "Quickstart"
date: 2026-12-06T10:00:00+07:00
draft: false
weight: 1
---

Try Pavellis Observability on one machine. This stack is for trying the product only: its credentials are fixed and public, OTLP is plaintext and Keycloak
runs in dev mode. Every port is bound to 127.0.0.1. Never deploy it; for a real site use the
[deployment guide](https://github.com/PavellisLabs/Juice.Observability/blob/release/2.0/docs/deployment.md).

## Start the stack

Needs Docker with Compose 2.24 or later. No Keycloak, certificates or secrets to set up.

```bash
git clone -b release/2.0 https://github.com/PavellisLabs/Juice.Observability && cd Juice.Observability/quickstart
docker compose up
```

The first start pulls about 5 GB and builds the API image from source: 10-20 minutes depending on bandwidth, about 4 when the images are cached. When the
stack is healthy it prints `Console http://localhost:18180  login demo / demo  (DEMO ONLY)`. Open it and sign in. The demo service `sample-orders` is listed
in Services about two minutes after the start. Stop with Ctrl+C, then `docker compose down -v`, which also removes all data.

## Send your own application's telemetry

In the shell that starts your app, set the OTLP environment (replace the two `<...>` values and `service.version`):

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:18318
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer%20demo-only-otlp-token"
export OTEL_SERVICE_NAME=<your-service>
export OTEL_RESOURCE_ATTRIBUTES=service.namespace=<your-app>,deployment.environment.name=local,service.version=1.0.0
```

The protocol line is required: only the HTTP receiver is published, and the Python SDK defaults to `grpc`. Write `deployment.environment.name` exactly so; the
older `deployment.environment` is not read. Then start your app with its OpenTelemetry agent. No code change is needed. Your service is listed in Services
about two minutes after its first span, under the environment `local`.

**.NET** (Linux and macOS): download `otel-dotnet-auto-install.sh` from the OpenTelemetry .NET instrumentation release and follow the
[official instructions](https://opentelemetry.io/docs/zero-code/dotnet/), which verify the download.

```bash
VERSION=v1.20.0 sh ./otel-dotnet-auto-install.sh
. $HOME/.otel-dotnet-auto/instrument.sh
dotnet MyApp.dll
```

**Java** (Java 8+):

```bash
curl -sSfLO https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v2.34.0/opentelemetry-javaagent.jar
java -javaagent:opentelemetry-javaagent.jar -jar myapp.jar
```

**Node**:

```bash
npm i @opentelemetry/api @opentelemetry/auto-instrumentations-node
export NODE_OPTIONS="--require @opentelemetry/auto-instrumentations-node/register"
node app.js
```

**Python**:

```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp && opentelemetry-bootstrap -a install
opentelemetry-instrument python app.py
```

Inside a container on Docker Desktop, use `http://host.docker.internal:18318` as the endpoint. A service that sends only metrics is found on the slower metric
discovery cycle (5 minutes by default).

## What your telemetry needs

| Attribute | Level | Without it |
|---|---|---|
| `service.name` | required | the telemetry belongs to no service |
| `deployment.environment.name` | recommended | the environment is `unspecified` |
| `service.namespace` | recommended | the service is grouped in the application `default` |

The full README, with the version notes, the Juice .NET path and the container networking details, is at
[PavellisLabs/Juice.Observability](https://github.com/PavellisLabs/Juice.Observability/blob/release/2.0/README.md#quickstart).
