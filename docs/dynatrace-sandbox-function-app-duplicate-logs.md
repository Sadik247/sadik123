# Sandbox Function App Duplicate Logs in Dynatrace – Root Cause and Resolution

| | |
|---|---|
| **Environment** | Sandbox (Azure Function Apps) |
| **Dynatrace tenant** | vwt21794 |
| **Status** | ✅ Resolved – drop route active since 2 Dec 2026, 13:47 UTC |
| **Change type** | Dynatrace OpenPipeline (Logs): new pipeline + dynamic route |
| **Scope** | Sandbox function apps only (fbuat / other environments unchanged) |

---

## 1. Summary

Sandbox Azure Function App logs were arriving in Dynatrace twice: once through OpenTelemetry (OTel) from inside the app, and once through Azure diagnostics (Event Hub) from outside the app.

We kept the OTel copy (clean, trace-linked) and added an OpenPipeline dynamic route that drops the Azure console copy (`Host.Function.Console`) for sandbox function apps only. Azure host/platform logs (e.g. Service Bus errors) are still ingested, because they are only available through Azure diagnostics.

---

## 2. Problem

The same application log line appeared twice in Dynatrace, for example:

```
[LeaderElection:DbWatcher] Lease renewed successfully
```

| Copy | Ingest source (`dt.openpipeline.source`) | How it looks in Dynatrace |
|---|---|---|
| OTel | `/api/v2/otlp/v1/logs` | Clean log with `service.name`, `deployment.environment` (e.g. `sandbox-jamba-fcn`), trace ID |
| Azure diagnostics | `da-azure-eventhub` | Raw Azure JSON, `log.source = FunctionAppLogs`, category `Host.Function.Console` |

---

## 3. Root cause

`gx-package-logger` (our shared logger with the Dynatrace OTel bootstrap) writes every log line to **two places**:

### Path 1 – OTel (inside the app) – the path we want
1. The logger sends the line to the OTLP endpoint.
2. It goes to Dynatrace's OTLP logs API (`/api/v2/otlp/v1/logs`).
3. It is stored with `service.name`, `deployment.environment` and the trace ID.

Enabled by the function app settings in gx-shared-env (e.g. `functionapp/dp-sandbox-cu-fa-mark-sndbx-jamba-primary.json`): `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES`.

### Path 2 – Azure diagnostics (outside the app) – older path, set up by SRE
1. The logger also writes the same line to console output.
2. The Azure Functions host captures it as `FunctionAppLogs` (category `Host.Function.Console`).
3. The diagnostic setting sends it to Event Hub.
4. The Dynatrace Azure integration picks it up (`da-azure-eventhub`).
5. It is stored a second time as a raw Azure JSON log.

**Result:** every logger line from an OTel-enabled function app reached Dynatrace twice.

---

## 4. Investigation evidence

Matched Azure console lines against OTel logs on **message text + logger millisecond timestamp** (1-hour window, before the fix):

| Function app | Azure console lines | Same line also in OTel |
|---|---|---|
| mark-sndbx-jamba | 109 | 70 (64%) |
| mark-sndbx-cin | 104 | 72 (69%) |
| mark-sndbx-moes | 97 | 64 (66%) |
| mark-sndbx-aa | 79 | 46 (58%) |
| mark-sndbx-car | 75 | 46 (61%) |
| mark-sndbx-lotz | 24 | 23 (96%) |
| mark-snd-mca | 12 | 11 (92%) |

Overlap is a lower bound (strict timestamp matching).

Additional findings:
- No duplication **within** a single route (each record arrived once via one Event Hub namespace) – the duplication is OTel vs Azure.
- Host/platform log categories (e.g. `Microsoft.Azure.WebJobs.ServiceBus.Listeners.ServiceBusListener`) are written by the Functions host, **not** by our logger, so they exist **only** in the Azure path and must be kept.

### OTel rollout status at time of fix (sandbox)

| App type | Sending OTel | Not yet on new package |
|---|---|---|
| mark (`marketing`) | aa, car, cin, jamba, moes, lotz, mca | – |
| menu (`menu-worker`) | moes, mca | aa, car, cin, jamba, lotz |
| work (`gx-worker`) | mca | aa, ca, cin, jamba, moes, lotz |
| other | – | subs-snd-mca, dp-sandbox-cu-fa-1-primary |

---

## 5. Resolution – what was changed in Dynatrace

Location: **Settings → Process and contextualize → OpenPipeline → Logs**

The default pipeline (`logs:default`) is built-in and cannot be edited, so a dedicated drop pipeline plus a dynamic route were created.

### 5.1 Pipeline (Pipelines tab)

| Setting | Value |
|---|---|
| Name | `Sandbox FA – drop console duplicates` |
| Stage | Processing |
| Processor | **Drop record** |
| Processor matching condition | `true` (the route below already limits what reaches this pipeline) |

