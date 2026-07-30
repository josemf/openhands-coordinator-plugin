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

**Only call this when you are truly done.** The Coordinator will transition the
card and you should not continue working after reporting complete.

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
  "data": {
    "summary": "One-line summary of what was implemented",
    "implementation_evidence": "Markdown describing what you implemented and how the acceptance criteria were met",
    "validation_evidence": "Markdown describing validation results (test output, commands run, etc.)",
    "files_changed": "Markdown list of files changed and what changed in each",
    "pr_url": "https://github.com/org/repo/pull/123"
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
| `data` | Yes | `object` | Completion payload |
| `data.summary` | No | `string` | One-line summary displayed in the Jira comment header |
| `data.implementation_evidence` | **Yes** | `string` | Free-form Markdown describing implementation and how ACs were met |
| `data.validation_evidence` | **Yes** | `string` | Free-form Markdown describing validation results |
| `data.files_changed` | No | `string` | Free-form Markdown listing changed files |
| `data.pr_url` | No | `string` | URL of the pull request you created |

**Both `implementation_evidence` and `validation_evidence` are required.** The
Coordinator will reject the request if either is missing.

All evidence fields are **free-form Markdown strings**. You can structure them
however makes the information clearest. The Coordinator writes them directly
into Jira custom fields and posts them in the handoff comment.

### Example data payload

```json
{
  "data": {
    "summary": "Implemented timeout regression coverage for checkout flow",
    "implementation_evidence": "### What was implemented\n\nAdded a new test file `test/checkout-timeout.test.ts` that covers:\n\n- Timeout after 30s of inactivity\n- Graceful error message displayed to user\n- Retry button triggers a new checkout attempt\n\n### Acceptance criteria\n\n- AC1 (timeout behavior covered by tests): **Met** — `test/checkout-timeout.test.ts`\n- AC2 (error message is user-friendly): **Met** — message reads 'Checkout took too long, please try again'\n- AC3 (retry mechanism works): **Met** — retry button resets timer and re-initiates checkout",
    "validation_evidence": "### Test results\n\n```\nyarn test -- checkout-timeout\n```\n\n```\nPASS  test/checkout-timeout.test.ts\n  checkout timeout\n    ✓ shows error message after 30s timeout (42ms)\n    ✓ retry button resets and re-initiates checkout (38ms)\n    ✓ cleanup timer on successful checkout (25ms)\n\nTests: 3 passed, 3 total\n```\n\n### Lint\n\n```\nyarn lint\n```\n\nNo errors.",
    "files_changed": "- `test/checkout-timeout.test.ts` (added) — 3 test cases for timeout behavior\n- `src/checkout/timeout.ts` (added) — timeout handler with cleanup\n- `src/checkout/CheckoutPage.tsx` (modified) — integrated timeout component",
    "pr_url": "https://github.com/org/repo/pull/123"
  }
}
```

## How the Coordinator Uses This

The Coordinator:
1. Writes your `implementation_evidence`, `validation_evidence`, `files_changed`, and `pr_url` to Jira custom fields
2. Adds the `ai-review-ready` label
3. Removes the `ai-running` label
4. Moves the card to **In Review**
5. Assigns the card to the Software Architect
6. Posts a handoff Jira comment with all evidence blocks

## Response

```json
{
  "status": "success",
  "message": "Card ABC-123 completed and handed off for review",
  "data": {
    "issueKey": "ABC-123",
    "conversationId": "conv-abc",
    "assignedToArchitect": true,
    "prUrl": "https://github.com/org/repo/pull/123"
  }
}
```

## Before Calling Complete

- [ ] All validation commands pass (`yarn test`, `yarn lint`, `yarn typecheck`)
- [ ] You created a pull request
- [ ] Every acceptance criterion is addressed in `implementation_evidence`
- [ ] You documented any known limitations or caveats
- [ ] Your changes don't break existing functionality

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
    "data": {
      "summary": "Implemented timeout regression coverage for checkout flow",
      "implementation_evidence": "Added test file covering timeout, error messaging, and retry. All ACs met.",
      "validation_evidence": "3 tests pass. Lint clean.",
      "files_changed": "- test/checkout-timeout.test.ts (added)\n- src/checkout/timeout.ts (added)\n- src/checkout/CheckoutPage.tsx (modified)",
      "pr_url": "https://github.com/org/repo/pull/123"
    }
  }'
```