---
name: kqldashboard-authoring-cli
description: >
  Create and manage Microsoft Fabric KQL Dashboard (Real-Time Dashboard) items via
  Fabric REST API and `az rest`. Use when the user needs dashboard lifecycle operations,
  definition authoring, or dashboard deployment tied to Eventhouse/KQL data.
  Triggers: "create real time dashboard", "create kql dashboard", "update kql dashboard definition",
  "deploy realtime dashboard", "dashboard from kql".
---

> **Update Check — ONCE PER SESSION (mandatory)**
> The first time this skill is used in a session, run the **check-updates** skill before proceeding.
> - **GitHub Copilot CLI / VS Code**: invoke the `check-updates` skill.
> - **Claude Code / Cowork / Cursor / Windsurf / Codex**: compare local vs remote package.json version.
> - Skip if the check was already performed earlier in this session.

> **CRITICAL NOTES**
> 1. To find the workspace details (including its ID) from workspace name: list all workspaces and, then, use JMESPath filtering
> 2. To find the item details (including its ID) from workspace ID, item type, and item name: list all items of that type in that workspace and, then, use JMESPath filtering

# kqldashboard-authoring-cli — KQL Dashboard (Real-Time Dashboard) Authoring via CLI

## Table of Contents

| Task | Reference | Notes |
|---|---|---|
| Finding Workspaces and Items in Fabric | [COMMON-CLI.md § Finding Workspaces and Items in Fabric](../../common/COMMON-CLI.md#finding-workspaces-and-items-in-fabric) | **Mandatory** — read first |
| Authentication & Token Acquisition | [COMMON-CORE.md § Authentication & Token Acquisition](../../common/COMMON-CORE.md#authentication--token-acquisition) | Wrong audience = 401 |
| Fabric Control-Plane API via `az rest` | [COMMON-CLI.md § Fabric Control-Plane API via az rest](../../common/COMMON-CLI.md#fabric-control-plane-api-via-az-rest) | Always pass `--resource https://api.fabric.microsoft.com` |
| LRO Pattern | [COMMON-CLI.md § Long-Running Operations (LRO) Pattern](../../common/COMMON-CLI.md#long-running-operations-lro-pattern) | Create/updateDefinition can return 202 |
| Eventhouse Source Validation | [eventhouse-consumption-cli](../eventhouse-consumption-cli/SKILL.md) | Validate KQL queries before dashboard publish |

---

## API Surface (Fabric v1)

- `POST /v1/workspaces/{workspaceId}/kqlDashboards` (Create)
- `GET /v1/workspaces/{workspaceId}/kqlDashboards` (List)
- `GET /v1/workspaces/{workspaceId}/kqlDashboards/{kqlDashboardId}` (Get)
- `PATCH /v1/workspaces/{workspaceId}/kqlDashboards/{kqlDashboardId}` (Update metadata)
- `DELETE /v1/workspaces/{workspaceId}/kqlDashboards/{kqlDashboardId}` (Delete)
- `POST /v1/workspaces/{workspaceId}/kqlDashboards/{kqlDashboardId}/getDefinition` (Get definition)
- `POST /v1/workspaces/{workspaceId}/kqlDashboards/{kqlDashboardId}/updateDefinition` (Update definition)

Definition notes:
- Main part path commonly uses `RealTimeDashboard.json`.
- Optional `.platform` part can be included for metadata updates.
- Payloads use `InlineBase64`.

---

## LlmTelemetry Test Baseline (Eventhouse)

Use the existing sample source to validate dashboard query blocks before deployment.

```bash
WS_ID="29f18537-b8ef-430a-bfa5-918ebbbfcb64"
KQL_DB_ID="832b5240-f84b-45ea-b5de-994ad75b8241"

QUERY_URI=$(az rest --method GET \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/kqlDatabases" \
  --resource "https://api.fabric.microsoft.com" \
  --query "value[?id=='${KQL_DB_ID}'].properties.queryServiceUri | [0]" -o tsv)

cat > /tmp/kql_body.json << 'EOF'
{"db":"rtininjakustodb","csl":"LlmTelemetry | summarize count() by bin(Timestamp, 5m) | take 100"}
EOF

az rest --method POST \
  --url "${QUERY_URI}/v1/rest/query" \
  --resource "https://kusto.kusto.windows.net" \
  --headers "Content-Type=application/json" \
  --body @/tmp/kql_body.json
```

---

## Create KQL Dashboard

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/kqlDashboards" \
  --resource "https://api.fabric.microsoft.com" \
  --headers "Content-Type=application/json" \
  --body '{"displayName":"LlmTelemetry RT Dashboard","description":"Real-time dashboard over LlmTelemetry"}'
```

## Create with Definition

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/kqlDashboards" \
  --resource "https://api.fabric.microsoft.com" \
  --headers "Content-Type=application/json" \
  --body @create-kqldashboard.json
```

Where `create-kqldashboard.json` contains `definition.parts` with base64 `RealTimeDashboard.json` payload.

## Update Definition

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/${WS_ID}/kqlDashboards/${KQL_DASHBOARD_ID}/updateDefinition?updateMetadata=true" \
  --resource "https://api.fabric.microsoft.com" \
  --headers "Content-Type=application/json" \
  --body @update-kqldashboard-definition.json
```

---

## Must / Prefer / Avoid

### MUST DO

- Always validate KQL query blocks against Eventhouse before embedding them in dashboard definition.
- Always base64-encode `RealTimeDashboard.json` payload before create/update definition.
- Always use `KQLDashboard.ReadWrite.All` or `Item.ReadWrite.All` delegated scope.
- Always poll LRO responses when create/updateDefinition returns 202.

### PREFER

- Prefer storing dashboard JSON in source control for repeatable deployments.
- Prefer stable query parameters instead of hardcoded time windows in tiles.
- Prefer explicit `updateMetadata=true` only when `.platform` should overwrite item metadata.

### AVOID

- Avoid editing large dashboard JSON inline in shell command strings.
- Avoid publishing dashboards before confirming source table/column names.
- Avoid assuming one workspace has the same KQL database IDs as another.

---

## Examples

- "Create a real-time dashboard using LlmTelemetry in the existing Eventhouse database."
- "Update tile queries and republish RealTimeDashboard.json via updateDefinition."
- "List and clean up old KQL dashboards in this workspace."

---

## Agent Integration Notes

- Use this skill for KQL Dashboard item lifecycle and definition deployments.
- Pair with [eventhouse-consumption-cli](../eventhouse-consumption-cli/SKILL.md) to validate query semantics.
- For KQL table/schema changes, switch to [eventhouse-authoring-cli](../eventhouse-authoring-cli/SKILL.md).
