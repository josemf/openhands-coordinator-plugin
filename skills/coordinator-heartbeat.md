---
name: coordinator-heartbeat
trigger:
  type: keyword
  keywords:
    - heartbeat
    - still working
    - alive
    - keep alive
    - ping
---

# Send Heartbeat to Coordinator

Send a periodic heartbeat to let the Coordinator know you are still working.
The Coordinator uses heartbeats to detect stalled conversations.

**Send a heartbeat at least every 5 minutes while actively working.**

## Endpoint

```
POST /api/v1/agent-events/heartbeat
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
  "state": {
    "status": "working",
    "current_activity": "Brief description of what you are currently doing",
    "estimated_next_update_minutes": 10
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
| `state` | Yes | `object` | Current agent state |
| `state.status` | Yes | `string` | `"working"`, `"idle"`, or `"paused"` |
| `state.current_activity` | No | `string` | What you're currently doing |
| `state.estimated_next_update_minutes` | No | `number` | When you expect to send the next meaningful update |

## Response

```json
{
  "accepted": true,
  "server_time": "2026-07-30T14:00:01Z"
}
```

## Timing Guidelines

- **Normal operation**: Every 5 minutes
- **Long-running test**: Every 10 minutes (tests take time)
- **About to pause**: Send one final heartbeat before pausing
- **Resuming work**: Send a heartbeat when you resume

## curl Example

```bash
curl -s -X POST "${COORDINATOR_URL}/api/v1/agent-events/heartbeat" \
  -H "Authorization: Bearer ${COORDINATOR_AGENT_SHARED_SECRET}" \
  -H "Content-Type: application/json" \
  -d '{
    "schema_version": "1.0",
    "issue_key": "ABC-123",
    "conversation_id": "'${CONVERSATION_ID}'",
    "message_id": "'$(uuidgen)'",
    "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'",
    "state": {
      "status": "working",
      "current_activity": "Running validation tests",
      "estimated_next_update_minutes": 10
    }
  }'
```