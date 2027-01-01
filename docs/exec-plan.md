# Exec plan: Eulerline

The backlog an agent harness reads when it works this repository.

The plan itself is the open GitHub issues. A story is added here when an issue is taken up, and it links to that issue instead of repeating it. States: New, InDevelopment, Deployed, Released.

## Requirements

None recorded yet. The invariants in the README are the acceptance contract until `docs/invariants.md` exists (issue #1).

---

## Stories

### [InDevelopment] STORY-1: Set the repository up for governed agent work

#### Satisfies
- none

#### Approach
Declare the governance rung and the protected paths, record how work is tracked and how changes are delivered, and extend the agent instructions. No queue is provisioned: changes are published as pull requests and land through the required check on main.

#### Target files
- .claude/**
- docs/exec-plan.md
- forge.env
- feedback.env
- .gitignore

#### Verify
`git ls-files --error-unmatch .claude/gate.json .claude/onboarding.json forge.env feedback.env`

#### Feature toggle
none

#### Dependencies
none

#### Routing
implementer

---
