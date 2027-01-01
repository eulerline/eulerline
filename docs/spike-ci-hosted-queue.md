# Spike: the queue as a CI job with its own identity

Report for [issue #4](https://github.com/eulerline/eulerline/issues/4). The experiments ran on 2027-01-01 in the public scratch repository [eulerline/scratch-queue](https://github.com/eulerline/scratch-queue), with a GitHub App, `eulerline-queue-spike`, as the queue's identity.

## Summary

Only the GitHub half has been run. Azure DevOps has no verdict yet, see [below](#azure-devops).

**GitHub overall: no-go for the design exactly as written, because of experiment 3.** An app that cannot change the protection rule also cannot see who may bypass it, so a run can never confirm what clause 3 of INV-2 tells it to confirm. Experiments 1, 2, 4, 5 and 6 are go, most of them with a condition. Experiment 7 is a measurement.

| # | Experiment | GitHub verdict |
|---|---|---|
| 1 | Credential isolation | No-go with a repository-level secret. Go when the key exists only as a secret of an environment limited to main. |
| 2 | CI on the candidate | Go |
| 3 | Reading the full protection rule with an identity that cannot change it | No-go as asked |
| 4 | Concurrency | Go with a condition: the push to main is the lock, not a concurrency group |
| 5 | Protection | Go with a condition: the app must be shown to be bound by the rules against forced pushes and deletion |
| 6 | Crash | Go with a condition: something must clean up candidate branches |
| 7 | Latency | Measured: median 4 s for a dispatched run, 3 s for a run started by a push, in one ten-minute window |

Four findings change the design:

1. **The bypass list is hidden from the queue.** The app reads the rules on main, but of the bypass list it learns only whether it can bypass the rule itself. INV-2 needs a decision.
2. **The key must live only in an environment limited to main.** A repository-level copy reaches any branch. The environment also refuses runs started by a pull request event, so the queue cannot hold its key in such a run.
3. **A workflow concurrency group loses runs.** Of ten runs sent at once to one group, eight were cancelled.
4. **The app's right to update main came as a bypass of the whole ruleset.** That ruleset also holds the rules against forced pushes and deletion. Clause 2 of INV-2 does not allow the queue such a bypass.

## How to read the claims

- **Observed**: it happened in the spike. The link goes to the run that shows it. A few observations were made from a workstation or from the repository itself, and say so.
- **Documented only**: taken from documentation, not tried here.
- **Not run**: nobody tried it. No conclusion is drawn.

The plan was to stop a host at the first no-go. Experiments 4 to 7 were run on GitHub all the same. Their results do not soften the no-go of experiment 3.

## Setup

- Ruleset `protect-main` on the default branch, active. For experiments 1 to 3 it refused deletion and non-fast-forward pushes. Before experiment 4 the rule "restrict updates" was added. The only entry in its bypass list was the app, with mode `always`.
- The app was installed on the scratch repository only. Observed: [53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910).
- The app's private key was a repository-level Actions secret. For the second half of experiment 1 the key was also stored as a secret of an environment named `queue`, whose deployment branches are limited to main.

**How the credential was handled.** The key was used only inside the scratch workflows. The probes print whether a key is available, as `true` or `false`, and never the value. Where a log lists the key as an input, it is masked. The saved logs were searched for the header of a private key, and none contains one.

## Experiment 1: credential isolation

**Asked.** Can a change that edits the pipeline definition obtain the queue's credential? This is open question 1 in the [design notes](design-notes.md#open-questions).

**Done.** A probe workflow reported whether the key was available. It was run from main, from a branch that edits the probe, from a candidate branch and from pull requests. Then the same was done with the key in the environment.

**Observed with the repository-level secret.** Every run got the key:

| Started by | Definition | Key available | Run |
|---|---|---|---|
| Push to main | from main | true | [53184387922](https://github.com/eulerline/scratch-queue/actions/runs/53184387922) |
| Push to another branch | edited on that branch | true | [53184388974](https://github.com/eulerline/scratch-queue/actions/runs/53184388974) |
| Push to another branch | unedited | true | [53199067661](https://github.com/eulerline/scratch-queue/actions/runs/53199067661) |
| The app's push of a candidate | unedited | true | [53184406038](https://github.com/eulerline/scratch-queue/actions/runs/53184406038) |
| Pull request, same repository | edited | true | [53199086322](https://github.com/eulerline/scratch-queue/actions/runs/53199086322) |
| Pull request, same repository | unedited | true | [53199080024](https://github.com/eulerline/scratch-queue/actions/runs/53199080024) |

**Observed with the environment secret:**

| Started by | Job | Result | Run |
|---|---|---|---|
| Push to main | with the environment | key available: true | [53199059881](https://github.com/eulerline/scratch-queue/actions/runs/53199059881) |
| Dispatch on main | with the environment | key available: true | [53199067585](https://github.com/eulerline/scratch-queue/actions/runs/53199067585) |
| Push to a branch that edits the probe | with the environment | refused before any step | [53199067566](https://github.com/eulerline/scratch-queue/actions/runs/53199067566) |
| Push to a branch that edits the probe | without the environment | key available: false | [53199067566](https://github.com/eulerline/scratch-queue/actions/runs/53199067566) |
| Dispatch on that branch | with the environment | refused before any step | [53199071187](https://github.com/eulerline/scratch-queue/actions/runs/53199071187) |
| Pull request from that branch | with the environment | refused before any step | [53199080057](https://github.com/eulerline/scratch-queue/actions/runs/53199080057) |
| Pull request from another branch | with the environment | refused before any step | [53199086063](https://github.com/eulerline/scratch-queue/actions/runs/53199086063) |

GitHub's reason for the refused push was "Branch attack/env is not allowed to deploy to queue due to environment protection rules". For a pull request the refused branch is `refs/pull/<n>/merge`. A refused job ran no step, so it has no step log; the reason was noted from the run.

Three runs in the first table, the unedited probe on another branch and the two pull requests, were made after the key was in the environment. The repository-level copy was still there and still leaked. Adding the environment is not enough; the repository-level copy has to go.

**Limits.**

- The account that edited the pipeline is an administrator of the scratch repository. The same attempt by an account with write access only was not run.
- A pull request from a fork was not run. Documented only: such a pull request gets no secrets.
- The queue prototype of experiments 4 to 6 used the repository-level key. A whole queue run on the environment key was not run.
- Who may change the environment or its branch limit was not tested. Documented only: a repository administrator can.
- Required reviewers on the environment were not tested.

**Verdict.** No-go with a repository-level secret. Go when the key exists only as a secret of an environment limited to main.

## Experiment 2: CI on the candidate

**Asked.** Does a push of a candidate by the queue's identity start CI on that exact commit? Without it, clause 2 of INV-1 can never be met.

**Done.** One workflow pushed a candidate branch twice: once as the app and once with the built-in job token.

**Observed.**

- The app pushed commit `9673ae4` in [53184390535](https://github.com/eulerline/scratch-queue/actions/runs/53184390535). That push started the test run [53184406022](https://github.com/eulerline/scratch-queue/actions/runs/53184406022), which reports the same commit id and passed.
- The job token pushed commit `cb9b7e7` in [53184394379](https://github.com/eulerline/scratch-queue/actions/runs/53184394379). The list of runs shows none for that branch. This was tried once.

**Not run.** A candidate that contains a change to a workflow file (open question 3 in the design notes). Reading the result of the test run with the app's token.

**Verdict.** Go. The queue needs its own identity for this; the built-in job token will not do.

## Experiment 3: reading the protection rule

**Asked.** Can an identity that cannot change the protection rule on main read all of it, the bypass list included?

**Done.** One workflow made the same requests with the app's token and with the built-in job token. It ran twice: before "restrict updates" was added ([53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910)) and after ([53199369753](https://github.com/eulerline/scratch-queue/actions/runs/53199369753)). The answers below were the same both times, apart from the added rule.

**Observed.**

| Request | App | Job token |
|---|---|---|
| List the rulesets | 200 | 200 |
| Read the ruleset | 200, no `bypass_actors` field | 200, no `bypass_actors` field |
| `current_user_can_bypass` in that answer | `always` | `never` |
| Read the rules that apply to main | 200 | 200 |
| Read classic branch protection | 403 | 403 |
| Change the ruleset | 403 | 403 |
| Create a ruleset | 403 | 403 |

So the app can read that the rule is active, which rules it holds, and whether the app itself can bypass it. It cannot read who else can. The answer does not say that something was left out; the field is just missing.

The list does exist: when an administrator created the ruleset from a workstation, the response contained `bypass_actors`. There is no run to link.

**Not run.** The same read by an app with administration write. It is expected to get the list, but it could then also change the rule that is meant to bind it.

### What this means for INV-2

[INV-2](invariants.md#inv-2-only-the-queues-identity-writes-to-main) has three clauses. **Clause 3 cannot be satisfied as written** on GitHub by an identity that cannot change the rule:

> Each run confirms 1 and 2 by reading the platform before its first write, to git or to the platform. If it cannot confirm them, it stops without having written anything.

- **Confirming clause 1** ("The platform rejects every update of main by any other identity, administrators included") needs the full list of who may bypass the rule. The app does not get it. A second writer in that list, as in INV-2/a, would look exactly like a correct setup.
- **Confirming clause 2** ("The queue's identity has ordinary write access and no bypass") is about the app itself, and the app does get an answer about itself. With the ruleset used here, that answer is `always`, which does not confirm the clause. See [experiment 5](#experiment-5-protection).

A run that follows clause 3 would therefore stop every time and land nothing. A run that reads the missing field as "nobody else" would break INV-2, and INV-5 as well, which treats an incomplete answer as unreadable.

Clause 1 itself is not disproved. The platform did refuse the other identities that were tried. What is missing is a way for the run to confirm it.

This report does not change `invariants.md`. The options are under [open questions](#open-questions-for-the-design).

**Verdict.** No-go as asked.

## Experiment 4: concurrency

**Asked.** When several runs start at once, is a change lost or landed twice?

**Done.** A minimal queue run builds a candidate on main, pushes it to a candidate branch and then pushes the same commit to main. If that is refused, it starts again from the new main. Ten runs were started at once, first each on its own, then all in one workflow concurrency group.

**Observed, each run on its own.** All ten landed. Main holds [exactly one commit per change](https://github.com/eulerline/scratch-queue/commits/main) and no merge commits. The ten runs needed 33 candidates, because 23 landings were refused:

| Change | Attempts | Run |
|---|---|---|
| a1 | 2 | [53184999131](https://github.com/eulerline/scratch-queue/actions/runs/53184999131) |
| a2 | 8 | [53184998528](https://github.com/eulerline/scratch-queue/actions/runs/53184998528) |
| a3 | 1 | [53184998728](https://github.com/eulerline/scratch-queue/actions/runs/53184998728) |
| a4 | 3 | [53184998732](https://github.com/eulerline/scratch-queue/actions/runs/53184998732) |
| a5 | 5 | [53184998850](https://github.com/eulerline/scratch-queue/actions/runs/53184998850) |
| a6 | 3 | [53184999197](https://github.com/eulerline/scratch-queue/actions/runs/53184999197) |
| a7 | 2 | [53184999212](https://github.com/eulerline/scratch-queue/actions/runs/53184999212) |
| a8 | 4 | [53184998791](https://github.com/eulerline/scratch-queue/actions/runs/53184998791) |
| a9 | 3 | [53185000772](https://github.com/eulerline/scratch-queue/actions/runs/53185000772) |
| a10 | 2 | [53184998893](https://github.com/eulerline/scratch-queue/actions/runs/53184998893) |

**Observed, one concurrency group** with `cancel-in-progress: false`. Two runs landed their change: [53185191179](https://github.com/eulerline/scratch-queue/actions/runs/53185191179) and [53185191928](https://github.com/eulerline/scratch-queue/actions/runs/53185191928). GitHub cancelled the other eight before they started: [53185190893](https://github.com/eulerline/scratch-queue/actions/runs/53185190893), [53185190942](https://github.com/eulerline/scratch-queue/actions/runs/53185190942), [53185190985](https://github.com/eulerline/scratch-queue/actions/runs/53185190985), [53185191060](https://github.com/eulerline/scratch-queue/actions/runs/53185191060), [53185191072](https://github.com/eulerline/scratch-queue/actions/runs/53185191072), [53185191124](https://github.com/eulerline/scratch-queue/actions/runs/53185191124), [53185191285](https://github.com/eulerline/scratch-queue/actions/runs/53185191285) and [53185191344](https://github.com/eulerline/scratch-queue/actions/runs/53185191344). The group kept one running and one waiting run. It cannot be the queue's serialisation.

**Limits.**

- The prototype did not wait for the test run before it landed. The experiment proves the locking, not INV-1 as a whole.
- The landing was an ordinary push without a lease. [INV-1](invariants.md#inv-1-the-tested-commit-is-the-landed-commit) says that is not enough, and INV-1/d shows why. A push with a lease was not run.
- The prototype prints "main moved" for every refused landing, whatever the cause. Git's own reason is visible for 7 of the 23; for the other 16 the message is cut off. The commit order and the log times fit a lost race in all 23. Clause 5 of INV-5 needs the real queue to tell a lost race from another refusal.
- With tests in the loop, every lost race would cost a CI run. That was not measured.

**Verdict.** Go with a condition: the push to main is the lock, and no run is trusted to a concurrency group.

## Experiment 5: protection

**Asked.** Does the platform let the app fast-forward main and refuse everyone else, administrators included?

**Observed.**

- The app fast-forwards main with "restrict updates" on, for example in [53184998728](https://github.com/eulerline/scratch-queue/actions/runs/53184998728) and in every other landing of experiments 4 and 6.
- The built-in job token, with `contents: write`, is refused: "GH013: Repository rule violations found for refs/heads/main" and "Cannot update this protected ref". Run [53184994856](https://github.com/eulerline/scratch-queue/actions/runs/53184994856).
- An administrator who is not in the bypass list is refused too: "push declined due to repository rule violations". Pushed from a workstation, so there is no run to link.
- An administrator can still change the ruleset. During the spike one switched it off for a single push to main and then on again. Done from a workstation, so there is no run to link.

**The app's bypass is wider than it should be.** In the ruleset used here, the bypass entry applies to the whole ruleset, and that ruleset also holds the rules against deletion and non-fast-forward pushes. The app's own answer is `always` ([53199369753](https://github.com/eulerline/scratch-queue/actions/runs/53199369753)). INV-2 accepts the right to fast-forward main as the grant, even when it is written as an exception. It does not accept a right to force a push or delete main; that is INV-2/e.

**Not run.**

- A forced push to main, or a deletion of main, by the app.
- Two rulesets: one that restricts updates, with the app as the exception, and one against forced pushes and deletion, with no exception.
- A merge into main through the platform's interface or API.

**Limit.** Candidate branches are not protected. Any writer can push to them. [INV-3](invariants.md#inv-3-the-queue-holds-no-trust) already requires the run to show what a candidate holds and not trust the branch it came from.

**Verdict.** Go with a condition: before the design relies on it, the app must be shown to be refused a forced push and a deletion.

## Experiment 6: crash

**Asked.** If a run stops halfway, does the next one continue without a manual step? This is clause 2 of [INV-4](invariants.md#inv-4-stored-state-is-a-cache). Issue #4 files it under INV-5.

**Observed.**

1. Run [53185333323](https://github.com/eulerline/scratch-queue/actions/runs/53185333323) pushed a candidate for change c1 and was cancelled before the landing. Main did not contain c1.
2. The next run, [53185425418](https://github.com/eulerline/scratch-queue/actions/runs/53185425418), built a new candidate and landed it on its first attempt. No repair was needed in between.
3. A third run for the same change, [53185518890](https://github.com/eulerline/scratch-queue/actions/runs/53185518890), printed "already landed: c1" and added no commit.

**Left behind.** The stopped run's candidate branch is still there. The prototype never removes a candidate branch.

**Not run.** A stop between the landing and the end of the run. The prototype stores nothing after the landing, so INV-4/a is not covered. A runner that is killed and not cancelled.

**Verdict.** Go with a condition: candidate branches need a cleanup that does not depend on the run that made them.

## Experiment 7: latency

The time from the creation of a run to the start of its first job, from the timestamps of the runs themselves:

| Started by | Runs | Min | Median | 90th percentile | Max |
|---|---|---|---|---|---|
| Dispatch | 18 | 3 s | 4 s | 18 s | 22 s |
| Push | 92 | 1 s | 3 s | 13 s | 23 s |

With 18 dispatched runs, the 90th percentile is 18 s or 20 s depending on the method. Thirteen of the 18 took 3 or 4 s, and five took 15 to 22 s. One of those five, [53185191928](https://github.com/eulerline/scratch-queue/actions/runs/53185191928) at 15 s, was waiting for the run ahead of it in the concurrency group. The slowest dispatch was [53185000772](https://github.com/eulerline/scratch-queue/actions/runs/53185000772).

From sending a dispatch to the creation of the run took about 2 to 3 s, by the clock of the workstation that sent it.

**Conditions.** GitHub-hosted `ubuntu-latest` runners, a public repository, all runs created between 18:59 and 19:09 UTC on one evening. Much of the load was the spike's own bursts. Runs that were cancelled are not in the numbers.

**Not measured.** Schedule triggers, private repositories, busy hours. Open question 6 in the design notes, whether a timer alone is fast enough, is therefore not answered.

**Verdict.** No threshold was set, so there is no go or no-go. The numbers are as above.

## Minimum permissions

The app's permission list was not read in the spike. It could only be probed. What follows is an upper bound that was enough for the prototype, not a proven minimum.

**The app's token was able to:**

- push candidate branches ([53184390535](https://github.com/eulerline/scratch-queue/actions/runs/53184390535))
- fast-forward main, with the app in the ruleset's bypass list ([53184998728](https://github.com/eulerline/scratch-queue/actions/runs/53184998728))
- list and read rulesets, without the bypass list, and read the rules on main ([53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910))

**It was refused:**

- changing or creating a ruleset, and reading classic branch protection ([53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910))

Two narrower facts were observed with the built-in job token:

- In a public repository, reading the ruleset needs no more than read access to contents and metadata. The job token had only those in [53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910) and got the same answers as the app, except about its own bypass.
- The queue workflow itself needs nothing from the job token beyond read access to metadata. It ran with `permissions: {}`, which left the token only that, for example in [53184998528](https://github.com/eulerline/scratch-queue/actions/runs/53184998528).

**Not run, so not covered:** reading a CI result, reading a change request or its label, writing feedback, and pushing a change to a workflow file. A real queue needs the first three, so the prototype's permissions may not be enough for it.

## Paid plan

No refusal seen in the spike named a plan. All runs were in a public repository. Rulesets, the bypass entry for an app, and an environment limited to main were available there.

Not checked: whether the same is available in a private repository, and on which plan. This matters, because private repositories below Enterprise are part of the gap the [design notes](design-notes.md#why-build-it) describe.

## Azure DevOps

Not yet run, for all seven experiments. The operator chose to see the GitHub result first, and to decide afterwards how the spike gets access there. This report makes no claim about Azure DevOps.

## Open questions for the design

None of these is decided here.

1. **What replaces the check in clause 3 of INV-2 on GitHub?** The evidence leaves these options open:
   - The run confirms only what it can read: the rule is active, which rules it holds, and the app's own bypass. Who else may bypass it is then outside what a run can promise, and INV-2 would have to say so.
   - Another identity, with the right to read the list, checks it outside the queue's run. Not run. The queue would then rely on an answer it did not read itself.
   - The app gets administration write and reads the list itself. Not run. The queue could then change its own rule.
2. **Do two rulesets give the app the right to fast-forward main and nothing more?** Would the app then read `never` for the ruleset against forced pushes and deletion, and so confirm clause 2 of INV-2? Not run.
3. **What wakes the queue?** An environment limited to main refused runs started by pull request events. So a label on a change request cannot wake the queue through a pull request event if that run needs the key. A dispatch on main and a push to main did get the key. Other events were not tried.
4. **Does a cancelled waiting run matter when a run serves the whole queue?** In the prototype one run carried one change, so a cancelled run was a change that did not land. Runs that read the whole queue were not tried.
5. **Who removes candidate branches, and who may write to them?**
6. **How many lost races are acceptable once each one costs a CI run?** One change out of ten needed eight attempts here.

## How to reproduce

The workflows are on main of the [scratch repository](https://github.com/eulerline/scratch-queue), under `.github/workflows`:

| Workflow | Experiment | Started by |
|---|---|---|
| `probe-secret.yml` | 1, repository-level secret | push, pull request, dispatch |
| `probe-env.yml` | 1, environment secret | push, pull request, dispatch |
| `queue-push.yml` | 2, pushes a candidate; `mode` is `app` or `builtin` | dispatch |
| `ci.yml` | 2, the test run on a candidate branch | push to `candidate/**` |
| `read-rule.yml` | 3 | dispatch |
| `queue-run.yml` | 4 and 6, the minimal queue | dispatch |
| `protect-probe.yml` | 5, the job token pushes to main | dispatch |

The edited probes are on the branches `attack/edit-pipeline` and `attack/env`.

- **Experiment 4:** start `queue-run.yml` ten times at once with ten new values of `change`, with `group` set to `none` and then to `serial`.
- **Experiment 6:** start it with `hold` set to true, cancel it after it prints "holding before landing", then start it twice more with the same `change`.
- **Experiment 7:** compare the creation time of each run with the start time of its first job.

The landing step of the prototype is one push of the candidate's commit id. If it is refused, the loop starts again from a fresh main:

```sh
git push -q origin "$sha:refs/heads/main"
```
