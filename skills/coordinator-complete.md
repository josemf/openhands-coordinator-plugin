---
name: coordinator-complete
trigger:
  type: keyword
  keywords:
    - complete
    - done
    - finished
    - ready for review
    - handoff
    - completion
---

# Report Task Completion to Coordinator

Use this endpoint when you have finished implementing the task and are ready for
human review. The Coordinator will move the Jira card to In Review, add the
`ai-review-ready` label, assign the Software Architect, and post a handoff comment
with your implementation evidence.

**Only call this when you are truly done.** The Coordinator will not let you
continue working on the conversation after marking complete.

## Endpoint

```
POST /api/v1/agent-events/complete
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
  "completion": {
    "summary": "One-line summary of what was implemented",
    "acceptance_criteria_results": [
      {
        "criterion": "The acceptance criterion text",
        "status": "met",
        "evidence": "Path to test file or description of how it was verified"
      }
    ],
    "files_changed": [
      {
        "path": "src/services/example.ts",
        "change_type": "modified",
        "summary": "What changed in this file"
      }
    ],
    "validation": [
      {
        "command": "yarn test",
        "status": "passed",
        "output_excerpt": "218 tests pass"
      }
    ],
    "pull_request": {
      "url": "https://github.com/org/repo/pull/123",
      "branch": "ABC-123-feature-branch"
    },
    "known_limitations": [],
    "follow_up_items": []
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
| `completion` | Yes | `object` | Completion details (see below) |
| `completion.summary` | Yes | `string` | One-line summary of implementation |
| `completion.acceptance_criteria_results` | Yes | `array` | List of `{criterion, status, evidence}` objects |
| `completion.acceptance_criteria_results[].status` | Yes | `string` | `"met"`, `"partially_met"`, or `"not_met"` |
| `completion.files_changed` | Yes | `array` | List of `{path, change_type, summary}` objects |
| `completion.files_changed[].change_type` | Yes | `string` | `"added"`, `"modified"`, or `"deleted"` |
| `completion.validation` | Yes | `array` | List of `{command, status, output_excerpt}` objects |
| `completion.validation[].status` | Yes | `string` | `"passed"`, `"failed"`, or `"skipped"` |
| `completion.pull_request` | No | `object` | `{url, branch}` — the PR you created |
| `completion.known_limitations` | No | `array` | Known limitations or caveats |
| `completion.follow_up_items` | No | `array` | Recommended follow-up work (separate tickets) |

## Response

```json
{
  "accepted": true,
  "jira_status": "In Review",
  "assigned_to": "software_architect",
  "jira_comment_id": "10012"
}
```

## Coordinator Behavior

The Coordinator will:
1. Update implementation evidence and validation evidence fields on the Jira card
2. Store the PR URL
3. Add the `ai-review-ready` label
4. Remove the `ai-running` label
5. Move the card to **In Review**
6. Assign the card to the Software Architect
7. Post a handoff comment with your completion summary

## Before Calling Complete

Make sure you have:
- [ ] Run all required validation commands and they pass
- [ ] Created a pull request (if applicable)
- [ ] Checked each acceptance criterion against your implementation
- [ ] Documented any known limitations
- [ ] Verified your changes don't break existing functionality

## curl Example

```bash
curl -s -X POST "${COORDINATOR_URL}/api/v1/agent-events/complete" \
  -H "Authorization: Bearer ${COORDINATOR_AGENT_SHARED_SECRET}" \
  -H "Content-Type: application/json" \
  -d '{
    "schema_version": "1.0",
    "issue_key": "ABC-123",
    "conversation_id": "'${CONVERSATION_ID}'",
    "message_id": "'$(uuidgen)'",
    "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'",
    "completion": {
      "summary": "Implemented timeout regression coverage",
      "acceptance_criteria_results": [
        {"criterion": "Timeout behavior is covered by tests", "status": "met", "evidence": "test/timeout.test.ts"}
      ],
      "files_changed": [
        {"path": "test/timeout.test.ts", "change_type": "added", "summary": "Added timeout regression test"}
      ],
      "validation": [
        {"command": "yarn test", "status": "passed", "output_excerpt": "218 tests pass"}
      ],
      "pull_request": {
        "url": "https://github.com/org/repo/pull/123",
        "branch": "ABC-123-feature-branch"
      },
      "known_limitations": [],
      "follow_up_items": []
    }
  }'
```