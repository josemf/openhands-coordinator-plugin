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
  "summary": "Brief one-line summary of progress",
  "details": "Optional longer description of what was done",
  "current_phase": "implementation",
  "files_touched": [
    {
      "path": "src/services/example.ts",
      "change_type": "modified"
    }
  ],
  "validation": [
    {
      "command": "yarn test",
      "status": "passed",
      "summary": "All 218 tests pass"
    }
  ]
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
| `summary` | Yes | `string` | One-line progress summary |
| `details` | No | `string` | Longer description of work done |
| `current_phase` | No | `string` | Phase: `"investigation"`, `"implementation"`, `"testing"`, `"review"` |
| `files_touched` | No | `array` | List of `{path, change_type}` objects |
| `validation` | No | `array` | List of `{command, status, summary}` objects |

## Response

```json
{
  "accepted": true,
  "jira_comment_id": "10010",
  "coordinator_event_id": "evt_123"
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
    "summary": "Added baseline tests for the new module",
    "details": "Created test file with 5 test cases covering the happy path and edge cases",
    "current_phase": "implementation",
    "files_touched": [{"path": "test/module.test.ts", "change_type": "added"}],
    "validation": [{"command": "yarn test", "status": "passed", "summary": "5 tests pass"}]
  }'
```