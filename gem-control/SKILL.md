---
name: gem-control
description: |
  Řídicí rovina pro chatboty, workflow, sezení a služby GemBridge.
  Control plane for GemBridge chatbots, workflows, sessions, and services.
---

# GEM Control

Use the GemBridge control plane to coordinate sessions and workflows without
bypassing approval or policy gates.

## Safety

- Never start another session, window, or loop unless the required skill and
  automation context are available.
- Keep autonomous work paused until every required approval is resolved.
- Do not mutate a repository before the concrete plan is approved.
- Treat a bridge or outbox failure as incomplete delivery, not success.

## Workflow

1. Confirm the goal, working directory, available skills, and current workflow
   status.
2. Create or continue only the workflow sessions and loops required by the
   approved plan.
3. Deliver commands through the bridge and verify its response.
4. Keep human-only, denied, canceled, or policy-ambiguous actions stopped.
5. Finish with verified tests and an explicit list of remaining limitations.
