# OpenHands Coordinator Plugin

OpenHands plugin that provides skills for communicating with the
**Agent Coordinator API** from within OpenHands sandbox conversations.

## What This Plugin Does

When loaded in an OpenHands conversation, this plugin gives the AI agent
detailed instructions for reporting progress, blockers, completion, and
heartbeats to the Coordinator — which in turn updates Jira cards, posts
comments, and manages workflow transitions.

## Skills

| Skill | Trigger Keywords | Purpose |
|---|---|---|
| `coordinator-overview` | coordinator, jira, report, agent events | Overview of all 5 coordinator endpoints, auth, and rules |
| `coordinator-progress` | progress, update, status, milestone | Report work progress at milestones |
| `coordinator-blocked` | blocked, stuck, cannot proceed, blocker | Report a blocker with evidence and questions |
| `coordinator-complete` | complete, done, finished, ready for review | Report task completion with validation evidence |
| `coordinator-heartbeat` | heartbeat, still working, alive, ping | Send periodic keep-alive |

## Usage

Pass this plugin when creating an OpenHands conversation:

```json
{
  "plugins": [
    {
      "source": "github:josemf/openhands-coordinator-plugin"
    }
  ]
}
```

Or load it from the OpenHands Dashboard UI under conversation settings.

## Environment

The agent needs the Coordinator base URL and shared secret:

- **Coordinator URL**: `http://host.docker.internal:5557`
- **Shared Secret**: Provided via `COORDINATOR_AGENT_SHARED_SECRET` secret

The Coordinator runs on the Docker host, reachable from inside the sandbox via
`host.docker.internal`.

## Related Projects

- [agentic-coordinator](https://github.com/josemf/agentic-coordinator) — The Coordinator service itself
