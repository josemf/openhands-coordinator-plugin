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
  "data": {
    "reason": "Acceptance criteria conflict with parent card",
    "question": "Should the timeout be visible to users or silently retried?"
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
| `data` | Yes | `object` | Blocker payload |
| `data.reason` | **Yes** | `string` | Why you are blocked — describe the problem clearly |
| `data.question` | **Yes** | `string` | A specific, actionable question for the Software Architect to answer |

**Both `reason` and `question` are required.** The Coordinator will reject the
request if either is missing.

The `reason` should describe what is blocking you and why. The `question` should
be a concrete question the Architect can answer to unblock you.

## How the Coordinator Uses This

The Coordinator builds a Jira comment:

```
🚫 **AI Blocked**

**Reason:** Acceptance criteria conflict with parent card
**Question:** Should the timeout be visible to users or silently retried?

The AI agent has paused work on this card and needs your feedback.
```

## Coordinator Behavior

The Coordinator will:
1. Post your blocker as a Jira comment
2. Add the `ai-blocked` label
3. Remove the `ai-running` label
4. Move the card to **Needs Feedback**
5. Assign the card to the Software Architect

## Response

```json
{
  "status": "success",
  "message": "Card ABC-123 handed off to Software Architect for feedback",
  "data": {
    "issueKey": "ABC-123",
    "conversationId": "conv-abc",
    "assignedToArchitect": true
  }
}
```

## Common Blocker Scenarios

- **Missing context**: The task description is ambiguous or missing information
- **Scope conflict**: Acceptance criteria conflict with the task scope
- **Technical constraint**: A dependency, tool, or environment issue prevents progress
- **External dependency**: Waiting on another team, PR review, or external service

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
    "data": {
      "reason": "Acceptance criteria conflict with parent card ABC-100",
      "question": "Should the timeout be visible to users or silently retried?"
    }
  }'
```