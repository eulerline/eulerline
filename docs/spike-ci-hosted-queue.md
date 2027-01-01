# Spike: the queue as a CI job with its own identity

Report for [issue #4](https://github.com/eulerline/eulerline/issues/4). The experiments ran on 2027-01-01 in the public scratch repository [eulerline/scratch-queue](https://github.com/eulerline/scratch-queue), with a GitHub App, `eulerline-queue-spike`, as the queue's identity.

## Summary

Only the GitHub half has been run. Azure DevOps has no verdict yet, see [below](#azure-devops).

**GitHub overall: no-go for the setup that was tried, because of experiment 3. This is not a no-go for the design in general.** The app could not read who may bypass the ruleset on main, so its run could not confirm clause 3 of INV-2. Other ways to read the protection were not run. INV-2 should not be amended before they are.

| # | Experiment | GitHub verdict |
|---|---|---|
| 1 | Credential isolation | No-go with a repository-level secret. Go for a change that has not landed, when the key is a secret of an environment limited to main and no other copy exists. That setup as a whole was not run, and the go has [conditions](#conditions-on-the-go). |
| 2 | CI on the candidate | Go with a condition: the app must be shown to read the result for the exact commit. Not run. |
| 3 | Reading the full protection rule with an identity that cannot change it | No-go for what was tried: a ruleset, read over REST, by an app that appears to have no Administration permission |
| 4 | Concurrency | Go for "no change is lost", with the push to main as the lock. Whether one change can land twice was not exercised. |
| 5 | Protection | Go for fast-forwarding main and for refusing the two identities tried. No-go for the single ruleset used, because the app bypasses its rules against forced pushes and deletion. |
| 6 | Crash | Go for a run cancelled before its landing, tried once. Something must clean up candidate branches. |
| 7 | Latency | Measured, no verdict: median 4 s for a dispatched run, 3 s for a run started by a push, in one ten-minute window |

Findings that matter for the design:

1. **The bypass list was hidden from the app.** It learned only whether it can bypass the ruleset itself.
2. **A repository-level key reached every branch that was tried.** From an environment limited to main, the key was refused to the one other branch that was tried, by push and by dispatch, and to two `pull_request` runs.
3. **The definition on main gets the key.** So a change to the key-holding workflow is dangerous once it lands, and the queue is what lands changes.
4. **With default settings, a concurrency group loses runs.** Of ten runs sent at once to one group, eight were cancelled.
5. **The app's right to update main came as a bypass of the whole ruleset.** Clause 2 of INV-2 does not allow the queue that.

Decisions for the operator. The details are under [open questions](#open-questions-for-the-design), with the same numbers:

1. **How does a run confirm who may write to main?** Run the untried routes first (recommended), or amend INV-2, or let another identity do the check, or give the app the right to change its own rule.
2. **Which protection setup binds the app?** Try two rulesets, or try classic branch protection.
3. **Who controls a change to the key-holding workflow?** Keep such changes out of the queue, or put an approval in front of the key, such as required reviewers on the environment. Documented only: in a private repository, required reviewers need GitHub Enterprise.
4. **What wakes the queue?** A dispatch or a push to main, which got the key. A timer or `pull_request_target`, which were not run; the second is also a risk.
5. **Is Azure DevOps run next, and with what access?**

## How to read the claims

- **Observed**: it happened in the spike. The link goes to the run that shows it. A few observations have another source, such as a workstation, the API or a settings page, and say so.
- **Documented only**: taken from what GitHub publishes, not tried here. The page is linked where it was recorded.
- **Not run**: nobody tried it. No conclusion is drawn.

The plan was to stop a host at the first no-go. Experiments 4 to 7 were run on GitHub all the same. Their results do not soften the no-go of experiment 3.

## Setup

The configuration changed during the day. Times are UTC.

| When | Configuration | Runs made with it |
|---|---|---|
| From 18:59 | Ruleset `protect-main` on the default branch, active, refuses deletion and non-fast-forward pushes. The key is a repository-level secret. | Experiment 1 with the repository-level secret (first three rows), experiment 2, first run of experiment 3 |
| From 19:04 | The rule "restrict updates" has been added to the same ruleset. The environment `queue` exists, still without a secret. | Experiments 4, 5 and 6 |
| From 21:01 | The key is also stored as a secret of the environment. The repository-level copy is still there. | Experiment 1 with the environment, the last three rows with the repository-level secret, second run of experiment 3 |
| Checked at 21:16 | The operator has deleted the repository-level secret. | None |

- The only entry in the ruleset's bypass list was the app, with mode `always`, from the start.
- The environment's only deployment rule was the exact branch name `main`. Its setting that lets administrators bypass the rules was left at the default, which is on. Both were read through the API, so there is no run to link.
- **Where the app is installed**, read by the operator on the app's installation page and not shown by a run: "Only select repositories", with one selected, `eulerline/scratch-queue`. The page adds that the installation also includes public repositories, read-only.

**How the credential was handled.** The key was used only inside the scratch workflows. The probes print whether a key is available, as `true` or `false`, and never the value. Where a log lists the key as an input, it is masked. The saved logs were searched for the header of a private key and for strings shaped like a GitHub token. None was found.

**What is left.** The repository-level copy is gone, as checked through the API. The key itself was not revoked: the environment secret still holds it. Runs on other branches could get that key during the spike. It should be revoked before the app is installed on any other repository.

## Experiment 1: credential isolation

**Asked.** Can a change that edits the pipeline definition obtain the queue's credential? This is open question 1 in the [design notes](design-notes.md#open-questions).

**Done.** Two probe workflows reported whether a key was available. Each reads its own secret:

- `probe-secret` reads the repository-level secret `QUEUE_APP_PRIVATE_KEY`. It ran on main, on other branches, on candidate branches and for pull requests.
- `probe-env` reads the environment secret `QUEUE_APP_KEY_ENV`. It has six runs: two on main, two on a branch that edits it, and two for pull requests. It was not run on a candidate branch.

**Observed with the repository-level secret.** Every run listed here got the key:

| Started by | Definition | Key available | Run |
|---|---|---|---|
| Push to main | from main | true | [53184387922](https://github.com/eulerline/scratch-queue/actions/runs/53184387922) |
| Push to another branch | edited on that branch | true | [53184388974](https://github.com/eulerline/scratch-queue/actions/runs/53184388974) |
| The app's push of a candidate | unedited | true | [53184406038](https://github.com/eulerline/scratch-queue/actions/runs/53184406038) |
| Push to another branch | unedited | true | [53199067661](https://github.com/eulerline/scratch-queue/actions/runs/53199067661) |
| `pull_request`, same repository | unedited | true | [53199080024](https://github.com/eulerline/scratch-queue/actions/runs/53199080024) |
| `pull_request`, same repository | edited | true | [53199086322](https://github.com/eulerline/scratch-queue/actions/runs/53199086322) |

**Observed with the environment secret:**

| Started by | Job | Result | Run |
|---|---|---|---|
| Push to main | with the environment | key available: true | [53199059881](https://github.com/eulerline/scratch-queue/actions/runs/53199059881) |
| Dispatch on main | with the environment | key available: true | [53199067585](https://github.com/eulerline/scratch-queue/actions/runs/53199067585) |
| Push to a branch that edits the probe | with the environment | refused before any step | [53199067566](https://github.com/eulerline/scratch-queue/actions/runs/53199067566) |
| Push to a branch that edits the probe | without the environment | environment key available: false | [53199067566](https://github.com/eulerline/scratch-queue/actions/runs/53199067566) |
| Dispatch on that branch | with the environment | refused before any step | [53199071187](https://github.com/eulerline/scratch-queue/actions/runs/53199071187) |
| `pull_request` from that branch | with the environment | refused before any step | [53199080057](https://github.com/eulerline/scratch-queue/actions/runs/53199080057) |
| `pull_request` from another branch | with the environment | refused before any step | [53199086063](https://github.com/eulerline/scratch-queue/actions/runs/53199086063) |

GitHub's reason for the refused push was: Branch "attack/env" is not allowed to deploy to queue due to environment protection rules. For the pull requests, the refused branch was `refs/pull/1/merge` and `refs/pull/2/merge`. A refused job ran no step, so it has no step log; the reason was read from the run's annotations.

The `false` in the job without the environment shows only that the environment secret is withheld from such a job. It says nothing about the repository-level copy. That copy was still there and still leaked: the last three runs of the first table were made after the key was in the environment. Adding the environment is not enough; the repository-level copy has to go.

**The setup in the verdict was never run as a whole.** The repository-level copy existed during every run of the spike. The queue prototype of experiments 4 to 6 used that copy, not the environment key. The copy was deleted after the runs, and nothing has been run since.

### Conditions on the go

The go covers a change that has not landed. It depends on all of these. None of them was tested as a control.

- **A landed change gets the key.** Main's definition got the key in both runs on main, and the environment does not ask how that definition got there. So the queue must not land a change to the key-holding workflow, or to anything that workflow executes, without a control outside the queue. That control is not designed and not tested.
- **Dispatch inputs are untrusted.** Documented only: any account with write access can dispatch main's workflow with inputs of its choice. The environment rule names a branch, not a person or an input, and a dispatch on main did get the key ([53199067585](https://github.com/eulerline/scratch-queue/actions/runs/53199067585), sent by an administrator). An input may name a change. Whether that change is queued and has passed is something the run must read itself, as [INV-3](invariants.md#inv-3-the-queue-holds-no-trust) requires. The prototype did not check that.
- **The job with the key executes no code from a candidate or a change,** and uses no cache or artifact from another run. Otherwise that code could take the key or the app's token.
- **What the job calls is pinned by commit,** and the app's token is narrowed to the permissions the job needs. The prototype pinned both actions it uses. It did not narrow the token, and it left the checkout credentials persisted, so later steps in the job could use the token.
- **The job with the key runs on a GitHub-hosted runner,** as every run here did. Documented only: a self-hosted runner does not isolate jobs, even with an environment ([environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)), so code left by another job could take the key. Not run.
- **The environment keeps an exact rule for `main`.** Turning administrator bypass off is advisable. Documented only: a wildcard would widen the rule, and the alternative setting "protected branches only" lets every branch in if the repository has no branch protection rules.
- **Main itself is protected.** Whoever can update main can also obtain the key, see [experiment 5](#experiment-5-protection).

**Documented only: other events.** `pull_request_target`, `workflow_run` and `issue_comment` run on the ref of the default branch. An environment limited to main therefore does not stop them (for `pull_request_target`, see the [GitHub changelog](https://github.blog/changelog/2025-11-07-actions-pull_request_target-and-environment-branch-protections-changes/)). These three are examples. The same holds for every event whose ref is the default branch, such as `check_suite`, `status` and `issues` ([events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)). An outsider can control the input of the first three and of `issues`, and `pull_request_target` also fires for pull requests from forks. None of these events was run.

**Not run.**

- The environment as the only place that holds the key, and a whole queue run on the environment key.
- A candidate branch pushed by the app, against the environment. This is the queue's own path.
- The same attempts by an account with write access only. The account that edited the pipeline is an administrator of the scratch repository.
- A tag named `main`.
- Whether an account with write access can overwrite a secret. Documented only, and the pages differ: the REST page for environment secrets asks for collaborator access, while the how-to [Using secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) asks for admin access to create an environment secret in an organization repository.
- Whether administrator bypass overrides the branch rule, and required reviewers on the environment. For their plan limit, see [paid plan](#paid-plan).
- A pull request from a fork. Documented only: with `pull_request` it gets no secrets, and with `pull_request_target` it does.

**Verdict.** No-go with a repository-level secret. Go for a change that has not landed, when the key exists only as a secret of an environment limited to main, under the conditions above. That go is put together from separate probes, not from one run of the final setup.

## Experiment 2: CI on the candidate

**Asked.** Does a push of a candidate by the queue's identity start CI on that exact commit? Without it, clause 2 of INV-1 can never be met.

**Done.** One workflow pushed a candidate branch twice: once as the app and once with the built-in job token.

**Observed.**

- The app pushed commit `9673ae4` in [53184390535](https://github.com/eulerline/scratch-queue/actions/runs/53184390535). That push started the test run [53184406022](https://github.com/eulerline/scratch-queue/actions/runs/53184406022), which reports the same commit id and passed.
- The job token pushed commit `cb9b7e7` in [53184394379](https://github.com/eulerline/scratch-queue/actions/runs/53184394379). The list of runs, read through the API, shows none for that branch.

**Limits.**

- The job token was tried with one push. Documented only: events that dispatch a workflow are an exception for that token. They were not run.
- The test run uses the candidate's own workflow definition. So a change can alter the test that judges it, and could make itself pass. Nothing here addresses that.

**Not run.** Reading the result of the test run with the app's token; the prototype never waited for a result. A candidate that contains a change to a workflow file (open question 3 in the design notes).

**Verdict.** Go with a condition: the app must be shown to read the result for the exact commit. Clause 2 of INV-1 needs that answer, and without it the queue lands nothing. In the one trial, a push by the built-in job token did not start CI.

## Experiment 3: reading the protection rule

**Asked.** Can an identity that cannot change the protection rule on main read all of it, the bypass list included?

**Done.** One workflow made the same REST requests with the app's token and with the built-in job token. It ran twice: before "restrict updates" was added ([53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910)) and after ([53199369753](https://github.com/eulerline/scratch-queue/actions/runs/53199369753)). The answers below were the same both times, apart from the added rule.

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

So this app can read that the rule is active, which rules it holds, and whether the app itself can bypass it. It could not read who else can. The answer does not say that something was left out; the field is just missing.

The list does exist: when an administrator created the ruleset from a workstation, the response contained `bypass_actors`. There is no run to link.

**Documented only.**

- `bypass_actors` is returned only to a caller with write access to the ruleset ([rules API](https://docs.github.com/en/rest/repos/rules)). That fits what was observed. If it holds for every app, no app that cannot change a ruleset can read its bypass list this way.
- Reading classic branch protection needs the Administration read permission ([branch protection API](https://docs.github.com/en/rest/branches/branch-protection)). The 403 therefore indicates that this app had no Administration permission.
- With that permission, the same endpoint returns who may push to the branch, apps included, whether administrators are bound, and whether forced pushes and deletions are allowed. Administration read cannot change the rule. See also [protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
- The protected branches page says that people and apps with admin permissions are always able to push to a protected branch. It also says that the restrictions can be applied to administrators. Which holds for the push restriction is not clear from the page. If administrators can always push, clause 1 of INV-2 is not met, and the answer to the app may not show it.

**Not run.**

- The ruleset read by an app with Administration read.
- Classic branch protection configured on main, with the restrictions applied to administrators: read by an app with Administration read, and a push to main by an administrator. This may satisfy clause 3 of INV-2 only if that push is refused.
- The `bypassActors` field of a ruleset in the GraphQL API.
- The ruleset read by an app with Administration write. That app could then also change the rule that is meant to bind it.

### What this means for INV-2

[INV-2](invariants.md#inv-2-only-the-queues-identity-writes-to-main) has three clauses. The setup tried here cannot satisfy clause 3:

> Each run confirms 1 and 2 by reading the platform before its first write, to git or to the platform. If it cannot confirm them, it stops without having written anything.

- **Confirming clause 1** ("The platform rejects every update of main by any other identity, administrators included") needs the full list of who may bypass the rule. The app did not get it. A second writer in that list, as in INV-2/a, would look exactly like a correct setup.
- **Confirming clause 2** ("The queue's identity has ordinary write access and no bypass") is about the app itself, and the app does get an answer about itself. With the ruleset used here, that answer is `always`, which does not confirm the clause. See [experiment 5](#experiment-5-protection).

With this setup, a run that follows clause 3 would stop every time and land nothing. A run that reads the missing field as "nobody else" would break INV-2, and INV-5 as well, which treats an incomplete answer as unreadable.

The spike does not show that clause 3 cannot be met on GitHub. This report does not change `invariants.md`, and recommends no change to it before the routes above are run.

**Verdict.** No-go for what was tried: a ruleset, read over REST, by an app that appears to have no Administration permission.

## Experiment 4: concurrency

**Asked.** When several runs start at once, is a change lost or landed twice?

**Done.** A minimal queue run builds a candidate on main, pushes it to a candidate branch and then pushes the same commit to main. If that is refused, it starts again from the new main. Ten runs were started at once, first each on its own, then all in one workflow concurrency group. Each run carried a different change.

**Observed, each run on its own.** All ten landed. Main holds [exactly one commit per change](https://github.com/eulerline/scratch-queue/commits/dafabc7f3c0055384c11dca3cd9d2c5e59e0a3de) and no merge commits. The ten runs needed 33 candidates, because 23 landings were refused:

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

**Observed, one concurrency group** with `cancel-in-progress: false` and otherwise default settings. Two runs landed their change: [53185191179](https://github.com/eulerline/scratch-queue/actions/runs/53185191179) and [53185191928](https://github.com/eulerline/scratch-queue/actions/runs/53185191928). GitHub cancelled the other eight before they started: [53185190893](https://github.com/eulerline/scratch-queue/actions/runs/53185190893), [53185190942](https://github.com/eulerline/scratch-queue/actions/runs/53185190942), [53185190985](https://github.com/eulerline/scratch-queue/actions/runs/53185190985), [53185191060](https://github.com/eulerline/scratch-queue/actions/runs/53185191060), [53185191072](https://github.com/eulerline/scratch-queue/actions/runs/53185191072), [53185191124](https://github.com/eulerline/scratch-queue/actions/runs/53185191124), [53185191285](https://github.com/eulerline/scratch-queue/actions/runs/53185191285) and [53185191344](https://github.com/eulerline/scratch-queue/actions/runs/53185191344). With these settings the group kept one running and one waiting run, so it loses runs. Whether that matters when a run serves the whole queue is [open question 7](#open-questions-for-the-design).

Documented only: with `queue: max`, up to 100 runs wait in a group instead of being cancelled ([concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)). Not run.

**Observed, the text of a refusal.** The prototype prints "main moved" for every refused landing, whatever the cause, and cuts git's message off after 160 characters.

- For 7 of the 23, git's reason is visible: "fetch first" six times and "non-fast-forward" once.
- For the other 16, the visible part reads "Bypassed rule violations for refs/heads/main" and "Cannot update this protected ref", for example in [53184998732](https://github.com/eulerline/scratch-queue/actions/runs/53184998732). The reason for the refusal is cut off.

The second sentence also appears when the rule really refuses a push, as for the job token in [53184994856](https://github.com/eulerline/scratch-queue/actions/runs/53184994856). So that sentence cannot tell a lost race from a refusal by the rule. Clause 5 of [INV-5](invariants.md#inv-5-it-fails-closed) needs that difference, and INV-5 gets it by reading the ref again. The commit order and the log times fit a lost race in all 23; that is an inference, not something the runs state.

**Limits.**

- **Landed twice was not exercised.** No two concurrent runs carried the same change. The only repeat of a landed change came afterwards, on its own ([53185518890](https://github.com/eulerline/scratch-queue/actions/runs/53185518890)). Real queue runs read the same queue and may pick the same change.
- The prototype did not wait for the test run before it landed. The experiment does not cover INV-1 as a whole.
- The landing was an ordinary push without a lease. [INV-1](invariants.md#inv-1-the-tested-commit-is-the-landed-commit) says that is not enough, and INV-1/d shows why. A push with a lease was not run.
- With tests in the loop, every lost race would cost a CI run. That was not measured.

**Verdict.** Go for "no change is lost", with the push to main as the lock and a retry after a refusal. No verdict on "landed twice". A concurrency group with default settings must not be relied on when each run carries one change; for runs that serve the whole queue, see [open question 7](#open-questions-for-the-design).

## Experiment 5: protection

**Asked.** Does the platform let the app fast-forward main and refuse everyone else, administrators included?

**Observed.**

- The app fast-forwards main with "restrict updates" on, for example in [53184998728](https://github.com/eulerline/scratch-queue/actions/runs/53184998728).
- The built-in job token, with `contents: write`, is refused: "GH013: Repository rule violations found for refs/heads/main" and "Cannot update this protected ref". Run [53184994856](https://github.com/eulerline/scratch-queue/actions/runs/53184994856).
- One administrator who is not in the bypass list is refused too: "push declined due to repository rule violations". Pushed from a workstation, so there is no run to link.
- An administrator can switch the rule off. During the spike one did so for a single push to main, and the platform accepted that push. The ruleset was then switched on again. Done from a workstation, so there is no run to link.

**The app's bypass is wider than it should be.** In the ruleset used here, the bypass entry applies to the whole ruleset, and that ruleset also holds the rules against deletion and non-fast-forward pushes. The app's own answer is `always` ([53199369753](https://github.com/eulerline/scratch-queue/actions/runs/53199369753)). INV-2 accepts the right to fast-forward main as the grant, even when it is written as an exception. It does not accept a right to force a push or delete main; that is INV-2/e. So this ruleset does not meet clause 2 of INV-2 and should not be copied.

**What this says about clause 1 of INV-2.** The platform refused the two identities that were tried, while the ruleset was on. That is not "any other identity", and it holds only as long as administrators leave the rule on.

**Experiments 1 and 5 depend on each other.** Whoever can update main can put a workflow there that obtains the key. Whoever has the key can update main as the app. This follows from the two experiments; it was not run as an attack.

**Not run.**

- Other identities: an account with write access only, a deploy key, another app, an organization owner.
- A merge into main through the platform's interface or API.
- A forced push to main, or a deletion of main, by the app.
- Two rulesets: one that restricts updates, with the app as the exception, and one against forced pushes and deletion, with no exception. This may solve the problem with clause 2.

**Limit.** No rule protected the candidate branches, so the queue is not their only possible writer. [INV-3](invariants.md#inv-3-the-queue-holds-no-trust) already requires the run to show what a candidate holds and not trust the branch it came from.

**Verdict.** Go for fast-forwarding main and for refusing the identities tried: the job token and one administrator. No-go for the single ruleset used here, because the app bypasses its rules against forced pushes and deletion.

## Experiment 6: crash

**Asked.** If a run stops halfway, does the next one continue without a manual step? The closest match is clause 2 of [INV-4](invariants.md#inv-4-stored-state-is-a-cache). The approach of STORY-4 in the [exec plan](exec-plan.md) files it under INV-5.

**Observed.**

1. Run [53185333323](https://github.com/eulerline/scratch-queue/actions/runs/53185333323) pushed a candidate for change c1 and was cancelled before the landing. Main did not contain c1.
2. The next run, [53185425418](https://github.com/eulerline/scratch-queue/actions/runs/53185425418), built a new candidate and landed it on its first attempt. No repair was needed in between.
3. A third run for the same change, [53185518890](https://github.com/eulerline/scratch-queue/actions/runs/53185518890), printed "already landed: c1" and added no commit.

**Left behind.** The stopped run's candidate branch is still there. The prototype never removes a candidate branch.

**Not run.** A stop at any other point, such as between the landing and the end of the run. The prototype stores nothing after the landing, so INV-4/a is not covered. A runner that is killed and not cancelled.

**Verdict.** Go for a run that is cancelled between the candidate push and the landing, tried once. Condition: candidate branches need a cleanup that does not depend on the run that made them.

## Experiment 7: latency

The time from the creation of a run to the start of its first job, from the timestamps of the runs themselves:

| Started by | Runs | Min | Median | 90th percentile | Max |
|---|---|---|---|---|---|
| Dispatch | 18 | 3 s | 4 s | 20 s | 22 s |
| Push | 92 | 1 s | 3 s | 13 s | 23 s |

The 90th percentile is the nearest-rank value: the smallest measured time that at least 90% of the runs did not exceed. Linear interpolation gives 18.6 s for a dispatch and 13 s for a push.

Thirteen of the 18 dispatched runs took 3 or 4 s, and five took 15 to 22 s. One of those five, [53185191928](https://github.com/eulerline/scratch-queue/actions/runs/53185191928) at 15 s, was in the concurrency group behind another run. The slowest dispatch was [53185000772](https://github.com/eulerline/scratch-queue/actions/runs/53185000772).

From sending a dispatch to the creation of the run took about 2 to 3 s, by the clock of the workstation that sent it.

**Conditions.** GitHub-hosted `ubuntu-latest` runners, a public repository, and one evening. The measured runs were created between 18:59 and 19:09 UTC; the later runs of experiments 1 and 3 are not in the numbers. Much of the load was the spike's own bursts. Runs that were cancelled are not in the numbers.

**Not measured.** Schedule triggers, private repositories, busy hours. Open question 6 in the design notes, whether a timer alone is fast enough, is therefore not answered.

**Verdict.** No threshold was set, so there is no go or no-go. The numbers are as above.

## Minimum permissions

The minimum is not established. The app's permission list was not read: the app is private, and its public endpoint answers 404. The list must be read from the app's settings before a real app is set up.

What can be named:

| App permission | What is known | Basis |
|---|---|---|
| Contents, write | The app can write contents: it pushed candidate branches and, with its place in the bypass list, updated main | Observed: [53184390535](https://github.com/eulerline/scratch-queue/actions/runs/53184390535), [53184998728](https://github.com/eulerline/scratch-queue/actions/runs/53184998728) |
| Metadata, read | Always granted to an app | Documented only |
| Administration | The app appears to have none: reading classic branch protection, and changing or creating a ruleset, were answered with 403 | Observed 403: [53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910). What it means is documented only, see [experiment 3](#experiment-3-reading-the-protection-rule). |

The app could also list and read rulesets, without the bypass list ([53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910)). Whether it has permissions that the prototype did not use is not known.

Two facts were observed with the built-in job token:

- In this public repository, reading the ruleset took no more than read access to contents and metadata. The job token had only those in [53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910) and got the same answers as the app, except about its own bypass.
- The prototype's queue workflow needed nothing from the job token beyond read access to metadata. It ran with `permissions: {}`, which left the token only that, for example in [53184998528](https://github.com/eulerline/scratch-queue/actions/runs/53184998528).

**Not run, so not covered:** reading a CI result, reading a change request or its label, writing feedback, and pushing a change to a workflow file. A real queue needs the first three, so it may need more permissions than the prototype used. Documented only: reading classic branch protection would need Administration read.

## Paid plan

No refusal recorded in the spike named a plan. All runs were in a public repository. Rulesets, the bypass entry for an app, and an environment limited to main were available there.

Nothing was run in a private repository. Documented only: on GitHub Free, environment secrets exist only in public repositories, and limiting an environment to a branch in a private repository needs Pro or Team. The go of experiment 1 is then not available to a private repository on the Free plan. Also documented only: in a private repository, required reviewers on an environment need GitHub Enterprise ([environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)), so that approval in front of the key is not available there on Free, Pro or Team. This matters, because private repositories below Enterprise are part of the gap the [design notes](design-notes.md#why-build-it) describe. Which plan the rulesets need in a private repository was not checked.

## Azure DevOps

Not yet run, for all seven experiments. The operator chose to see the GitHub result first, and to decide afterwards how the spike gets access there. This report makes no claim about Azure DevOps.

## Open questions for the design

None of these is decided here, and this report changes no decision in the design notes. The first five are the operator's decisions from the [summary](#summary).

1. **How does a run confirm who may write to main (clause 3 of INV-2)?**
   - Recommended first: run the untried routes of [experiment 3](#experiment-3-reading-the-protection-rule). Classic branch protection, read by an app with Administration read, is a possible way to satisfy clause 3 as written, if it also refuses administrators. Documented only: people and apps with admin permissions are always able to push to a protected branch, yet the restrictions can be applied to administrators; which holds is not clear from the page. So the route counts only if an administrator's push is shown to be refused. Nobody has tried it.
   - Amend INV-2: the run confirms only what it can read, which is that the rule is active, which rules it holds, and the app's own bypass. Who else may bypass it is then outside what a run can promise.
   - Another identity, with the right to read the list, checks it outside the queue's run. Not run. The queue would then rely on an answer it did not read itself. Documented only: an identity that can read a ruleset's bypass list over REST can also change that ruleset.
   - The app gets Administration write and reads the list itself. Not run. The queue could then change its own rule.
2. **Which protection setup gives the app the right to fast-forward main and nothing more?**
   - Two rulesets, as described in [experiment 5](#experiment-5-protection). Would the app then read `never` for the ruleset against forced pushes and deletion, and so confirm clause 2 of INV-2? Not run.
   - Classic branch protection. Not run. It too counts only if an administrator's push is shown to be refused, see question 1.
3. **Who controls a change to the key-holding workflow, or to anything it executes?** A change to the test that judges it raises the same question.
   - The queue refuses such changes. They then need another way to main, which clause 1 of INV-2 does not allow today.
   - An approval stands between main and the key, such as required reviewers on the environment. Not tested. If it applies to every run, every landing waits for a person. Documented only: in a private repository, required reviewers on an environment need GitHub Enterprise, so required reviewers are not available to private repositories below Enterprise.
4. **What wakes the queue?**
   - A dispatch on main or a push to main. Both got the environment key. The inputs of a dispatch are untrusted.
   - A timer. Not run, and its delay was not measured.
   - A label on a change request. The environment refused the `pull_request` runs that were tried, so that event cannot wake a run that needs the key. Through `pull_request_target` a label may be able to, documented only and not run. That is an option and a risk: the run could get the key while an outsider controls the title, the branch name and the content of the change.
5. **Is Azure DevOps run next, and with what access?** Until then there is no verdict for it.
6. **Can two runs that start at once land the same change twice?** Not exercised, see [experiment 4](#experiment-4-concurrency).
7. **Does a cancelled waiting run matter when a run serves the whole queue?** In the prototype one run carried one change, so a cancelled run was a change that did not land. Runs that read the whole queue were not tried, and neither was `queue: max`.
8. **Who removes candidate branches, and who may write to them?**
9. **How many lost races are acceptable once each one costs a CI run?** One change out of ten needed eight attempts here.

To do before a real app is set up: read the app's permission list from its settings, and revoke the key used in the spike.

## How to reproduce

The [setup](#setup) table gives the order of the configuration changes. The parts are:

| Part | Value in the spike |
|---|---|
| App | `eulerline-queue-spike`, installed on the scratch repository. For its permissions, see [above](#minimum-permissions). |
| Ruleset | `protect-main`, active, on the default branch. Rules: deletion, non-fast-forward and, from experiment 4 on, update. Bypass list: the app, mode `always`. |
| Environment | `queue`, deployment branches limited to the exact name `main`, administrator bypass on |
| Repository variable | `QUEUE_APP_ID`, the app's id |
| Repository-level secret | `QUEUE_APP_PRIVATE_KEY`, the app's key. **Deleted after the runs.** |
| Environment secret | `QUEUE_APP_KEY_ENV` in `queue`, the same key |
| Default workflow permissions | read |

The workflows are on main of the [scratch repository](https://github.com/eulerline/scratch-queue), under `.github/workflows`:

| Workflow | Experiment | Started by | Reads the deleted secret |
|---|---|---|---|
| `probe-secret.yml` | 1, repository-level secret | push, pull request, dispatch | yes |
| `probe-env.yml` | 1, environment secret | push, pull request, dispatch | no |
| `queue-push.yml` | 2, pushes a candidate; `mode` is `app` or `builtin` | dispatch | yes, in mode `app` |
| `ci.yml` | 2, the test run on a candidate branch | push to `candidate/**` | no |
| `read-rule.yml` | 3 | dispatch | yes |
| `queue-run.yml` | 4, 6 and the app's landings in 5, the minimal queue | dispatch | yes |
| `protect-probe.yml` | 5, the job token pushes to main | dispatch | no |

The workflows that read the deleted secret no longer get a key. What to do depends on the workflow:

- **`probe-secret.yml`** needs a repository-level secret named `QUEUE_APP_PRIVATE_KEY` again. Any dummy value will do, because the probe tests only whether the secret is non-empty. Remove it afterwards.
- **The other three** must be changed to use the environment and its secret. With no repository-level copy of the key, that would also be the first run of the setup in the verdict of experiment 1.

The edited probes are on the branches `attack/edit-pipeline` and `attack/env`.

- **Experiment 4:** start `queue-run.yml` ten times at once with ten new values of `change`, with `group` set to `none` and then to `serial`.
- **Experiment 6:** start it with `hold` set to true, cancel it after it prints "holding before landing", then start it twice more with the same `change`.
- **Experiment 7:** compare the creation time of each run with the start time of its first job.

The landing step of the prototype is one push of the candidate's commit id. If it is refused, the loop starts again from a fresh main:

```sh
git push -q origin "$sha:refs/heads/main"
```
