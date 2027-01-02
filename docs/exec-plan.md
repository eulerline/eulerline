# Exec plan: Eulerline

The backlog an agent harness reads when it works this repository.

The plan itself is the open GitHub issues. A story is added here when an issue is taken up, and it links to that issue instead of repeating it. States: New, InDevelopment, Deployed, Released.

## Requirements

None recorded yet. The invariants in [`docs/invariants.md`](invariants.md) are the acceptance contract. A story names the invariant it protects by id, `INV-1` to `INV-5`.

---

## Stories

### [Deployed] STORY-1: Set the repository up for governed agent work

PR: https://github.com/eulerline/eulerline/pull/14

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

### [Deployed] STORY-2: Write the invariants as a testable specification

Issue: https://github.com/eulerline/eulerline/issues/1
PR: https://github.com/eulerline/eulerline/pull/16

#### Satisfies
- none

#### Approach
Write `docs/invariants.md` from the five invariants in the README and the reasons in `docs/design-notes.md`. State each invariant precisely enough that a test can violate it. For each one, name the failure it prevents, how a run detects a violation, and at least one concrete counter-example a test could build. List what the queue stores and show that each item is either derivable from the platform and git, or safe to lose. Give each invariant a stable id so that later issues can point at the one they protect. Do not reopen a decision recorded in the design notes; where the specification needs one that is still an open question there, say so in the document instead of deciding it. Link the new file from the README's Invariants section.

#### Target files
- docs/invariants.md
- README.md

#### Verify
`git ls-files --error-unmatch docs/invariants.md`

#### Feature toggle
none

#### Dependencies
none

#### Routing
implementer

---

### [Deployed] STORY-3: Check heading anchors and invariant ids in CI

#### Satisfies
- none

#### Approach
Extend the `ci` job in `.github/workflows/ci.yml`; keep the job name `ci`, since branch protection requires it. Two checks over the tracked Markdown files, beside the existing link check. First, when an inline relative link carries a `#fragment`, the target file must have a heading whose anchor, as GitHub renders it, equals the fragment; a link that is only `#fragment` is checked against the file it is in. Second, every invariant id (`INV-<n>`) and counter-example id (`INV-<n>/<letter>`) cited in any tracked Markdown file must be defined exactly once in `docs/invariants.md`: an invariant by its heading, a counter-example by its list item. Like the existing step, each check fails when it cannot list or read the files, and prints how many references it checked. Show each check failing before it is trusted: run it against a copy with a broken anchor, an undefined id and a duplicated definition, and give the output in the pull request. Keep the workflow's permissions and the pinned action as they are.

#### Target files
- .github/workflows/ci.yml

#### Verify
`grep -q INV- .github/workflows/ci.yml`

#### Feature toggle
none

#### Dependencies
none

#### Routing
implementer

---

### [Deployed] STORY-4: Spike the queue as a CI job with its own identity

Issue: https://github.com/eulerline/eulerline/issues/4
PR: https://github.com/eulerline/eulerline/pull/21
Follow-up PR (results after the merge): https://github.com/eulerline/eulerline/pull/22
Second follow-up PR (entry count and keyless results): https://github.com/eulerline/eulerline/pull/23
Third follow-up PR (Azure DevOps go or no-go results): https://github.com/eulerline/eulerline/pull/24
Closed without experiments 4 to 7 on Azure DevOps, by the operator's decision. The decision on `INV-2` stays open.

#### Satisfies
- none

#### Approach
Run the seven experiments of issue 4, on GitHub and on Azure DevOps, in scratch repositories only; nothing in this repository's settings, workflows or protection changes. The first three are go or no-go, and a no-go on one of them stops the spike for that host and is reported before the rest is run: credential isolation, CI on the candidate (`INV-1`), and reading the full protection rule on main, bypass list included, with an identity that cannot change it (`INV-2`). Then concurrency, protection (`INV-2`), crash recovery (`INV-5`) and latency. The queue's credential is used only from inside the scratch pipelines; it is never read, printed or copied out. Write `docs/spike-ci-hosted-queue.md`: go or no-go per host, the minimum permissions needed, the measured latency, any paid plan required, and for every claim whether it was observed or comes only from documentation, with a link to the run that showed it. If an experiment shows that an invariant cannot hold as written, say which clause and why, and leave `docs/invariants.md` unchanged: that is a decision for its own pull request. Name scratch resources generically in the document where their names are not already public.

#### Target files
- docs/spike-ci-hosted-queue.md

#### Verify
`git ls-files --error-unmatch docs/spike-ci-hosted-queue.md`

#### Feature toggle
none

#### Dependencies
none

#### Routing
implementer

---

### [InDevelopment] STORY-5: Write the client contract and its schemas

Issue: https://github.com/eulerline/eulerline/issues/2
PR: https://github.com/eulerline/eulerline/pull/31

First of two stories for the issue. The mock implementation is the second, and the issue closes with it.

#### Satisfies
- none

#### Approach
Write `docs/client-contract.md`: how a person, a script or an agent harness drives the queue without knowing how it works inside. Read `conventions.md` in [eulerline/design](https://github.com/eulerline/design) first and follow it: the three kinds of answer, exit codes 0, 3, 64, 65 and 75 and no others, the output envelope, long flags with no positional arguments, and configuration under `.eulerline/` read from the protected base branch. If the contract cannot follow a convention, stop and report which one should change and why; do not work around it. Four commands: `enqueue`, `dequeue`, `status` and `run`, where `run` takes one step of the queue. For each, give its flags, what it judges if anything, each result with its kind, its exit codes, and what it prints. An outcome record per change under a versioned schema: landed or ejected, a reason, and the full hashes of the commits involved. "Requeued" is not an outcome: a change that is put back to wait has no outcome yet, and a run that only did that exits 75 and prints no document. Client metadata is passed at `enqueue` and returned unchanged in the outcome; the queue never looks inside it and never acts on it (`INV-3`), and the contract states its size limit. A label on the change request admits a change, so no binary is needed to enqueue; the label's name is configuration with a safe default, and the contract says how `enqueue` and the label relate and that the label is read from the platform on every run. A comment is not a trigger. Eulerline has no review policy of its own, but it does not land a change while the platform reports a required review as missing; the contract says what a client sees for such a change, and that a review state that cannot be read is indeterminate and never a landing (`INV-5`). Add one JSON Schema file per output under `docs/schemas/`, with one or more example documents per schema, and a step in the `ci` job that fails when an example does not validate against its schema or a schema is not valid; keep the job name, the workflow's permissions and the pinning of actions as they are, and pin any validator to an exact version. Show that step failing on a broken example before it is trusted, and give the output in the pull request. The label and the review rule settle open question 5 in `docs/design-notes.md` and two of the behaviours listed at its end: change that file in the same pull request and say why. Not in this story: the mock, the adapter contract, and any concept that belongs to one client, such as work items or boards.

#### Target files
- docs/client-contract.md
- docs/schemas/
- docs/design-notes.md
- .github/workflows/ci.yml

#### Verify
`git ls-files --error-unmatch docs/client-contract.md`

#### Feature toggle
none

#### Dependencies
none

#### Routing
implementer
