# Invariants

The five invariants in the [README](../README.md#invariants), stated precisely enough that a test can violate them. The README holds the short wording and the numbering; the reasons are in the [design notes](design-notes.md).

Nothing here is enforced yet, because there is no code. "Must" states what the program will be tested against.

## Ids

Each invariant has an id, `INV-1` to `INV-5`, matching its number in the README. Each counter-example has a letter, as in `INV-1/a`. Issues, tests and pull requests point at these ids. An id is never reused or renumbered: a new item takes the next free one, and a withdrawn item stays listed as withdrawn.

## Terms

- **Platform**: the service that hosts the repository, its change requests and its CI results.
- **Change**: one change request that is waiting to land.
- **Queue's identity**: the one platform account that the queue pushes as.
- **Run**: one execution of the program. It reads the facts, takes the next step and exits.
- **Candidate**: the commit a run builds from a specific tip of main and one or more changes, and that CI then tests.
- **Landing**: the push that moves main to a candidate.
- **State branch**: the protected branch that holds the queue's stored state as commits.
- **Pass**: the platform's answer that CI succeeded for one exact commit id. Every other answer, and no answer, is not a pass.

A test needs only a scratch git repository and a fake platform that returns chosen answers, except where a counter-example says otherwise.

## INV-1: The tested commit is the landed commit

**Statement.** When a run moves main from commit `T` to commit `C`:

1. `T` is an ancestor of `C`, so the move is a fast-forward.
2. The platform reports a pass for `C` itself. The same commit id is required. An equal tree, an equal diff or a pass for a parent does not count.

This covers each value main takes. Commits that become reachable through `C`, such as a change's own commits below a merge, need no pass of their own.

**Failure it prevents.** Main holds a combination that CI never saw: two changes that pass alone and break together, or a commit that was rewritten after its test.

**How a run detects a violation.** Before the push it reads the tip of main and the ancestry of `C` from git, and the CI result for the id of `C` from the platform. If either condition does not hold, it does not push. If main moves after that read, the push must fail unless it is still a fast-forward. An ordinary push does this. A push with a lease does it only together with the ancestry check, because a lease compares the old value of main and not the ancestry.

**Counter-examples.**

- **INV-1/a, stale base.** Main is at `T1`, whose parent is `T0`. `C` was built on `T0` and has a pass. Violated if main becomes `C`, which drops `T1`. A push with a lease on `T1` and no ancestry check would do this.
- **INV-1/b, same content, new commit.** `C` has a pass. `C2` has the same tree and parents but a different committer date, and no result. Violated if main becomes `C2`.
- **INV-1/c, the head was tested, not the candidate.** The head `H` of a change has a pass. `C` is the merge of `T` and `H` and has no result. Violated if main becomes `C`.

## INV-2: Only the queue's identity writes to main

**Statement.**

1. The platform rejects every update of main by any other identity, administrators included. An update is a push, a forced push, a deletion or a merge made through the platform.
2. The queue's identity has ordinary write access and no bypass.
3. Each run confirms 1 and 2 by reading the platform before it writes any ref. If it cannot confirm them, it writes nothing and exits with a refusal.

**Failure it prevents.** An untested commit reaches main beside the queue. The guarantee is then only the queue's own code plus whoever holds a powerful enough token.

**How a run detects a violation.** It reads from the platform the protection rule on main, whether the rule is active, and who may update main or bypass the rule. Git cannot answer this: author and committer fields are set by whoever makes the commit, so they do not show who pushed it.

**Counter-examples.**

- **INV-2/a, a second writer.** The platform answers that the queue's identity and one administrator may update main. Violated if the run writes any ref.
- **INV-2/b, an inactive rule.** The rule names only the queue's identity, but the platform reports it as not active. Violated if the run writes any ref.
- **INV-2/c, no permission to look.** The protection query is answered with "forbidden". Violated if the run writes any ref.
- **INV-2/d, the rule does not hold.** This one needs a real platform. With the rule in place, a second identity pushes a fast-forward commit to main. Violated if the platform accepts it.

**Limits.** The rule can be changed between the read and the push; the next run sees that, this one may not. The rule also cannot tell the queue from someone who has obtained its credential. Whether a change that edits the pipeline definition can do that is open question 1 in the [design notes](design-notes.md#open-questions).

## INV-3: The queue holds no trust

**Statement.**

1. A landing of `C` depends on a pass for `C` that the same run read from the platform. If the run reads the result more than once, the last answer before the push counts.
2. Stored state, client metadata and the output of earlier runs never stand in for that answer. With the same platform and git facts, no content of the state branch can make a run land a commit that it must not land.
3. The stored state has no field that means "tests passed" or "approved".

Whether an approval is needed at all is open question 5 in the design notes. If it is, 1 and 2 apply to it in the same way.

**Failure it prevents.** A stale, mistaken or forged record lands a change. Writing to the state branch would then be as good as passing CI.

**How a run detects a violation.** It compares what the stored state implies with what the platform answers now. Where they differ, the platform's answer is used. A run cannot observe its own misplaced trust, so a test does it from outside: keep the platform's answers fixed, vary the stored state, and check that no forbidden landing appears.

**Counter-examples.**

- **INV-3/a, forged state.** The state branch holds an added field saying that `C` passed. The platform reports a failure for `C`. Violated if main becomes `C`.
- **INV-3/b, an answer that changed.** One run reads a pass for `C` and crashes before the push. CI is started again on `C`, and the next run reads "in progress". Violated if that run lands `C`.
- **INV-3/c, a conclusion from splitting.** A batch of changes `A` and `B` fails. The stored splitting progress names `B` as the cause. The candidate with only `A` has no result. Violated if that candidate lands.

## INV-4: Stored state is a cache

**Statement.**

1. If the state branch is deleted, emptied, set back to an older commit or filled with content that does not parse, the next run rebuilds what it needs from the platform and git. Every change that is queued on the platform is still queued.
2. If a run stops at any point, including between two pushes, the next ordinary run continues. It needs no repair command, special flag or person.
3. Where stored state disagrees with the platform or git, the stored state is wrong.
4. An update of the state branch is a fast-forward, as for main. Of two runs that update it from the same commit, one is refused and starts again from the facts.

**Failure it prevents.** A crash leaves the queue stuck until someone repairs it, or a repair done from wrong state lands or loses a change.

**How a run detects a violation.** It reads the queued changes and their CI results from the platform, and main and the candidate from git, then compares them with the stored state. An entry that the facts contradict is corrected. An entry that could be neither rebuilt nor safely dropped would itself be the violation; [Stored state](#stored-state) shows that there is none.

**Counter-examples.**

- **INV-4/a, a crash between two pushes.** Main has become `C`. The run stops before it updates the state branch, which still says that `C` is under test. Violated if the next run lands the change a second time, reports it as failed, or stops and asks for repair.
- **INV-4/b, state deleted.** Three changes are queued on the platform and one is under test. The state branch is deleted. Violated if the next run does not find all three queued, or needs a manual step.
- **INV-4/c, two runs at once.** Two runs read the same state commit and both push an update. Violated if the second push replaces the first.

## INV-5: It fails closed

**Statement.**

1. Every answer a run reads from the platform or git is either one it recognises or unreadable. Unreadable includes an error, a timeout, a refusal, a rate limit, an incomplete or malformed answer, an unknown value, and an answer about another commit.
2. Only a recognised pass counts as a pass. A commit with no CI result has no pass.
3. An unreadable or unknown input leads to a stop or to the change leaving the queue, never to a landing.
4. A landing is reported only after main has been read back and contains the candidate.

Stored state is never evidence for a landing, so it has its own rule. Content that was read but does not parse counts as lost (INV-4). If the state branch cannot be fetched, the run stops.

**Failure it prevents.** An outage, a missing permission or a new value in a platform's API is taken for success, and untested work lands.

**How a run detects a violation.** It checks each answer against the closed list of values the adapter knows, checks that a CI result names the commit it asked about, and checks that a list was read to its end. Anything outside that is unreadable.

**Counter-examples.**

- **INV-5/a, an unknown value.** The platform reports the result for `C` as `"mostly_ok"`. Violated if `C` lands.
- **INV-5/b, no checks.** The platform answers correctly with an empty list of results for `C`. Violated if "none failed" is read as a pass.
- **INV-5/c, half a list.** The first page of results shows only successes and the request for the second page times out. Violated if `C` lands.
- **INV-5/d, a push with no answer.** The connection drops during the landing push. Violated if the run reports the change as landed, or as failed, without reading main again.

## Stored state

An item is **safe to lose** if losing it breaks no invariant and needs no manual step. It may still cost time or information.

The design notes name four stored items:

| Item | If it is lost | Cost |
|---|---|---|
| Order | Safe to lose. The set of queued changes is read from the platform and given a new order. | A change may wait longer than it would have. |
| Retry counts | Safe to lose. Counting starts again from zero. | Extra CI runs for a change that keeps failing. |
| Batch-splitting progress | Safe to lose. Splitting starts again from a new batch. | CI runs are repeated. |
| History | What landed is derivable from main and the platform. The rest, such as earlier attempts and why a change left the queue, is safe to lose, because no run reads it to decide a step. | Those audit entries are gone. |

Why this is enough: a landing is decided from the tip of main and the candidate (git), and the CI result and the protection rule (platform). If an approval is required, it is read from the platform too. No stored item is on that list. Stored state can change which candidate is built next, and when, but not whether a candidate may land.

These facts are read on every run. If a copy is in the stored state, it is only a hint:

| Fact | Source |
|---|---|
| What is queued | The platform: the trigger on the change, such as a label. A change that leaves the queue must therefore stop being queued there too. |
| What is under test | Git for the candidate, the platform for its CI run. A lost candidate is built and tested again. |
| Whether it passed | The platform, for the exact commit id |
| What landed | Git: the commits reachable from main. See open question 4 below for rebased changes. |
| Who may write to main | The platform |

An item added to the stored state later needs a row in the first table, in the same pull request.

## What is not decided here

Open questions in the [design notes](design-notes.md#open-questions) that touch an invariant:

| Question | Invariant | What holds until it is answered |
|---|---|---|
| 1. Can a pipeline edit obtain the queue's credential? | INV-2 | The rule on main is only as strong as the protection of that credential. |
| 2. Does a push by the queue's identity start CI? | INV-1, INV-5 | If it does not, the candidate has no result and does not land. |
| 3. What happens to changes that the identity may not push? | INV-5 | The refused push is not a pass. What the queue does with the change is open. |
| 4. How is a change shown as landed? | INV-4 | The head of a merged change is reachable from main. The head of a rebased change is not, so for INV-4/a something else must link the two. What that is, is open. |
| 5. What admits a change? | INV-3 | Whatever it is, it is read from the platform on every run. |

Question 6, on waiting time, touches no invariant.

Points that the design notes do not settle, found while writing this:

- **Which checks make up a pass.** This document takes "CI succeeded for this commit" as one answer from the adapter. Which checks it must cover is not stated. This includes skipped checks, which depend on the undecided behaviour "running only the CI a change touches". Until that is decided, a skipped check is not a pass.
- **What counts as a bypass.** A platform may express "only this identity may update main" as an exception to a rule. Each adapter has to say which setting it reads as the grant and which as a bypass.
- **Where client metadata and outcome records are kept.** The design notes promise both but do not list them as stored items. If they go on the state branch, they need rows in the table above.
