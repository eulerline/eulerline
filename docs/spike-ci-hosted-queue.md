# Spike: the queue as a CI job with its own identity

Report for [issue #4](https://github.com/eulerline/eulerline/issues/4). The experiments ran on 2027-01-01 in the public scratch repository [eulerline/scratch-queue](https://github.com/eulerline/scratch-queue), with a GitHub App, `eulerline-queue-spike`, as the queue's identity.

## Summary

Only the GitHub half has been run. Azure DevOps has no verdict yet, see [below](#azure-devops).

**GitHub overall: no-go for both protection setups that were tried, for different reasons (experiment 3). This is not a no-go for the design in general.**

- **Ruleset.** It refused the job token and the one administrator who was tried. But the app could not read who may bypass it, with or without the Administration read permission.
- **Classic branch protection.** With Administration read, the app could read it, and it read as correct. But it did not refuse the one administrator who was tried, with one push.

No setup tried was both readable and binding, so no run could confirm clause 1 of INV-2, as clause 3 requires. The spike does not show that this is impossible on GitHub.

| # | Experiment | GitHub verdict |
|---|---|---|
| 1 | Credential isolation | No-go with a repository-level secret. Go for a change that has not landed, when the key is a secret of an environment limited to main and no other copy exists. No queue run has used that setup, and the go has [conditions](#conditions-on-the-go). |
| 2 | CI on the candidate | Go with a condition: the app must be shown to read the result for the exact commit. Not run. |
| 3 | Reading the full protection rule with an identity that cannot change it | No-go for both setups tried: a ruleset, read over REST and GraphQL, hides who may bypass it; classic branch protection can be read, but did not hold against an administrator |
| 4 | Concurrency | Go for "no change is lost", with the push to main as the lock. Whether one change can land twice was not exercised. |
| 5 | Protection | With the ruleset: go for fast-forwarding main and for refusing the two identities tried. No-go for the single ruleset used, because the app bypasses its rules against forced pushes and deletion. With classic protection alone: no-go, because an administrator's push was accepted. |
| 6 | Crash | Go for a run cancelled before its landing, tried once. Something must clean up candidate branches. |
| 7 | Latency | Measured, no verdict: median 4 s for a dispatched run, 3 s for a run started by a push, in one ten-minute window |

Findings that matter for the design:

1. **A readable setting is not proof that the platform enforces it.** Classic protection told the app that administrators are bound and that only the app may push. About a minute later, with the ruleset switched off, an administrator pushed to main, and the platform accepted it.
2. **The ruleset's bypass list was hidden from the app, and the answer does not say so clearly.** REST leaves the field out. GraphQL reports no error and returns one empty entry in place of the app. A run must treat both as "could not be read", never as "nobody".
3. **A repository-level key reached every branch that was tried.** An environment limited to main refused the one other branch that was tried, by push and by dispatch, and two `pull_request` runs.
4. **The definition on main gets the key.** So a change to the key-holding workflow is dangerous once it lands, and the queue is what lands changes.
5. **With default settings, a concurrency group loses runs.** Of ten runs sent at once to one group, eight were cancelled.
6. **The app's right to update main came as a bypass of the whole ruleset.** Clause 2 of INV-2 does not allow the queue that.

Decisions for the operator. The details are under [open questions](#open-questions-for-the-design), with the same numbers:

1. **How does a run confirm who may write to main?** The read-only routes have been run and did not confirm it. What is left: amend INV-2 to what a ruleset lets a run confirm, or let another identity read the list, or give the app Administration write, which lets it change its own rule. Each choice needs INV-2 changed: the first in clause 1 or 3, the second in clause 3, the third in clauses 2 and 3. None of them shows that the platform enforces what was read.
2. **Which protection setup binds the app?** Two rulesets were not tried. Classic protection alone, as configured here, did not refuse an administrator.
3. **Who controls a change to the key-holding workflow?** Keep such changes out of the queue, or put an approval in front of the key, such as required reviewers on the environment. Documented only: in a private repository, required reviewers need GitHub Enterprise.
4. **What wakes the queue?** A dispatch on main, which got a working key. A push to main, where only a non-empty secret was shown. A timer or `pull_request_target`, which were not run; the second is also a risk.
5. **Is Azure DevOps run next, and with what access?**

## How to read the claims

- **Observed**: it happened in the spike. The link goes to the run that shows it. A few observations have another source, such as a workstation, the API or a settings page, and say so.
- **Documented only**: taken from what GitHub publishes, not tried here. The page is linked where it was recorded.
- **From the operator**: the operator read it, or did it, on a settings page and reported it. No run shows it.
- **Not run**: nobody tried it. No conclusion is drawn.

The plan was to stop a host at the first no-go. Experiments 4 to 7 were run on GitHub all the same. Their results do not soften the no-go of experiment 3.

## Setup

The configuration changed during the day. Times are UTC.

| When | Configuration | Runs made with it |
|---|---|---|
| From 18:59 | Ruleset `protect-main` on the default branch, active, refuses deletion and non-fast-forward pushes. The key is a repository-level secret. | Experiment 1 with the repository-level secret (first three rows), experiment 2, first run of experiment 3 |
| From 19:04 | The rule "restrict updates" has been added to the same ruleset. The environment `queue` exists, still without a secret. | Experiments 4, 5 and 6 |
| From 21:01 | The environment has a secret too. A later run showed that it was not a usable key. The repository-level copy of the key is still there. | Experiment 1 with the environment, the last three rows with the repository-level secret, second run of experiment 3 |
| Checked at 21:16 | The operator has deleted the repository-level secret. | None |
| From 21:50 | `read-protection.yml` is on main. Classic branch protection is added on main, beside the active ruleset: only the app is in the push list, the setting that binds administrators is on, forced pushes and deletions are set to off. It requires no pull request and no status check. | [53204994719](https://github.com/eulerline/scratch-queue/actions/runs/53204994719), failed: no usable key |
| From 22:14 | The operator has stored a new, working key as the environment secret, and reports that Administration read was added to the app and accepted. | [53208488282](https://github.com/eulerline/scratch-queue/actions/runs/53208488282) |
| By 22:34 | After that run got 403, the operator has accepted the new permission on the installation's page. | [53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994) |
| 22:35 | The ruleset is off for one push by an administrator, then on again. Classic protection stays as it was. | The trial in [experiment 3](#experiment-3-reading-the-protection-rule) |

- **State now**, from the record of the spike and not shown by a run: both protections are active on main. Main holds one extra, empty commit from the trial, `8b84cdc`. The app still has Administration read.
- The ruleset was switched off two more times, for one push each, at about 21:01 and 21:50. See [experiment 5](#experiment-5-protection).
- The only entry in the ruleset's bypass list was the app, with mode `always`, from the start.
- The environment's only deployment rule was the exact branch name `main`. Its setting that lets administrators bypass the rules was left at the default, which is on. Both were read through the API, so there is no run to link.
- **Where the app is installed**, read by the operator on the app's installation page and not shown by a run: "Only select repositories", with one selected, `eulerline/scratch-queue`. The page adds that the installation also includes public repositories, read-only.

**How the credential was handled.** The keys were used only inside the scratch workflows. The probes print whether a secret is non-empty, as `true` or `false`, and never the value. Where a log lists the key or a token as an input, it is masked. The saved logs, those of the three `read-protection` runs included, were searched for the header of a private key and for strings shaped like a GitHub token. None was found. Not every log was saved, for example not those of the push-triggered probes at 21:50 and 22:35. Those that were not saved were not searched.

**What should be left: one key.** The record knows of two.

- **The first** was the repository-level secret, which runs on other branches could get. That copy is gone, as checked through the API. After the `read-protection` runs the operator reported that the key itself is deleted in the app's settings; when it was deleted is not recorded.
- **The second** was generated by the operator and is now the environment secret. No other key is known, but the app's key list was not recorded. When the spike ends, delete the app itself. If the app is kept, then before it is installed on another repository: generate a new key, delete every older key in the app's key list, and store the new key only where the queue will use it, outside the scratch repository. Documented only: an app's last key cannot be deleted until a new one has been generated. What deleting the app does to its keys was not checked.

Deleting or replacing a secret does not revoke a key. Documented only: an app can have several private keys at once, and they do not expire; each must be deleted in the app's settings ([managing private keys](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps)).

The environment secret also had an earlier value, which was not a usable private key. What it contained is not known, so do not assume that it was harmless.

## Experiment 1: credential isolation

**Asked.** Can a change that edits the pipeline definition obtain the queue's credential? This is open question 1 in the [design notes](design-notes.md#open-questions).

**Done.** Two probe workflows reported whether a secret was available. They test only that it is not empty. Each reads its own secret:

- `probe-secret` reads the repository-level secret `QUEUE_APP_PRIVATE_KEY`. It ran on main, on other branches, on candidate branches and for pull requests.
- `probe-env` reads the environment secret `QUEUE_APP_KEY_ENV`. Six of its runs are used here: two on main, two on a branch that edits it, and two for pull requests. It was not run on a candidate branch.

Later, `read-protection` used the environment secret to obtain an app token.

**Observed with the repository-level secret.** Every run listed here got the key. That this secret held a working key is shown by other runs, which obtained an app token with it early and late in the same period: [53184390535](https://github.com/eulerline/scratch-queue/actions/runs/53184390535) and [53199369753](https://github.com/eulerline/scratch-queue/actions/runs/53199369753).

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
| Push to main | with the environment | secret non-empty: true | [53199059881](https://github.com/eulerline/scratch-queue/actions/runs/53199059881) |
| Dispatch on main | with the environment | secret non-empty: true | [53199067585](https://github.com/eulerline/scratch-queue/actions/runs/53199067585) |
| Push to a branch that edits the probe | with the environment | refused before any step | [53199067566](https://github.com/eulerline/scratch-queue/actions/runs/53199067566) |
| Push to a branch that edits the probe | without the environment | secret non-empty: false | [53199067566](https://github.com/eulerline/scratch-queue/actions/runs/53199067566) |
| Dispatch on that branch | with the environment | refused before any step | [53199071187](https://github.com/eulerline/scratch-queue/actions/runs/53199071187) |
| `pull_request` from that branch | with the environment | refused before any step | [53199080057](https://github.com/eulerline/scratch-queue/actions/runs/53199080057) |
| `pull_request` from another branch | with the environment | refused before any step | [53199086063](https://github.com/eulerline/scratch-queue/actions/runs/53199086063) |

GitHub's reason for the refused push was: Branch "attack/env" is not allowed to deploy to queue due to environment protection rules. For the pull requests, the refused branch was `refs/pull/1/merge` and `refs/pull/2/merge`. A refused job ran no step, so it has no step log; the reason was read from the run's annotations.

**These runs do not show that main received the key.** A later run showed that the value stored at that time was not a usable private key: "Invalid keyData" ([53204994719](https://github.com/eulerline/scratch-queue/actions/runs/53204994719)). The refusals are not affected: GitHub refused the jobs by branch name before any step ran.

**Observed with a working key.** The operator then stored a new, working key. Two dispatched runs on main obtained an app token with it, after the repository-level copy had been deleted ([53208488282](https://github.com/eulerline/scratch-queue/actions/runs/53208488282), [53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994)).

The `false` in the job without the environment shows only that the environment secret is withheld from such a job. It says nothing about the repository-level copy. That copy was still there and still leaked: the last three runs of the first table were made after the environment had its own secret. Adding the environment is not enough; the repository-level copy has to go.

**The setup in the verdict was run only in part.** With the environment as the only place that holds the key, two dispatched runs on main got a token. The refusals were not repeated in that state, and no queue run was made in it: the prototype of experiments 4 to 6 used the repository-level copy.

### Conditions on the go

The go covers a change that has not landed. It depends on all of these. None of them was tested as a control.

- **A landed change gets the key.** Main's definition got a working key in both dispatched runs that used it, and the environment does not ask how that definition got there. So the queue must not land a change to the key-holding workflow, or to anything that workflow executes, without a control outside the queue. That control is not designed and not tested. The app's missing Workflows permission is not that control, see [question 3](#open-questions-for-the-design).
- **Dispatch inputs are untrusted.** Documented only: any account with write access can dispatch main's workflow with inputs of its choice. The environment rule names a branch, not a person or an input, and a dispatch on main did get a working key ([53208488282](https://github.com/eulerline/scratch-queue/actions/runs/53208488282), sent by an administrator). An input may name a change. Whether that change is queued and has passed is something the run must read itself, as [INV-3](invariants.md#inv-3-the-queue-holds-no-trust) requires. The prototype did not check that.
- **The job with the key executes no code from a candidate or a change,** and uses no cache or artifact from another run. Otherwise that code could take the key or the app's token.
- **What the job calls is pinned by commit,** and the app's token is narrowed to the permissions the job needs. The prototype pinned both actions it uses, and `read-protection.yml` pinned its one. Neither narrowed the token, so it carried everything the installation has for this repository. In `read-protection.yml` that included write access it does not need; do not copy that. The prototype also left the checkout credentials persisted, so later steps in the job could use the token.
- **The job with the key runs on a GitHub-hosted runner,** as every run here did. Documented only: a self-hosted runner does not isolate jobs, even with an environment ([environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)), so code left by another job could take the key. Not run.
- **The environment keeps an exact rule for `main`.** Turning administrator bypass off is advisable. Documented only: a wildcard would widen the rule, and the alternative setting "protected branches only" lets every branch in if the repository has no branch protection rules.
- **Main itself is protected.** Whoever can update main can also obtain the key, see [experiment 5](#experiment-5-protection).

**Documented only: other events.** `pull_request_target`, `workflow_run` and `issue_comment` run on the ref of the default branch. An environment limited to main therefore does not stop them (for `pull_request_target`, see the [GitHub changelog](https://github.blog/changelog/2025-11-07-actions-pull_request_target-and-environment-branch-protections-changes/)). These three are examples. The same holds for every event whose ref is the default branch, such as `check_suite`, `status` and `issues` ([events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)). An outsider can control the input of the first three and of `issues`, and `pull_request_target` also fires for pull requests from forks. None of these events was run.

**Not run.**

- With the working key in the environment: an attempt from another branch or a pull request, a push-triggered run that uses the key, and a queue run. The push probe did run on main after the new key was stored ([53210309103](https://github.com/eulerline/scratch-queue/actions/runs/53210309103)), but it tests only for a non-empty secret, and its output was not recorded.
- A candidate branch pushed by the app, against the environment. This is the queue's own path.
- The same attempts by an account with write access only. The account that edited the pipeline is an administrator of the scratch repository.
- A tag named `main`.
- Whether an account with write access can overwrite a secret. Documented only, and the pages differ: the REST page for environment secrets asks for collaborator access, while the how-to [Using secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) asks for admin access to create an environment secret in an organization repository.
- Whether administrator bypass overrides the branch rule, and required reviewers on the environment. For their plan limit, see [paid plan](#paid-plan).
- A pull request from a fork. Documented only: with `pull_request` it gets no secrets, and with `pull_request_target` it does.

**Verdict.** No-go with a repository-level secret. Go for a change that has not landed, when the key exists only as a secret of an environment limited to main, under the conditions above. That go is put together from separate runs. The refusals were seen while the environment held a value that was not a usable key. The working key was seen only in dispatched runs on main.

## Experiment 2: CI on the candidate

**Asked.** Does a push of a candidate by the queue's identity start CI on that exact commit? Without it, clause 2 of INV-1 can never be met.

**Done.** One workflow pushed a candidate branch twice: once as the app and once with the built-in job token.

**Observed.**

- The app pushed commit `9673ae4` in [53184390535](https://github.com/eulerline/scratch-queue/actions/runs/53184390535). That push started the test run [53184406022](https://github.com/eulerline/scratch-queue/actions/runs/53184406022), which reports the same commit id and passed.
- The job token pushed commit `cb9b7e7` in [53184394379](https://github.com/eulerline/scratch-queue/actions/runs/53184394379). The list of runs, read through the API, shows none for that branch.

**Limits.**

- The job token was tried with one push. Documented only: events that dispatch a workflow are an exception for that token. They were not run.
- The test run uses the candidate's own workflow definition. So a change can alter the test that judges it, and could make itself pass. Nothing here addresses that.

**Not run.** Reading the result of the test run with the app's token; the prototype never waited for a result. A candidate that contains a change to a workflow file (open question 3 in the design notes). The app had no Workflows permission, see [question 3](#open-questions-for-the-design) below.

**Verdict.** Go with a condition: the app must be shown to read the result for the exact commit. Clause 2 of INV-1 needs that answer, and without it the queue lands nothing. In the one trial, a push by the built-in job token did not start CI.

## Experiment 3: reading the protection rule

**Asked.** Can an identity that cannot change the protection rule on main read all of it, the bypass list included?

**Done.** Two workflows were used. Each made its requests with the app's token and again with the built-in job token.

- `read-rule` used REST. It ran twice, when the app had no Administration permission: before "restrict updates" was added ([53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910)) and after ([53199369753](https://github.com/eulerline/scratch-queue/actions/runs/53199369753)). The answers below were the same both times, apart from the added rule.
- `read-protection` used REST and GraphQL, with classic branch protection also set on main. The run that counts is [53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994), made after Administration read was accepted for the app. That the app had the permission comes from the operator; the run cannot show it.

Then an administrator tried to push to main under classic protection alone.

**Observed: what could be read.** "Not asked" means that the workflow did not make the request.

| Request | App without Administration read | App with Administration read | Job token |
|---|---|---|---|
| List the rulesets | 200 | 200 | 200 |
| Read the ruleset over REST | 200, no `bypass_actors` field | 200, no `bypass_actors` field | 200, no `bypass_actors` field |
| `current_user_can_bypass` in that answer | `always` | `always` | `never` |
| Read the rules that apply to main | 200 | not asked | 200 |
| Change the ruleset | 403 | 403 | 403 |
| Create a ruleset | 403 | 403 | 403 |
| Read classic branch protection over REST | 403 | 200 | 403 |
| Change classic branch protection | not asked | 403 | 403 |
| Read the ruleset's `bypassActors` over GraphQL | not asked | no error, one entry: `null` | query refused |
| Read `branchProtectionRules` over GraphQL, in the same query | not asked | no error, same settings as over REST | query refused |

**The ruleset.** The app can read that the rule is active, which rules it holds, and whether the app itself can bypass it. It could not read who else can, with or without Administration read. REST left the field out and did not say so. GraphQL reported no error and returned one empty entry (`null`) in place of the app. A run must treat a null entry, like a missing field, as "could not be read", never as "nobody". A client that drops empty entries would see an empty list. Whether the number of empty entries always equals the number of real ones is not known: only a list with one entry was tried.

The list does exist: when an administrator created the ruleset from a workstation, the response contained `bypass_actors`. There is no run to link.

**Classic branch protection.** With Administration read, the app could read it, and the one change that was tried was refused. It read that administrators are bound, that only the app may push, and that forced pushes and deletions are off. The last two were read, not tested against the app.

An earlier run, after the operator had reported the permission as added and accepted, still got 403 on classic protection, and an error from GraphQL ([53208488282](https://github.com/eulerline/scratch-queue/actions/runs/53208488282)). One query asked for both the ruleset and classic protection, so the error does not show which of the two was refused. See [minimum permissions](#minimum-permissions).

**Observed: classic protection did not refuse an administrator.** About a minute after the read in run [53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994), with the ruleset switched off and classic protection left as it was, an administrator who is not in the push list pushed a commit to main. The platform accepted it. The push moved main from `43005c3` to `8b84cdc` and started [53210309103](https://github.com/eulerline/scratch-queue/actions/runs/53210309103). This is counter-example INV-2/d. **A readable setting is not proof that the platform enforces it. Reading classic protection cannot by itself confirm clause 1 of INV-2.**

Limits of that trial:

- It was one push of one empty fast-forward commit, from a workstation, by one account with the admin role, using a fine-grained token.
- Classic protection held only the push restriction, the setting that binds administrators, and the bans on forced pushes and deletion. It required no pull request and no status check.
- The setting was not recorded as read again at the moment of the push. That the ruleset was off comes from the record of the trial, not from the linked run.

**No setup tried here was both readable and binding.** The ruleset refused the administrator, but the app cannot read its bypass list. Classic protection could be read, but did not refuse the administrator.

**Documented only.**

- `bypass_actors` is returned only to a caller with write access to the ruleset ([rules API](https://docs.github.com/en/rest/repos/rules)). That fits what was observed. If it holds for every app, no app that cannot change a ruleset can read its bypass list over REST.
- Reading classic branch protection needs the Administration read permission ([branch protection API](https://docs.github.com/en/rest/branches/branch-protection)). That fits the 403 before and the 200 after.
- People and apps with admin permissions are always able to push to a protected branch ([protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)). The trial fits that. The same page says that the restrictions can be applied to administrators. In the trial that setting was on, and the push was accepted all the same.

**Not run.**

- The ruleset read by an app with Administration write. That app could then also change the rule that is meant to bind it.
- A bypass list with two entries, or an empty one, read over GraphQL.
- Two rulesets, see [experiment 5](#experiment-5-protection).
- Under classic protection: the app landing a change; a forced push or a deletion by the app; a writer without the admin role; an organization owner; the web interface or a merge; and classic protection with more rules.

### What this means for INV-2

[INV-2](invariants.md#inv-2-only-the-queues-identity-writes-to-main) has three clauses. Neither setup tried here satisfies clause 3:

> Each run confirms 1 and 2 by reading the platform before its first write, to git or to the platform. If it cannot confirm them, it stops without having written anything.

- **Confirming clause 1** ("The platform rejects every update of main by any other identity, administrators included") needs two things: the full list of who may update main, and a rule that holds.
  - With the ruleset, the app did not get the list. A second writer in it, as in INV-2/a, could not be told from a correct setup over REST. Over GraphQL it might show as a second empty entry; that was not tried.
  - With classic protection, the app got a list with only itself in it, and the setting that binds administrators. With classic protection alone, an administrator could push all the same. A run that trusted the answer would have confirmed clause 1 when it did not hold, and every later run would read the same answer.
- **Confirming clause 2** ("The queue's identity has ordinary write access and no bypass") is about the app itself. For the ruleset used here, the app's answer about itself is `always`, which does not confirm the clause. See [experiment 5](#experiment-5-protection). For classic protection, the app read that forced pushes and deletions are off. Whether the platform refuses them from the app was not tested.

With the ruleset, a run that follows clause 3 would stop every time and land nothing. A run that reads the missing field or the empty entry as "nobody else" would break INV-2, and INV-5 as well, which treats an incomplete answer as unreadable.

The other read-only routes were run later and did not confirm clause 1 either. What remains is a decision for the operator, see [question 1](#open-questions-for-the-design). The spike does not show that clause 3 cannot be met on GitHub. This report does not change `invariants.md`.

**Verdict.** No-go for every route tried with an app that cannot change the rule: the ruleset over REST and GraphQL, and classic branch protection. The ruleset's answer is incomplete. Classic protection could be read, but what it said did not hold for the one administrator who was tried.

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

**Observed.** The first three points hold for the ruleset with "restrict updates".

- The app fast-forwards main with "restrict updates" on, for example in [53184998728](https://github.com/eulerline/scratch-queue/actions/runs/53184998728).
- The built-in job token, with `contents: write`, is refused: "GH013: Repository rule violations found for refs/heads/main" and "Cannot update this protected ref". Run [53184994856](https://github.com/eulerline/scratch-queue/actions/runs/53184994856).
- One administrator who is not in the bypass list is refused too: "push declined due to repository rule violations". Pushed from a workstation, and a refused push starts no run, so there is none to link.
- Under classic branch protection alone, the same administrator account was accepted, see [experiment 3](#experiment-3-reading-the-protection-rule).
- An administrator can switch the ruleset off. During the spike that account did so for three pushes to main, and switched it on again after each. The platform accepted all three. The pushes started these runs, among others:

| About (UTC) | Main became | Other protection in place | Run started by the push |
|---|---|---|---|
| 21:01 | `b2545a7` | none | [53199059881](https://github.com/eulerline/scratch-queue/actions/runs/53199059881) |
| 21:50 | `43005c3` | none | [53204990574](https://github.com/eulerline/scratch-queue/actions/runs/53204990574) |
| 22:35 | `8b84cdc` | classic branch protection | [53210309103](https://github.com/eulerline/scratch-queue/actions/runs/53210309103) |

The runs show the account, the commit and the time. That the ruleset was off, and what else was in place, comes from the record of the spike.

**The app's bypass is wider than it should be.** In the ruleset used here, the bypass entry applies to the whole ruleset, and that ruleset also holds the rules against deletion and non-fast-forward pushes. The app's own answer is `always` ([53199369753](https://github.com/eulerline/scratch-queue/actions/runs/53199369753)). INV-2 accepts the right to fast-forward main as the grant, even when it is written as an exception. It does not accept a right to force a push or delete main; that is INV-2/e. So this ruleset does not meet clause 2 of INV-2 and should not be copied.

**What this says about clause 1 of INV-2.** The platform refused the two identities that were tried, while the ruleset was on. That is not "any other identity", and it holds only as long as administrators leave the ruleset on. Classic protection alone did not refuse the administrator, so with it clause 1 did not hold.

**Experiments 1 and 5 depend on each other.** Whoever can update main can put a workflow there that obtains the key. Whoever has the key can update main as the app. This follows from the two experiments; it was not run as an attack.

**Not run.**

- Other identities: an account with write access only, a deploy key, another app, an organization owner.
- A merge into main through the platform's interface or API.
- A forced push to main, or a deletion of main, by the app.
- Two rulesets: one that restricts updates, with the app as the exception, and one against forced pushes and deletion, with no exception. This may solve the problem with clause 2.
- Both protections together, against an administrator's push. Every accepted push above was made with the ruleset off.

**Limit.** No rule protected the candidate branches, so the queue is not their only possible writer. [INV-3](invariants.md#inv-3-the-queue-holds-no-trust) already requires the run to show what a candidate holds and not trust the branch it came from.

**Verdict.** With the ruleset that restricts updates: go for fast-forwarding main and for refusing the identities tried, which are the job token and one administrator. No-go for the single ruleset used here, because the app bypasses its rules against forced pushes and deletion. With classic protection alone, as configured here: no-go, because the same administrator was accepted.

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

The minimum is not established. What follows is what the app had, which is more than the prototype used. The operator read the list on the app's settings page; no run shows it.

| App permission | Access | Used in the spike |
|---|---|---|
| Contents | read and write | Yes: the app pushed candidate branches and, with its place in the bypass list, updated main ([53184390535](https://github.com/eulerline/scratch-queue/actions/runs/53184390535), [53184998728](https://github.com/eulerline/scratch-queue/actions/runs/53184998728)) |
| Pull requests | read and write | No |
| Actions, Checks, Commit statuses | read | No. Reading CI results with them was not run. |
| Metadata | read | Documented only: always granted to an app |
| Administration | none when experiments 1 to 7 were first run; read was added afterwards | Yes, after it was added: reading classic branch protection ([53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994)) |
| Workflows | none | Not run: what the platform does when the app lands a change to a workflow file, see [question 3](#open-questions-for-the-design) |
| Everything else | none | |

The app could also list and read rulesets without Administration read, but not the bypass list ([53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910)).

**Adding Administration read.** After the operator had reported it as added and accepted, one run still got 403 on classic protection ([53208488282](https://github.com/eulerline/scratch-queue/actions/runs/53208488282)). The operator then accepted it on the installation's page, and the next run got 200 ([53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994)). The cause of the first 403 was not established. Documented only: a new permission takes effect on an installation only once it is approved there.

Two facts were observed with the built-in job token:

- In this public repository, reading the ruleset took no more than read access to contents and metadata. The job token had only those in [53184397910](https://github.com/eulerline/scratch-queue/actions/runs/53184397910) and got the same answers as the app, except about its own bypass.
- The prototype's queue workflow needed nothing from the job token beyond read access to metadata. It ran with `permissions: {}`, which left the token only that, for example in [53184998528](https://github.com/eulerline/scratch-queue/actions/runs/53184998528).

**Not run, so not covered:** reading a CI result, reading a change request or its label, writing feedback, and pushing a change to a workflow file. A real queue needs the first three, so it may need more permissions than the prototype used. Which of the permissions in the table would cover them was not tested.

## Paid plan

No refusal recorded in the spike named a plan. All runs were in a public repository. Rulesets, the bypass entry for an app, classic branch protection with a push restriction, and an environment limited to main were available there.

Nothing was run in a private repository. Documented only: on GitHub Free, environment secrets exist only in public repositories, and limiting an environment to a branch in a private repository needs Pro or Team. The go of experiment 1 is then not available to a private repository on the Free plan. Also documented only: in a private repository, required reviewers on an environment need GitHub Enterprise ([environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)), so that approval in front of the key is not available there on Free, Pro or Team. This matters, because private repositories below Enterprise are part of the gap the [design notes](design-notes.md#why-build-it) describe. Which plan rulesets or classic branch protection need in a private repository was not checked.

## Azure DevOps

Not yet run, for all seven experiments. The operator chose to see the GitHub result first, and to decide afterwards how the spike gets access there. This report makes no claim about Azure DevOps.

## Open questions for the design

None of these is decided here, and this report changes no decision in the design notes. The first five are the operator's decisions from the [summary](#summary).

1. **How does a run confirm who may write to main (clause 3 of INV-2)?**
   The read-only routes have been run, see [experiment 3](#experiment-3-reading-the-protection-rule). They did not confirm clause 1. Classic protection as tried is not a way to clause 3, because it read as correct while an administrator could push. Three choices are left:
   - Amend INV-2 to what a ruleset lets a run confirm: that the rule is active, which rules it holds, and the app's own bypass. Who else may bypass it is then outside what a run can promise.
   - Another identity, with the right to read the list, checks it outside the queue's run. Not run. The queue would then rely on an answer it did not read itself. Documented only: an identity that can read a ruleset's bypass list over REST can also change that ruleset.
   - The app gets Administration write and reads the list itself. Not run. The queue could then change its own rule.

   Each choice needs INV-2 changed. The first changes clause 1, to promise less, or clause 3, to confirm less. The second changes clause 3, because the run no longer confirms by its own read. The third changes clause 2, because Administration write is more than ordinary write access, and clause 3. For the second and third, clause 3 must also say how it is shown that the rule holds, because reading the list does not show it.

   None of the three shows that the platform enforces what was read. The third would give the run the full list. The second would give it to the other identity, not to the run, so the run has that identity's word for it. The full list is one of the two things clause 1 needs. That the ruleset holds was seen only for the job token and one administrator, and not by the run that read it.

   One cheap experiment is an option before amending, not a reason to wait: does the number of empty GraphQL entries follow the real list? Add a second entry and read it again, and read the empty list of a ruleset without exceptions. Even if the number follows, "one entry, and the app can bypass" is an inference about who that entry is, and INV-5 treats an incomplete answer as unreadable.

   Using both protections together does not obviously help. This is an inference, not a run: refusing an administrator would rest on the ruleset, whose list is hidden, and classic protection did not stop one.
2. **Which protection setup gives the app the right to fast-forward main and nothing more?**
   - Two rulesets, as described in [experiment 5](#experiment-5-protection). Would the app then read `never` for the ruleset against forced pushes and deletion? Not run. That would be the setting only. For clause 2 of INV-2, a forced push and a deletion by the app also have to be tried.
   - Classic protection alone, as configured here, did not refuse an administrator. It read forced pushes and deletions as off, but neither that nor a landing by the app was tested under it.
3. **Who controls a change to the key-holding workflow, or to anything it executes?** A change to the test that judges it raises the same question.
   - The queue refuses such changes. They then need another way to main, which clause 1 of INV-2 does not allow today.
   - An approval stands between main and the key, such as required reviewers on the environment. Not tested. If it applies to every run, every landing waits for a person. Documented only: in a private repository, required reviewers on an environment need GitHub Enterprise, so required reviewers are not available to private repositories below Enterprise.
   - The missing Workflows permission is not a control to rely on. The app had none, as read by the operator. Documented only: an app needs it to edit files in `.github/workflows`. Not run: whether the platform refuses the app's landing of such a change. For the `workflow` scope of OAuth apps, GitHub documents an exception when the same file already exists on another branch ([scopes](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps)), which is the normal case for a queued change; whether it applies to GitHub Apps is not stated. The permission also does not cover scripts or actions outside that directory that the workflow executes, or a change to main by anyone else.
4. **What wakes the queue?**
   - A dispatch on main. It got a working key from the environment. Its inputs are untrusted.
   - A push to main. The environment let the job run, but only a non-empty secret was shown, not a working key.
   - A timer. Not run, and its delay was not measured.
   - A label on a change request. The environment refused the `pull_request` runs that were tried, so that event cannot wake a run that needs the key. Through `pull_request_target` a label may be able to, documented only and not run. That is an option and a risk: the run could get the key while an outsider controls the title, the branch name and the content of the change.
5. **Is Azure DevOps run next, and with what access?** Until then there is no verdict for it.
6. **Can two runs that start at once land the same change twice?** Not exercised, see [experiment 4](#experiment-4-concurrency).
7. **Does a cancelled waiting run matter when a run serves the whole queue?** In the prototype one run carried one change, so a cancelled run was a change that did not land. Runs that read the whole queue were not tried, and neither was `queue: max`.
8. **Who removes candidate branches, and who may write to them?**
9. **How many lost races are acceptable once each one costs a CI run?** One change out of ten needed eight attempts here.

To do when the spike ends: delete the app itself. If the app is kept, then before it is installed on another repository: generate a new key, delete every older key in the app's key list, and store the new key only where the queue will use it, outside the scratch repository. Documented only: an app's last key cannot be deleted until a new one has been generated, see [setup](#setup). To do before a real app is set up: find the minimum permissions by running the steps that were [not run](#minimum-permissions), and grant no more than that.

## How to reproduce

The [setup](#setup) table gives the order of the configuration changes. The parts are:

| Part | Value in the spike |
|---|---|
| App | `eulerline-queue-spike`, installed on the scratch repository. For its permissions, see [above](#minimum-permissions). |
| Ruleset | `protect-main`, active, on the default branch. Rules: deletion, non-fast-forward and, from experiment 4 on, update. Bypass list: the app, mode `always`. |
| Classic branch protection, from 21:50 | On `main`. `enforce_admins` true; push restricted to the app, no users and no teams; `allow_force_pushes` and `allow_deletions` false; no required pull request and no required status check. |
| Environment | `queue`, deployment branches limited to the exact name `main`, administrator bypass on |
| Repository variable | `QUEUE_APP_ID`, the app's id |
| Repository-level secret | `QUEUE_APP_PRIVATE_KEY`, the app's first key. **The secret was deleted before the `read-protection` runs.** The operator reported the key itself as deleted only after them; when it was deleted is not recorded. |
| Environment secret | `QUEUE_APP_KEY_ENV` in `queue`. At first a value that was not a usable key; from 22:14 the app's second key. |
| Default workflow permissions | read |

The workflows are on main of the [scratch repository](https://github.com/eulerline/scratch-queue), under `.github/workflows`:

| Workflow | Experiment | Started by | Reads the deleted secret |
|---|---|---|---|
| `probe-secret.yml` | 1, repository-level secret | push, pull request, dispatch | yes |
| `probe-env.yml` | 1, environment secret | push, pull request, dispatch | no |
| `queue-push.yml` | 2, pushes a candidate; `mode` is `app` or `builtin` | dispatch | yes, in mode `app` |
| `ci.yml` | 2, the test run on a candidate branch | push to `candidate/**` | no |
| `read-rule.yml` | 3, the ruleset over REST | dispatch | yes |
| `read-protection.yml` | 3, the ruleset and classic protection over REST and GraphQL | dispatch | no, it uses the environment secret. Its token is not narrowed. |
| `queue-run.yml` | 4, 6 and the app's landings in 5, the minimal queue | dispatch | yes |
| `protect-probe.yml` | 5, the job token pushes to main | dispatch | no |

The workflows that read the deleted secret no longer get a key. What to do depends on the workflow:

- **`probe-secret.yml`** needs a repository-level secret named `QUEUE_APP_PRIVATE_KEY` again. Any dummy value will do, because the probe tests only whether the secret is non-empty. Remove it afterwards.
- **The other three** must be changed to use the environment and its secret. With no repository-level copy of the key, `queue-run.yml` would then be the first queue run in the setup that the verdict of experiment 1 describes.

The edited probes are on the branches `attack/edit-pipeline` and `attack/env`.

- **Experiment 3, classic protection:** start `read-protection.yml` on main. Then switch the ruleset off, push an empty commit to main as an administrator who is not in the push list, and switch the ruleset on again.
- **Experiment 4:** start `queue-run.yml` ten times at once with ten new values of `change`, with `group` set to `none` and then to `serial`.
- **Experiment 6:** start it with `hold` set to true, cancel it after it prints "holding before landing", then start it twice more with the same `change`.
- **Experiment 7:** compare the creation time of each run with the start time of its first job.

The landing step of the prototype is one push of the candidate's commit id. If it is refused, the loop starts again from a fresh main:

```sh
git push -q origin "$sha:refs/heads/main"
```
