# Dynatrace for AI

Skills from https://github.com/Dynatrace/dynatrace-for-ai (commit 5dbfd57, Apache-2.0) live in `.claude/skills/`.
The Dynatrace MCP server is configured in `.mcp.json` and reads `DT_ENVIRONMENT` and `DT_PLATFORM_TOKEN` from the environment.

Setup: `cp .env.example .env`, fill in tokens, then `set -a; source .env; set +a` before starting Claude Code.
Use the included `dt-*` skills for observability-related questions.

## Sandbox naming (brand → workload prefix → clusters)

All in namespace `sandbox`. Workloads are `<prefix>sandbox-v<N>-gx-<service>`.

| Brand | Prefix | Clusters (CU / EU) |
|---|---|---|
| Moes | none (`sandbox-v1-gx-*`) | dp-sandbox-cu-aks-1-primary / dp-sandbox-eu-aks-1-secondary |
| Jamba | `jamba-` | dp-sandbox-cu-aks-2-primary / dp-sandbox-eu-aks-2-secondary |
| AA | `aa-` | dp-sandbox-cu-aks-5-primary / dp-sandbox-eu-aks-5-secondary |
| Cinnabon | `cn-` | dp-sandbox-cu-aks-6-primary / dp-sandbox-eu-aks-6-secondary |
| CA | `ca-` | dp-sandbox-cu-aks-7-primary / dp-sandbox-eu-aks-7-secondary |
| Lotz | `lotz-` | dp-snd-lotz-cu-aks-1-primary / dp-snd-lotz-eu-aks-1-secondary |
| MCA (seen, not confirmed) | `mca-` | dp-snd-mca-cu-aks-1-primary / dp-snd-mca-eu-aks-1-secondary |

App logs from services using the shared JSON logger start with `{"level":` and contain `"message"`; startup-only output (OneAgent bootstrap, `[Nest] ...`) does not count as working logs.
