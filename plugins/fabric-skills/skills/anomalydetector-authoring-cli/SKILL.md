---
name: anomalydetector-authoring-cli
description: >
  Create and manage Microsoft Fabric Anomaly Detector items via Fabric REST API and `az rest`.
  Use when the user wants to create anomaly detectors, update detector definitions, connect
  detectors to Eventhouse/KQL data, or operationalize anomaly monitoring for real-time scenarios.
  Triggers: "create anomaly detector", "update anomaly detector", "fabric anomaly detection",
  "anomaly detector definition", "monitor anomalies in kql".
---

> **Update Check — ONCE PER SESSION (mandatory)**
> The first time this skill is used in a session, run the **check-updates** skill before proceeding.
> - **GitHub Copilot CLI / VS Code**: invoke the `check-updates` skill.
> - **Claude Code / Cowork / Cursor / Windsurf / Codex**: compare local vs remote package.json version.
> - Skip if the check was already performed earlier in this session.

> **CRITICAL NOTES**
> 1. To find the workspace details (including its ID) from workspace name: list all workspaces and, then, use JMESPath filtering
> 2. To find the item details (including its ID) from workspace ID, item type, and item name: list all items of that type in that workspace and, then, use JMESPath filtering

# anomalydetector-authoring-cli — Anomaly Detector Authoring via CLI

## Table of Contents

| Task | Reference | Notes |
|---|---|---|
| Finding Workspaces and Items in Fabric | [COMMON-CLI.md § Finding Workspaces and Items in Fabric](../../common/COMMON-CLI.md#finding-workspaces-and-items-in-fabric) | **Mandatory** — read first |
| Authentication & Token Acquisition | [COMMON-CORE.md § Authentication & Token Acquisition](../../common/COMMON-CORE.md#authentication--token-acquisition) | Wrong audience = 401 |
| Fabric Control-Plane API via `az rest` | [COMMON-CLI.md § Fabric Control-Plane API via az rest](../../common/COMMON-CLI.md#fabric-control-plane-api-via-az-rest) | Always pass `--resource https://api.fabric.microsoft.com` |
| LRO Pattern | [COMMON-CLI.md § Long-Running Operations (LRO) Pattern](../../common/COMMON-CLI.md#long-running-operations-lro-pattern) | Create/updateDefinition can return 202 |
| Eventhouse Authoring Support | [eventhouse-authoring-cli](../eventhouse-authoring-cli/SKILL.md) | Use for KQL table prep and ingestion |

---

## API Surface (Fabric v1)

- `POST /v1/workspaces/{workspaceId}/anomalyDetectors` (Create)
- `GET /v1/workspaces/{workspaceId}/anomalyDetectors` (List)
- `GET /v1/workspaces/{workspaceId}/anomalyDetectors/{anomalyDetectorId}` (Get)
- `PATCH /v1/workspaces/{workspaceId}/anomalyDetectors/{anomalyDetectorId}` (Update metadata)
- `DELETE /v1/workspaces/{workspaceId}/anomalyDetectors/{anomalyDetectorId}` (Delete)
- `POST /v1/workspaces/{workspaceId}/anomalyDetectors/{anomalyDetectorId}/getDefinition` (Get definition)
- `POST /v1/workspaces/{workspaceId}/anomalyDetectors/{anomalyDetectorId}/updateDefinition` (Update definition)

Definition shape:
- `definition.format` = `AnomalyDetectorV1`
- `definition.parts[]` payloads are `InlineBase64`
- Common part names include `Configurations.json` and optional `.platform`

---

## LlmTelemetry Test Baseline (Eventhouse)

Use this baseline to validate the source data before creating detector definitions.

```bash
# Provided sample context
WS_ID="29f18537-b8ef-430a-bfa5-918ebbbfcb64"
KQL_DB_ID="832b5240-f84b-45ea-b5de-994ad75b8241"
TABLE_NAME="LlmTelemetry"

# Discover query URI for the KQL database by id
QUERY_URI=$(az rest --method GET \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/kqlDatabases" \
  --resource "https://api.fabric.microsoft.com" \
  --query "value[?id=='${KQL_DB_ID}'].properties.queryServiceUri | [0]" -o tsv)

# Validate table has recent rows
cat > /tmp/kql_body.json << 'EOF'
{"db":"rtininjakustodb","csl":"LlmTelemetry | where Timestamp > ago(1d) | take 20"}
EOF

az rest --method POST \
  --url "${QUERY_URI}/v1/rest/query" \
  --resource "https://kusto.kusto.windows.net" \
  --headers "Content-Type=application/json" \
  --body @/tmp/kql_body.json
```

---

## Create Detector

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/anomalyDetectors" \
  --resource "https://api.fabric.microsoft.com" \
  --headers "Content-Type=application/json" \
  --body '{"displayName":"LlmTelemetryAnomalyDetector","description":"Detect anomalies from LlmTelemetry"}'
```

## Create Detector with Definition

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/anomalyDetectors" \
  --resource "https://api.fabric.microsoft.com" \
  --headers "Content-Type=application/json" \
  --body @create-anomalydetector.json
```

Where `create-anomalydetector.json` contains:
- `displayName`
- `description`
- `definition.format: "AnomalyDetectorV1"`
- `definition.parts[]` with base64 payload(s)

---

## Update Definition

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/anomalyDetectors/${ANOMALY_DETECTOR_ID}/updateDefinition?updateMetadata=true" \
  --resource "https://api.fabric.microsoft.com" \
  --headers "Content-Type=application/json" \
  --body @update-anomalydetector-definition.json
```

---

## Must / Prefer / Avoid

### MUST DO

- Always use `--resource https://api.fabric.microsoft.com` for Fabric Items REST calls.
- Always base64-encode every `definition.parts[].payload`.
- Always validate source data shape in Eventhouse first (timestamp + measure columns).
- Always handle 202 LRO responses by polling the `Location` header.

### PREFER

- Prefer creating definitions from checked-in JSON templates over inline shell JSON.
- Prefer idempotent upstream KQL table setup via `eventhouse-authoring-cli`.
- Prefer keeping `.platform` in definition updates only when metadata sync is intentional.

### AVOID

- Avoid hardcoding workspace/item IDs when name resolution is available.
- Avoid using stale schema assumptions without a preflight query on `LlmTelemetry`.
- Avoid pushing malformed base64 payloads from shell-escaped inline JSON.

---

## Examples

- "Create an anomaly detector that watches LlmTelemetry latency spikes from the existing Eventhouse source."
- "Update detector definition to tune sensitivity and republish." 
- "List all anomaly detectors in a workspace and delete deprecated ones."

---

## Agent Integration Notes

- Use this skill for lifecycle and definition authoring of Anomaly Detector items.
- Delegate KQL data prep/validation to [eventhouse-authoring-cli](../eventhouse-authoring-cli/SKILL.md).
- For read-only inspection scenarios, use API list/get operations without updateDefinition.
