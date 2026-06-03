---
name: map-authoring-cli
description: >
  Create and manage Microsoft Fabric Map items (Business Events visualization and
  geospatial experiences) via Fabric REST API and `az rest`.
  Use when the user needs map item lifecycle operations, map definition authoring,
  or updates tied to Eventhouse/KQL-backed business event signals.
  Triggers: "create map", "business events map", "update map definition",
  "fabric map api", "map item deployment".
---

> **Update Check — ONCE PER SESSION (mandatory)**
> The first time this skill is used in a session, run the **check-updates** skill before proceeding.
> - **GitHub Copilot CLI / VS Code**: invoke the `check-updates` skill.
> - **Claude Code / Cowork / Cursor / Windsurf / Codex**: compare local vs remote package.json version.
> - Skip if the check was already performed earlier in this session.

> **CRITICAL NOTES**
> 1. To find the workspace details (including its ID) from workspace name: list all workspaces and, then, use JMESPath filtering
> 2. To find the item details (including its ID) from workspace ID, item type, and item name: list all items of that type in that workspace and, then, use JMESPath filtering

# map-authoring-cli — Map (Business Events) Authoring via CLI

## Table of Contents

| Task | Reference | Notes |
|---|---|---|
| Finding Workspaces and Items in Fabric | [COMMON-CLI.md § Finding Workspaces and Items in Fabric](../../common/COMMON-CLI.md#finding-workspaces-and-items-in-fabric) | **Mandatory** — read first |
| Authentication & Token Acquisition | [COMMON-CORE.md § Authentication & Token Acquisition](../../common/COMMON-CORE.md#authentication--token-acquisition) | Wrong audience = 401 |
| Fabric Control-Plane API via `az rest` | [COMMON-CLI.md § Fabric Control-Plane API via az rest](../../common/COMMON-CLI.md#fabric-control-plane-api-via-az-rest) | Always pass `--resource https://api.fabric.microsoft.com` |
| LRO Pattern | [COMMON-CLI.md § Long-Running Operations (LRO) Pattern](../../common/COMMON-CLI.md#long-running-operations-lro-pattern) | Create/updateDefinition can return 202 |
| Eventhouse Validation | [eventhouse-consumption-cli](../eventhouse-consumption-cli/SKILL.md) | Validate business event query before map updates |

---

## API Surface (Fabric v1)

- `POST /v1/workspaces/{workspaceId}/maps` (Create)
- `GET /v1/workspaces/{workspaceId}/maps` (List)
- `GET /v1/workspaces/{workspaceId}/maps/{mapId}` (Get)
- `PATCH /v1/workspaces/{workspaceId}/maps/{mapId}` (Update metadata)
- `DELETE /v1/workspaces/{workspaceId}/maps/{mapId}` (Delete)
- `POST /v1/workspaces/{workspaceId}/maps/{mapId}/getDefinition` (Get definition)
- `POST /v1/workspaces/{workspaceId}/maps/{mapId}/updateDefinition` (Update definition)

Definition notes:
- Main part path commonly uses `map.json`.
- Optional `.platform` can be provided during updateDefinition.
- Payloads are `InlineBase64`.

---

## LlmTelemetry Test Baseline (Business Event Source)

Use the same Eventhouse source to validate business event rows before map publication.

```bash
WS_ID="29f18537-b8ef-430a-bfa5-918ebbbfcb64"
KQL_DB_ID="832b5240-f84b-45ea-b5de-994ad75b8241"

QUERY_URI=$(az rest --method GET \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/kqlDatabases" \
  --resource "https://api.fabric.microsoft.com" \
  --query "value[?id=='${KQL_DB_ID}'].properties.queryServiceUri | [0]" -o tsv)

cat > /tmp/kql_body.json << 'EOF'
{"db":"rtininjakustodb","csl":"LlmTelemetry | where Timestamp > ago(1d) | project Timestamp, ServiceName, Region=tostring(Properties.Region), Severity=tostring(Properties.Severity) | take 100"}
EOF

az rest --method POST \
  --url "${QUERY_URI}/v1/rest/query" \
  --resource "https://kusto.kusto.windows.net" \
  --headers "Content-Type=application/json" \
  --body @/tmp/kql_body.json
```

---

## Create Map

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/maps" \
  --resource "https://api.fabric.microsoft.com" \
  --headers "Content-Type=application/json" \
  --body '{"displayName":"LlmTelemetry Business Events Map","description":"Business event map from LlmTelemetry"}'
```

## Create with Public Definition

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/maps" \
  --resource "https://api.fabric.microsoft.com" \
  --headers "Content-Type=application/json" \
  --body @create-map.json
```

Where `create-map.json` includes `definition.parts` with base64 `map.json` payload.

## Update Map Definition

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/maps/${MAP_ID}/updateDefinition?updateMetadata=true" \
  --resource "https://api.fabric.microsoft.com" \
  --headers "Content-Type=application/json" \
  --body @update-map-definition.json
```

---

## Must / Prefer / Avoid

### MUST DO

- Always base64-encode map definition parts before create/updateDefinition.
- Always validate event source columns (for category/geo dimensions) before publishing map visuals.
- Always use `Item.ReadWrite.All` and a contributor-capable workspace context.
- Always poll `Location` for 202 LRO responses.

### PREFER

- Prefer a reusable map definition template that parameterizes workspace/item IDs.
- Prefer stable field aliases in KQL (`project`) so map bindings remain durable.
- Prefer small incremental definition updates over large one-shot rewrites.

### AVOID

- Avoid assuming map schema from previous deployments without revalidating source query output.
- Avoid inlining large base64 blobs directly on the command line.
- Avoid updating metadata via `.platform` unless this is explicitly intended.

---

## Examples

- "Create a business events map from LlmTelemetry and publish via Map API."
- "Update map.json bindings after adding region normalization in KQL."
- "List all map items and remove stale test maps."

---

## Agent Integration Notes

- Use this skill for Map item lifecycle and definition updates.
- Pair with [eventhouse-consumption-cli](../eventhouse-consumption-cli/SKILL.md) to validate business-event source queries.
- Use [eventhouse-authoring-cli](../eventhouse-authoring-cli/SKILL.md) when source table/schema changes are required.
