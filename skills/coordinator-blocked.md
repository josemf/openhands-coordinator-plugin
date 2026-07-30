---
name: coordinator-blocked
trigger:
  type: keyword
  keywords:
    - blocked
    - stuck
    - cannot proceed
    - blocker
    - impediment
    - needs feedback
---

# Report Blocked to Coordinator

Use this endpoint when you encounter a blocker that prevents you from proceeding
with the task. The Coordinator will move the Jira card to Needs Feedback, add the
`ai-blocked` label, assign the Software Architect, and post a comment with your
blocker details.

**Important:** Report blockers immediately. Do not spin or retry indefinitely.

## Endpoint

```
POST /api/v1/agent-events/blocked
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
  "blocker": {
    "category": "missing_context",
    "summary": "Short description of the blocker",
    "details": "Detailed explanation of what's blocking you and why",
    "question_for_architect": "Specific question for the Software Architect to answer",
    "evidence": [
      {
        "source": "code",
        "reference": "src/services/module.ts:42",
        "note": "The interface expects type A but the documentation shows type B"
      }
    ]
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
| `blocker` | Yes | `object` | Blocker details (see below) |
| `blocker.category` | Yes | `string` | One of: `"missing_context"`, `"scope_conflict"`, `"technical_constraint"`, `"external_dependency"`, `"insufficient_info"` |
| `blocker.summary` | Yes | `string` | Short one-line description |
| `blocker.details` | No | `string` | Detailed explanation |
| `blocker.question_for_architect` | No | `string` | Specific question for the Architect |
| `blocker.evidence` | No | `array` | List of `{source, reference, note}` objects |

## Response

```json
{
  "accepted": true,
  "jira_status": "Needs Feedback",
  "assigned_to": "software_architect"
}
```

## Coordinator Behavior

The Coordinator will:
1. Post your blocker details as a Jira comment
2. Move the card to **Needs Feedback**
3. Add the `ai-blocked` label
4. Assign the card to the Software Architect

## Common Blocker Scenarios

- **Missing context**: The task description is ambiguous or missing information
- **Scope conflict**: Acceptance criteria conflict with the task scope
- **Technical constraint**: A dependency, tool, or environment issue prevents progress
- **External dependency**: Waiting on another team, PR review, or external service
- **Insufficient info**: Need Jira context you don't have (use `request-context` first)

## curl Example

```bash
curl -s -X POST "${COORDINATOR_URL}/api/v1/agent-events/blocked" \
  -H "Authorization: Bearer ${COORDINATOR_AGENT_SHARED_SECRET}" \
  -H "Content-Type: application/json" \
  -d '{
    "schema_version": "1.0",
    "issue_key": "ABC-123",
    "conversation_id": "'${CONVERSATION_ID}'",
    "message_id": "'$(uuidgen)'",
    "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'",
    "blocker": {
      "category": "missing_context",
      "summary": "Acceptance criteria conflict with parent card",
      "details": "This card requires behavior A but parent card ABC-100 describes behavior B",
      "question_for_architect": "Should the timeout be visible to users or silently retried?",
      "evidence": [{"source": "jira", "reference": "ABC-100", "note": "Parent card says silent retry"}]
    }
  }'
```