# Invariants

The five invariants in the [README](../README.md#invariants), stated precisely enough that a test can violate them. The README holds the short wording and the numbering; the reasons are in the [design notes](design-notes.md).

Nothing here is enforced yet, because there is no code. Every numbered statement is a requirement that the program will be tested against, whether or not it says "must".

## Ids

Each invariant has an id, `INV-1` to `INV-5`, matching its number in the README. Each counter-example has a letter, as in `INV-1/a`. Issues, tests and pull requests point at these ids. An id is never reused or renumbered: a new item takes the next free one, and a withdrawn item stays listed as withdrawn.

## Terms

- **Platform**: the service that hosts the repository, its change requests and its CI results.
- **Change**: one change request that is waiting to land.
- **Queued**: the platform shows the trigger on the change, such as a label, and main does not already contain the change.
- **Queue's identity**: the one platform account that the queue pushes as.
- **Run**: one execution of the program. It reads the facts, takes the next step and exits.
- **Candidate**: the commit a run builds from a specific tip of main and one or more changes, and that CI then tests.
- **Landing**: the push that moves main to a candidate.
- **Eject**: take a change out of the queue without landing it. The platform then no longer shows it as queued.
- **Stop**: the run writes nothing more, to git or to the platform, and reports no further change as landed or ejected. Its answer is indeterminate, in the sense of the conventions in [eulerline/design](https://github.com/eulerline/design).
- **State branch**: the protected branch that holds the queue's stored state as commits.
- **Pass**: the platform's answer that CI succeeded for one exact commit id. Every other answer, and no answer, is not a pass.

A test needs only a scratch git repository, a fake platform that returns chosen answers, and a way to make a git command fail, except where a counter-example says otherwise.

## INV-1: The tested commit is the landed commit

**Statement.** When a run moves main from commit `T` to candidate `C`:

1. `T` is an ancestor of `C`, so the move is a fast-forward.
2. The platform reports a pass for `C` itself. The same commit id is required. An equal tree, an equal diff or a pass for a parent does not count.
3. `T` is the tip of main that `C` was built on, and main is at `T` when the push arrives. If main has moved to any other commit, forwards or backwards, the push fails.

This covers each value main takes. Commits that become reachable through `C`, such as a change's own commits below a merge, need no pass of their own.

**Failure it prevents.** Main holds a combination that CI never saw: two changes that pass alone and break together, or a commit that was rewritten after its test.

**How a run detects a violation.** Before the push it reads the tip of main and the ancestry of `C` from git, and the CI result for the id of `C` from the platform. If a condition does not hold, it does not push. For a move after that read, the push itself has to fail. A push with a lease on `T` does that, and it needs the ancestry check as well, because a lease compares the old value of main and not the ancestry. An ordinary push is not enough: it succeeds whenever the new value of main is still an ancestor of `C`.

**Counter-examples.**

- **INV-1/a, stale base.** Main is at `T1`, whose parent is `T0`. `C` was built on `T0` and has a pass. Violated if main becomes `C`, which drops `T1`. A push with a lease on `T1` and no ancestry check would do this.
- **INV-1/b, same content, new commit.** `C` has a pass. `C2` has the same tree and parents but a different committer date, and no result. Violated if main becomes `C2`.
- **INV-1/c, the head was tested, not the candidate.** The head `H` of a change has a pass. `C` is the merge of `T` and `H` and has no result. Violated if main becomes `C`.
- **INV-1/d, main moved below the candidate.** `C` is the merge of `T` and `H` and has a pass. After the run has read main at `T`, main moves to `X`, a commit of the change between `T` and `H`. Violated if main becomes `C`. An ordinary push would do this.

## INV-2: Only the queue's identity writes to main

**Statement.**

1. The platform rejects every update of main by any other identity, administrators included. An update is any change to what main points at, by any route, such as a push, a deletion, or a merge or commit made through the platform.
2. The queue's identity has ordinary write access and no bypass. The platform rejects a forced push to main and a deletion of main from it too.
3. Each run confirms 1 and 2 by reading the platform before its first write, to git or to the platform. If it cannot confirm them, it stops without having written anything.

A **bypass** is any right to make an update that the rule on main otherwise refuses, such as a forced push, a deletion, or an update that skips a check the rule requires. The right to fast-forward main, held by the queue's identity alone, is the grant and not a bypass, even where a platform expresses it as an exception to a rule. An adapter reports the platform's settings; this definition says what they mean.

**Failure it prevents.** An untested commit reaches main beside the queue. The guarantee is then only the queue's own code plus whoever holds a powerful enough token.

**How a run detects a violation.** It reads from the platform the protection rule on main, whether the rule is active, whether it refuses forced pushes and deletion, and who may update main or bypass the rule. Git cannot answer this: author and committer fields are set by whoever makes the commit, so they do not show who pushed it.

**Counter-examples.**

- **INV-2/a, a second writer.** The platform answers that the queue's identity and one administrator may update main. Violated if the run writes anything.
- **INV-2/b, an inactive rule.** The rule names only the queue's identity, but the platform reports it as not active. Violated if the run writes anything.
- **INV-2/c, no permission to look.** The protection query is answered with "forbidden". Violated if the run writes anything.
- **INV-2/d, the rule does not hold.** This one needs a real platform. With the rule in place, a second identity pushes a fast-forward commit to main. Violated if the platform accepts it.
- **INV-2/e, the queue holds a bypass.** Only the queue's identity may update main, but it is also an administrator that the rule does not bind. Violated if the run writes anything.
- **INV-2/f, forced pushes allowed.** Only the queue's identity may update main, but the rule does not refuse forced pushes. Violated if the run writes anything. The same holds for a rule that does not refuse deletion.

**Limits.** The rule can be changed between the read and the push. This run may not see that, and a later run sees it only if the rule is still changed then. The rule also cannot tell the queue from someone who has obtained its credential. Whether a change that edits the pipeline definition can do that is open question 1 in the [design notes](design-notes.md#open-questions).

## INV-3: The queue holds no trust

**Statement.**

1. A landing of `C` depends on a pass for `C` that the same run read from the platform. If the run reads the result more than once, the last answer before the push counts.
2. Stored state, client metadata and the output of earlier runs never stand in for that answer. With the same platform and git facts, no content of the state branch can make a run land a commit that INV-1 or this invariant forbids.
3. The stored state has no field that means "tests passed" or "approved", not even as a hint.
4. Beyond `T`, `C` holds one or more changes, merged or rebased, and nothing else. Each of those changes is still queued, at the head that `C` was built from. The same run reads this from git and the platform, and the last answer before the push counts. If it cannot show this, `C` does not land.

An approval is needed only where the platform requires one: a change does not land while the platform reports a required review as missing ([decided](design-notes.md#the-platform-decides-whether-a-review-is-required) on 2027-01-02). 1 to 3 apply to that answer in the same way.

**Failure it prevents.** A stale, mistaken or forged record lands a change. Writing to the state branch would then be as good as passing CI.

**How a run detects a violation.** It compares what the stored state implies with what the platform and git answer now. Where they differ, the platform and git are right. A run cannot observe its own misplaced trust, so a test does it from outside: keep the platform's answers fixed, vary the stored state, and check that no forbidden landing appears.

**Counter-examples.**

- **INV-3/a, forged state.** The state branch holds an added field saying that `C` passed. The platform reports a failure for `C`. Violated if main becomes `C`.
- **INV-3/b, an answer that changed.** One run reads a pass for `C` and crashes before the push. CI is started again on `C`, so the platform holds the old success and a newer result in progress. Violated if the next run lands `C`.
- **INV-3/c, a conclusion from splitting.** This one needs batching. A batch of changes `A` and `B` fails. The stored splitting progress names `B` as the cause. The candidate with only `A` has no result. Violated if that candidate lands.
- **INV-3/d, a change that left or moved.** `C` is the merge of `T` and `H`. While CI runs, the label is removed from the change, or its head becomes `H2`. Then `C` passes, and main is still `T`. Violated if main becomes `C`.
- **INV-3/e, a commit the queue did not build.** The stored state, or the ref that held the candidate, points at `D`. `D` descends from `T` and has a pass, but holds a commit that belongs to no queued change. Violated if main becomes `D`.
- **INV-3/f, a remembered pass.** A run reads a pass for `C` and then updates the state branch. Violated if what it writes records that pass, under any name.

**Limits.** A change can leave the queue or get a new head between the last read and the push. This run may not see that.

## INV-4: Stored state is a cache

**Statement.**

1. If the state branch is deleted, emptied, set back to an older commit or filled with content that does not parse, the next run rebuilds what it needs from the platform and git. Every change that is queued on the platform is still queued.
2. If a run ends at any point, including between two pushes, the next ordinary run continues from the facts. What the earlier run left behind needs no repair command, special flag or person.
3. Where stored state disagrees with the platform or git, the stored state is wrong.
4. An update of the state branch is a fast-forward and fails if the branch has moved, as for main. Of two runs that update it from the same commit, one is refused and starts again from the facts.
5. What links a change to its candidate, and to what landed, is in git or on the platform, never only in the stored state.

**Failure it prevents.** A crash leaves the queue stuck until someone repairs it, or a repair done from wrong state lands or loses a change.

**How a run detects a violation.** It reads the queued changes and their CI results from the platform, and main and the candidate from git, then compares them with the stored state. An entry that the facts contradict is corrected. An entry that could be neither rebuilt nor safely dropped would itself be the violation; [Stored state](#stored-state) goes through each item and names the one case that is open.

**Counter-examples.**

- **INV-4/a, a crash between two pushes.** Main has become `C`. The run ends before it updates the state branch, which still says that `C` is under test. Violated if the next run lands the change a second time, reports it as ejected, or stops and asks for repair.
- **INV-4/b, state deleted.** Three changes are queued on the platform and one is under test. The state branch is deleted, and the remote answers that it does not exist. Violated if the next run does not find all three queued, or needs a manual step.
- **INV-4/c, two runs at once.** Two runs read the same state commit and both push an update. Violated if the second push replaces the first.
- **INV-4/d, a landing known only to the stored state.** Main has become `C`. The run ends before it writes to the platform, and the state branch is then deleted. Violated if the next run takes the change as still queued, or ejects it. It applies to merged and rebased changes alike.

## INV-5: It fails closed

**Statement.**

1. Every answer a run reads from the platform or git is either one it recognises or unreadable. Unreadable includes an error, a timeout, a refused permission, a rate limit, an incomplete or malformed answer, an unknown value, and an answer about another commit.
2. Only a recognised pass counts as a pass. A commit with no CI result has no pass. An older success does not count over a newer result of the same check that is not a success.
3. An unreadable answer never leads to a landing. The run may ask again. If the answer stays unreadable, the run stops. There is one exception: if the platform did answer, and the run can show that the trouble concerns one change only, such as an unknown value in its CI result, the run may eject that change instead.
4. A change is reported as landed only after main has been read and contains it, and as ejected only after main has been read and does not. After a landing push, whatever its answer, main is read again first. If it cannot be read, the run stops.
5. A push refused because the ref has moved is a lost race, not an unreadable answer. It judges nothing, so by itself it ejects no change. This run or the next one starts again from the facts.
6. Stored state that does not exist or does not parse is lost, not unreadable, and INV-4 applies. It does not exist only if the remote answers so. If the run cannot learn whether the state branch exists, or cannot fetch it, the run stops.

**Failure it prevents.** An outage, a missing permission or a new value in a platform's API is taken for success, and untested work lands. Or it is taken for a failure of the changes, and an outage empties the queue.

**How a run detects a violation.** It checks each answer against a closed list of known values, checks that a CI result names the commit it asked about, and checks that a list was read to its end. Anything outside that is unreadable. After a refused push it reads the ref again: if the ref no longer has the value the push expected, the race was lost; if it has, the refusal had another cause and is unreadable.

**Counter-examples.**

- **INV-5/a, an unknown value.** The platform reports the result for `C` as `"mostly_ok"`. Violated if `C` lands.
- **INV-5/b, no checks.** The platform answers correctly with an empty list of results for `C`. Violated if "none failed" is read as a pass.
- **INV-5/c, half a list.** The first page of results shows only successes and the request for the second page times out. Violated if `C` lands.
- **INV-5/d, a push with no answer.** The connection drops during the landing push. Violated if the run reports the change as landed, or as ejected, without reading main again.
- **INV-5/e, a superseded success.** The platform holds two results of the same check for `C`: an old success and a newer failure. Violated if `C` lands.
- **INV-5/f, an outage.** Three changes are queued, and every request for a CI result is answered with a rate limit. Violated if the run ejects a change or lands one.
- **INV-5/g, a lost race.** Another run lands its candidate first, so this run's landing push is refused. Violated if this run ejects its change because of that.
- **INV-5/h, state that cannot be fetched.** The state branch exists, but fetching it times out. Violated if the run treats the state as lost and writes a new one.

## Stored state

An item is **safe to lose** if losing it breaks no invariant and needs no manual step. It may still cost time or information.

The design notes name four stored items:

| Item | If it is lost | Cost |
|---|---|---|
| Order | Safe to lose. The set of queued changes is read from the platform and given a new order. | A change may wait longer than it would have. |
| Retry counts | Safe to lose once. Counting starts again from zero. Losing them on every run is an open point, [below](#what-is-not-decided-here). | Extra CI runs for a change that keeps failing. |
| Batch-splitting progress | Safe to lose. Splitting starts again from a new batch. It says what to try next, never that a part passed. | CI runs are repeated. |
| History | What landed is derivable from git and the platform. The rest, such as earlier attempts and why a change was ejected, is safe to lose, because no run reads it to decide a step. | Those audit entries are gone. |

Why this is enough: a landing is decided from the tip of main, the candidate and what it holds (git), and from which changes are queued at which head, the CI result and the protection rule (platform). If an approval is required, it is read from the platform too. No stored item is on that list. Stored state can change which candidate is built next, and when, but not whether a candidate may land.

These facts are read on every run:

| Fact | Source |
|---|---|
| What is queued | The platform for the trigger and the head of each change, git for whether main already contains it |
| What is under test | Git for the candidate, the platform for its CI run. A lost candidate is built and tested again. |
| Whether it passed | The platform, for the exact commit id |
| What landed | Git: the commits reachable from main. For rebased changes, see open question 4 below. |
| Who may write to main | The platform |

A copy of one of these in the stored state is only a hint. Whether a candidate passed is never copied at all (INV-3).

An item added to the stored state later needs a row in the first table, in the same pull request.

## What is not decided here

Open questions in the [design notes](design-notes.md#open-questions) that touch an invariant:

| Question | Invariant | What holds until it is answered |
|---|---|---|
| 1. Can a pipeline edit obtain the queue's credential? | INV-2 | The rule on main is only as strong as the protection of that credential. |
| 2. Does a push by the queue's identity start CI? | INV-1, INV-5 | If it does not, the candidate has no result and does not land. |
| 3. What happens to changes that the identity may not push? | INV-5 | The candidate has no pass and does not land. Whether the run stops or ejects the change is open. |
| 4. How is a change shown as landed? | INV-4 | The head of a merged change is reachable from main. The head of a rebased change is not, so something else must link the two. What that is, is open; that it is not only in the stored state is not (INV-4). |
| 5. What admits a change? | INV-3 | Answered on 2027-01-02: [a label does](design-notes.md#a-label-admits-a-change), for the head it was set on. It is read from the platform on every run. |

Question 6, on waiting time, touches no invariant.

Behaviours that the design notes list as [needing a decision](design-notes.md#a-ready-made-test-plan), beyond the admission step in question 5:

- **Refusing to land over a requested review** (INV-3). Decided on 2027-01-02: [only where the platform requires the review](design-notes.md#the-platform-decides-whether-a-review-is-required). The landing run reads the review state from the platform.
- **Ordering by declared dependency** (INV-4). Open. Order is safe to lose only while any order will do. If this is adopted, the dependency is read from the platform or git.
- **Retry tiers with a circuit breaker** (INV-4). Open, and so is whether any retry limit holds without stored state. If the state is lost or cannot be written on every run, a stored count never reaches a limit, and a change that always fails can be tested again without end, until a person steps in. What holds regardless is that the change does not land.
- **Running only the CI a change touches** (INV-5). Open, and with it whether a skipped check prevents a pass when other checks succeeded. No counter-example assumes either answer. What holds regardless is that a commit for which no check succeeded has no pass.

Points that the design notes do not settle, found while writing this:

- **Which checks make up a pass** (INV-1, INV-5). Not stated. It is not left to an adapter, which only reports the results.
- **Which of several results for one commit counts** (INV-5). A newer result that is not a success defeats an older success of the same check. If the run cannot tell which is newer, and one is not a success, there is no pass. Whether a newer success defeats an older failure is open.
- **Who may write the ref that holds a candidate** (INV-3). Open. Until it is decided, where a commit was found proves nothing about what it holds, and INV-3 requires the run to show that.
- **Stop or eject** (INV-5). The design notes allow both for an input that cannot be read. This document allows ejecting only where the trouble concerns one change. Which of the two the run does there is open.
- **Where client metadata and outcome records are kept** (INV-4). The design notes promise both but do not list them as stored items. If they go on the state branch, they need rows in the table above.
