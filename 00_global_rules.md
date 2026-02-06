Prompts for Develop with Antigravity
MVP Delivery Phases for the Padel Platform (Antigravity-ready)
Global rules for every phase (non-negotiable)
## Working mode and artifacts
1. Plan-first: before touching code, the agent must produce a Phase Artifact containing:

- Scope / Out-of-scope

- Ordered task list

- Files/modules allowed to change

- Acceptance criteria + QA steps

- Evidence to attach (tests + screenshots/recordings)

      2. No work outside the Artifact. If a task is not explicitly listed, it is out-of-scope.

      3. Stop condition: if implementation requires choosing between two plausible designs not specified, the agent must:

- create an issue with alternatives and tradeoffs

- stop (do not implement a guess)

## Repository discipline
- Work in a feature branch per phase.

- Small commits, descriptive messages.

- No direct commits to main.

## Terminal guardrails (agent safety)
- The agent must not run destructive commands or mass-delete operations.

- Forbidden examples: rm -rf, deleting root folders, wiping disks, printing .env/keys/tokens, exporting secrets.

- If a command could delete data or leak secrets, the agent must stop and ask for explicit approval.

## Definition of Done (DoD) for every phase
A phase is “done” only when all are true:
                  1. Acceptance criteria met.

                  2. QA steps executed successfully.

                  3. Evidence attached (test logs + UI screenshot/recording).

                  4. Known limitations documented (“what is not implemented yet”).

---
