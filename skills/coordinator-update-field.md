---
name: coordinator-update-field
trigger:
  type: keyword
  keywords:
    - update field
    - update jira field
    - set field
    - field update
---

# Request Jira Field Update from Coordinator

Use this endpoint to request updates to allowed Jira custom fields. The
Coordinator validates requested fields against an allowlist and applies
the updates through Jira.

## Endpoint

```
POST /api/v1/agent-events/update-field
```

## Required Headers

```
Authorization: Bearer <coordinator_token>
Content-Type: application/json
```

## Request Body

```json
{
  "schema_version": "1.0",
  "issue_key": "ABC-123",
  "conversation_id": "conv-abc",
  "message_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2026-07-30T14:00:00Z",
  "data": {
    "updates": {
      "branch": "ABC-123-feature-branch",
      "pr_url": "https://github.com/org/repo/pull/123"
    }
  }
}
```

### Field Reference

| Field | Required | Type | Description |
|---|---|---|---|
| `schema_version` | Yes | `string` | `"1.0"` |
| `issue_key` | Yes | `string` | Jira issue key |
| `conversation_id` | Yes | `string` | This conversation ID |
| `message_id` | Yes | `string` | UUID for this message |
| `timestamp` | Yes | `string` | ISO 8601 timestamp |
| `data` | Yes | `object` | Update payload |
| `data.updates` | **Yes** | `object` | Flat key-value map of field name → value |

**Note:** `data.updates` is a flat key-value map, **not** an array of
`{field, value}` objects. Each key is the field's internal name, each value
is the value to set.

## Allowed Fields

Only these fields can be updated by the agent:

| Field | Description | Example value |
|---|---|---|
| `branch` | Git branch name for this task | `"ABC-123-feature-branch"` |
| `pr_url` | Pull request URL | `"https://github.com/org/repo/pull/123"` |
| `implementation_evidence` | Implementation evidence (Markdown) | `"Added tests for..."` |
| `validation_evidence` | Validation evidence (Markdown) | `"All tests pass. Lint clean."` |
| `files_changed` | List of changed files (Markdown) | `"- test/timeout.test.ts (added)\n- src/timeout.ts (added)"` |

Any field not in this list will be rejected. The Coordinator returns which
fields were rejected in the response.

## Response

### All fields accepted

```json
{
  "status": "success",
  "message": "Updated 2 field(s) on ABC-123",
  "data": {
    "issueKey": "ABC-123",
    "updatedFields": ["branch", "pr_url"]
  }
}
```

### Some fields rejected

```json
{
  "status": "success",
  "message": "Updated 1 field(s) on ABC-123, 1 field(s) rejected",
  "data": {
    "issueKey": "ABC-123",
    "updatedFields": ["branch"],
    "rejectedFields": ["unknown_field"]
  }
}
```

### All fields rejected

```json
{
  "status": "error",
  "message": "None of the requested fields are allowed for agent updates. Rejected fields: bad_field. Allowed fields: branch, pr_url, implementation_evidence, validation_evidence, files_changed"
}
```

## When to Use

- After creating a branch for the task, set `branch`
- After opening a pull request, set `pr_url`
- When you want to update evidence mid-implementation without marking complete

**Note:** For task completion, prefer `POST /api/v1/agent-events/complete` which
handles evidence fields, labels, transitions, and architect assignment in one call.

## curl Example

```bash
curl -s -X POST "${COORDINATOR_URL}/api/v1/agent-events/update-field" \
  -H "Authorization: Bearer ${COORDINATOR_AGENT_SHARED_SECRET}" \
  -H "Content-Type: application/json" \
  -d '{
    "schema_version": "1.0",
    "issue_key": "ABC-123",
    "conversation_id": "'${CONVERSATION_ID}'",
    "message_id": "'$(uuidgen)'",
    "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'",
    "data": {
      "updates": {
        "branch": "ABC-123-feature-branch",
        "pr_url": "https://github.com/org/repo/pull/123"
      }
    }
  }'
```