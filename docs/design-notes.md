# Design notes

The decisions behind Eulerline and the reasons for them, recorded on 2027-01-01 from the discussion that started the project. The README says what Eulerline is; this file says why it is shaped that way and what was rejected. The issues are the plan.

When a decision here is changed, change this file in the same pull request and say why.

## The problem it answers

- Coding agents working in parallel produce changes faster than they can be tested and landed one at a time. The landing step becomes the limit.
- Two earlier home-made gates showed the same two failure shapes:
  - A gate that runs on the developer's machine. The same actor that wrote the change runs the tests and performs the merge, so it adds time and no independence.
  - A gate that runs in CI but merges with an administrator bypass, because the required check did not run in a context the platform credits. The platform then enforces nothing, and the guarantee is the controller script plus whoever holds its token.
- The principle adopted instead: testing before CI is best effort. CI is strict, because it is the guardian of main.

## Why build it

Checked against vendor documentation on 2026-12-31:

| Option | Limit |
|---|---|
| GitHub merge queue | Public repositories owned by an organization, or private repositories on Enterprise Cloud |
| GitLab merge trains | Premium and Ultimate |
| Azure DevOps | No merge queue |
| Hosted queue products | GitHub only |

That leaves private GitHub repositories below Enterprise, GitLab Free, and all of Azure DevOps without one tool. Azure DevOps is the most durable part of that gap.

The intended position is a merge queue for fleets of agents, on any forge. Nobody holds that position today.

## Decisions

### No server

One program that runs as a CI job or from a terminal. Each run reads the facts, takes the next step and exits.

- Reason: nothing to host, operate or pay for, and it works wherever the platform's own CI works.
- Cost accepted: waking up depends on CI events plus a timer, each wake-up is a runner start, setup is per repository, and there is no dashboard.
- Kept open: the core is a pure function, so a hosted runtime fed by webhooks can be a second shell around the same core later.

### State lives in the repository, and is only a cache

Most of what a hosted queue keeps in a database can be read back from the platform on every run: what is queued, what is under test, whether it passed, what landed. Only order, retry counts, batch-splitting progress and history need storing. They go on a protected branch as commits.

- Reason: a run that crashes needs no recovery logic, because the next run rebuilds its picture and reconciles.
- Consequence: the queue never stores "tests passed" or "approved".

### Safety comes from git, not from a lock

The candidate is built on a specific tip of main. Main is then fast-forwarded to the tested commit, and that push fails if main has moved. Two runs racing cannot land an untested commit; one loses and retries. The state branch is updated the same way.

- Consequence: locks and CI concurrency groups only affect efficiency. Nothing unsafe happens if they fail.
- This is the "bors" model. It gives a stronger guarantee than merging through a platform API after a check: the tested commit is the landed commit, byte for byte.
- Cost accepted: history on main is merge or rebase commits, not platform squash merges, and some platforms will not mark the change request as merged on their own.

### The platform enforces, the queue sequences

The rule that only the queue's identity may write to main is held by the platform. The queue holds ordinary write access for that one identity and no bypass. It refuses to run where it cannot confirm the rule is in place.

### A git-native core with thin adapters

Everything plain git can do is in the core. An adapter answers only what git cannot: read a change request, read the CI result for an exact commit, give feedback, and check protection. Each adapter declares its capabilities and passes one shared conformance suite.

### A client interface with no client concepts

Commands with JSON output and fixed exit codes, a platform-native trigger such as a label, and an outcome record per change. Clients pass opaque metadata in and get it back. The queue knows nothing about work items, boards or any one harness. The [client contract](client-contract.md) says this in full.

### A label admits a change

Decided on 2027-01-02, with the client contract. This was open question 5. A label on the change request admits a change, whoever sets it: a person or a program. The label is read from the platform on every run. A comment is not a trigger, and no green result or review admits a change by itself.

- Reason: every planned platform has labels, so no client needs the program to enqueue a change. Who may set one is the platform's rule. And what is queued can be read back from the platform, so it needs no record of its own (`INV-3`, `INV-4`).
- Consequence: the human admission step of the earlier controller is not a step of its own here. A team that wants one limits who may set the label, as far as its platform allows it.
- Cost accepted: whoever may set the label may queue a change, at the head it has then. What lands still needs CI, and a review where the platform requires one.

