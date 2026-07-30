---
name: coordinator-progress
trigger:
  type: keyword
  keywords:
    - progress
    - update
    - status
    - milestone
    - reporting
---

# Report Progress to Coordinator

Use this endpoint to report work progress at meaningful milestones (not every
trivial step). The Coordinator posts a Jira comment with your progress update.

## Endpoint

```
POST /api/v1/agent-events/progress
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
    "status": "Added baseline tests for the new module",
    "details": "Created test file with 5 test cases covering happy path and edge cases. All passing.",
    "progress_percent": 40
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
| `data` | Yes | `object` | Progress payload |
| `data.status` | Yes | `string` | One-line progress summary (e.g., `"Added tests for auth module"`) |
| `data.details` | No | `string` | Longer description of what was done |
| `data.progress_percent` | No | `number` | Optional percentage (0-100) estimate of task completion |

## How the Coordinator Uses This

The Coordinator builds a Jira comment from your status and details. If
`progress_percent` is provided, it includes it in the comment header:

```
**Progress:** Added tests for auth module (40%)

Created test file with 5 test cases covering happy path and edge cases.
```

## Response

```json
{
  "status": "success",
  "message": "Progress recorded for ABC-123",
  "data": { "issueKey": "ABC-123", "conversationId": "conv-abc" }
}
```

## When to Report Progress

- After completing a logical chunk of work (a file, a module, a test suite)
- After running validation and getting results
- When you reach a checkpoint or milestone
- When you want to document a design decision

## curl Example

```bash
curl -s -X POST "${COORDINATOR_URL}/api/v1/agent-events/progress" \
  -H "Authorization: Bearer ${COORDINATOR_AGENT_SHARED_SECRET}" \
  -H "Content-Type: application/json" \
  -d '{
    "schema_version": "1.0",
    "issue_key": "ABC-123",
    "conversation_id": "'${CONVERSATION_ID}'",
    "message_id": "'$(uuidgen)'",
    "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'",
    "data": {
      "status": "Added baseline tests for the new module",
      "details": "Created test file with 5 test cases. All passing.",
      "progress_percent": 40
    }
  }'
```