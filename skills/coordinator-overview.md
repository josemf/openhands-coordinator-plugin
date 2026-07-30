---
name: coordinator-overview
trigger:
  type: keyword
  keywords:
    - coordinator
    - jira
    - report
    - agent events
---

# Agent Coordinator API Overview

You are working on a Jira task assigned through the **Agent Coordinator**. All Jira
updates must go through the Coordinator API — never access Jira directly.

## Base URL

The Coordinator runs on the Docker host, reachable from inside the sandbox at:

```
http://host.docker.internal:5557
```

## Authentication

Every request requires a Bearer token in the `Authorization` header:

```
Authorization: Bearer <coordinator_token>
```

The token is provided as the `COORDINATOR_AGENT_SHARED_SECRET` secret. It is
injected into your sandbox environment automatically.

## Common Request Fields

Every agent event payload must include these fields:

| Field | Type | Description |
|---|---|---|
| `schema_version` | `string` | Always `"1.0"` |
| `issue_key` | `string` | The Jira issue key (e.g., `"ABC-123"`) |
| `conversation_id` | `string` | This OpenHands conversation ID |
| `message_id` | `string` | A unique UUID you generate for each message |
| `timestamp` | `string` | ISO 8601 timestamp (e.g., `"2026-07-30T14:00:00Z"`) |

## Available Endpoints

| Endpoint | When to Use |
|---|---|
| `POST /api/v1/agent-events/progress` | Report work progress at meaningful milestones |
| `POST /api/v1/agent-events/blocked` | Report a blocker that prevents you from proceeding |
| `POST /api/v1/agent-events/complete` | Report task completion with evidence |
| `POST /api/v1/agent-events/heartbeat` | Send periodic keep-alive (every 5 minutes) |
| `POST /api/v1/agent-events/update-field` | Request a Jira field update |

## Rules

- **Never** access Jira directly. You don't have Jira credentials.
- **Never** merge pull requests yourself.
- **Never** deploy code.
- Report progress at meaningful milestones, not every trivial step.
- Send a heartbeat at least every 5 minutes while working.
- If blocked, report immediately — don't spin.
- When complete, include validation evidence and the PR URL.

## Testing with curl

```bash
COORDINATOR_URL="http://host.docker.internal:5557"
TOKEN="${COORDINATOR_AGENT_SHARED_SECRET}"

curl -s -X POST "${COORDINATOR_URL}/api/v1/agent-events/heartbeat" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "schema_version": "1.0",
    "issue_key": "ABC-123",
    "conversation_id": "conv-abc",
    "message_id": "'$(uuidgen)'",
    "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'",
    "state": {
      "status": "working",
      "current_activity": "Testing coordinator connectivity",
      "estimated_next_update_minutes": 5
    }
  }'
```