### 5.2 Dynamic route (Dynamic routing tab)

| Setting | Value |
|---|---|
| Name | `Sandbox FA console duplicates` |
| Target pipeline | `Sandbox FA – drop console duplicates` |
| Position | Above `Default route` (route 03 of 04; routes are evaluated top-down, first match wins) |
| Status | Enabled |

Matching condition:

```
dt.openpipeline.source == "da-azure-eventhub"
and log.source == "FunctionAppLogs"
and matchesPhrase(content, "Host.Function.Console")
and (matchesValue(azure.resource.name, "*sndbx*") or matchesValue(azure.resource.name, "*-snd-*") or matchesValue(azure.resource.name, "dp-sandbox-*"))
```

> **Note:** `contains()` is not supported in OpenPipeline matching conditions (error: "The function `contains()` isn't enabled"). Use `matchesPhrase()` or `matchesValue()` with wildcards instead.

### What the route drops / keeps

| Log type | Action |
|---|---|
| Sandbox function app console output (`Host.Function.Console`) via Azure Event Hub | ❌ Dropped |
| Sandbox function app OTel logs (`/api/v2/otlp/v1/logs`) | ✅ Kept |
| Sandbox function app host/platform logs (Service Bus, startup, runtime errors) | ✅ Kept |
| fbuat, dev, prod and all other environments | ✅ Not affected |

---

## 6. Validation (after the change)

Checked ~20 minutes after the route was saved:

| Check | Result |
|---|---|
| Sandbox console copies (`da-azure-eventhub`, `Host.Function.Console`) | ✅ Stopped – last record 13:46:56 UTC |
| Sandbox host/platform logs | ✅ Still arriving (~61k in 20 min) |
| Sandbox OTel logs | ✅ Still arriving (~6,200 in 20 min, ~3,170 per 10 min, unchanged) |
| Other environments | ✅ Unchanged |

The route shows **0% distribution** in the Dynamic routing list – this is expected; it matches a few hundred records per hour out of millions, which rounds to 0%.

---

## 7. Known impact / caveats

- **Function apps not yet on the new `gx-package-logger` (no OTel)** lose their console logs in Dynatrace until they are deployed with OTel enabled (~118 lines/hour at time of change). Their host/platform logs are still ingested.
- Dropped records are **not recoverable**. Logs already stored before the change are unaffected.
- Azure portal / Log Stream is unaffected – this change only affects what Dynatrace stores.

---

## 8. Rollback

Settings → OpenPipeline → Logs → **Dynamic routing** → disable (toggle off) or delete the route `Sandbox FA console duplicates`. Console logs flow into the default pipeline again within a few minutes.

---

## 9. Follow-ups

| # | Item | Owner |
|---|---|---|
| 1 | Deploy the latest `gx-package-logger` (OTel) to remaining sandbox function apps (menu, work, subs, fa-1) | Dev |
| 2 | Long-term: in `gx-package-logger`, stop writing info logs to console when the OTel exporter is active (or add an `"otel":true` marker) so no Dynatrace rule is needed per environment | Dev |
| 3 | Before rolling OTel to fbuat/prod, decide whether to extend the route to those environments | SRE |
| 4 | Fix Moes menu function Service Bus trigger: queue `webhook` requires sessions – set `isSessionsEnabled: true` (≈300k error logs/hour from `dp-sandbox-cu-fa-menu-sndbx-moes-primary` since ~30 Nov) | Dev |
| 5 | Reduce noisy `[LeaderElection:DbWatcher] Another instance is the leader, waiting...` (≈3,200/hour per brand via OTel) to debug level | Dev |

---

## 10. Useful DQL queries

**Confirm console copies are dropped (should return no sandbox apps):**
```
fetch logs, from: now()-15m
| filter dt.openpipeline.source == "da-azure-eventhub" and log.source == "FunctionAppLogs"
| filter matchesPhrase(content, "Host.Function.Console")
| summarize n = count(), last = max(timestamp), by:{azure.resource.name}
```

**OTel rollout tracker – which sandbox function apps send OTel:**
```
fetch logs, from: now()-1h
| filter dt.openpipeline.source == "/api/v2/otlp/v1/logs" and matchesValue(deployment.environment, "sandbox-*-fcn")
| summarize otel_logs = count(), by:{deployment.environment, service.name}
| sort deployment.environment, service.name
```

**Sandbox function app log volume by type:**
```
fetch logs, from: now()-1h
| filter dt.openpipeline.source == "da-azure-eventhub" and log.source == "FunctionAppLogs"
| filter matchesValue(azure.resource.name, "*sndbx*") or matchesValue(azure.resource.name, "*-snd-*") or matchesValue(azure.resource.name, "dp-sandbox-*")
| fieldsAdd console = matchesPhrase(content, "Host.Function.Console")
| summarize n = count(), by:{azure.resource.name, console}
```