**The label admits the head it was set on, and a moved head leaves the queue.** Decided on 2027-01-02. If the head moves after the label was set, the change is ejected and has to be labelled again. The one exception is a move onto a commit that main already contains: there is nothing left to land, so the change leaves the queue without being ejected.

- Reason: if the label admitted whatever the head became, whoever can push to the change's branch would decide what lands, and not whoever set the label. Somebody could have a harmless commit labelled and then push another one, which would land unseen once CI passed. A draft of this section let the label follow the head and named only the cost above. That understated it. A required review closes the gap only where the platform drops the review on a new push.
- Cost accepted: every push to a labelled change costs a new label, also a push that only fixes a typing error.
- Not covered: a push that arrives just before the label is set. The label then admits the new head, also if whoever set it looked at the one before. The client contract says what [`enqueue`](client-contract.md#enqueue) does about it, and what is [still open](client-contract.md#11-which-head-the-client-meant).
- Not settled: this needs a platform record that puts the label and the last push in order, and it has not been checked that every platform has one. The stored state cannot stand in for it (`INV-3`). See [open point 9](client-contract.md#9-how-the-program-knows-which-head-a-label-was-set-on) of the client contract.

### The platform decides whether a review is required

Decided on 2027-01-02, with the client contract. Eulerline has no review policy of its own, but it does not land a change while the platform reports a required review as missing. Such a change waits in the queue and is not ejected for that.

A review state that cannot be read never leads to a landing (`INV-5`). What the run does instead was not part of this decision. In v1 of the client contract the run stops, and whether it should eject the change is [still open](client-contract.md#4-a-change-that-blocks-the-queue).

- Reason: the queue's identity may move main, so the platform's own review rule may not stop its push. Without this check, the queue could be a way around a rule that the repository has set. A policy of Eulerline's own would be a second one beside the platform's, and which reviews are needed is the client's business.
- Consequence: a review that somebody requested, but that the platform does not require, holds nothing back.
- The change waits, because a missing review says nothing against the change. Ejecting it would only make somebody queue it again.

### Go, in its own repository

- Go: one static binary with no runtime, the same in every CI system and on a laptop; a typed state machine whose tests run in seconds. Pushes shell out to the `git` binary so leases and credential helpers behave exactly as git does.
- Own repository: its users and release cadence differ from any harness, and a queue should not start life gated by itself.

### Start small

The first version lands one change at a time, on GitHub only. Batching, Azure DevOps and GitLab follow once it has landed real changes safely (issue #8).

## Rejected

| Idea | Why not |
|---|---|
| Improve an existing local, script-based queue | It keeps the trust on the developer's machine and is tied to one platform |
| Merge through the platform's API after reading its check result | Binds the core to one platform's check model; weaker than landing the tested commit itself |
| A hosted service with a database, first | Something to operate and pay for before the idea is proven |
| State in refs outside `refs/heads` | At least one major platform only protects branches and tags |
| Build the queue inside a harness repository | Every change would inherit that repository's gates and test times |

## Open questions

The spike in issue #4 answers the first two, which are go or no-go.

1. Can a change that edits the pipeline definition obtain the queue's credential, on each platform?
2. Does a push by the queue's identity start CI, on each platform? Pushes with a platform's built-in job token are documented not to on some.
3. An identity without permission to change pipeline files cannot push a candidate that contains such a change. What should the queue do with those changes?
4. How is the platform's change request shown as landed when main is fast-forwarded and not merged through the API?
5. Answered: [a label admits a change](#a-label-admits-a-change). The question was whether a person, a review decision or any green change does. It keeps its number, because other documents refer to it.
6. Is the time from queued to run started acceptable on a timer fallback alone?

## A ready-made test plan

An earlier CI-side merge controller handled 53 distinct states across merge state, required-check state, review decision, retry tier and dependency state. That table is the starting point for the core's test suite in issue #5: every row becomes a case, and every unreadable or unknown input must lead to a stop or an eject, never a landing.

Behaviours from that controller that need a decision here, not an assumption: ordering by declared dependency, retry tiers with a circuit breaker, and running only the CI a change touches.

Two more were on this list and were decided with the [client contract](client-contract.md), because a client sees both: a human admission step ([a label admits a change](#a-label-admits-a-change)) and refusing to land over a requested review ([only where the platform requires it](#the-platform-decides-whether-a-review-is-required)).
