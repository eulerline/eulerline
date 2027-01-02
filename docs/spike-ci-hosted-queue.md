# Spike: the queue as a CI job with its own identity

Report for [issue #4](https://github.com/eulerline/eulerline/issues/4). The experiments ran on 2027-01-01 and 2027-01-02 (UTC) in the public scratch repository [eulerline/scratch-queue](https://github.com/eulerline/scratch-queue), with a GitHub App, `eulerline-queue-spike`, as the queue's identity. Three of them were also run on 2027-01-02 in a private scratch project on Azure DevOps, with a service principal, `queue-spike`, as the queue's identity.

## Summary

All seven experiments were run on GitHub. On Azure DevOps only the three go/no-go experiments were run; the experimenter proposed that limit and the operator agreed. Experiments 4 to 7 have no result there.

**GitHub overall: no-go for both protection setups that were tried, for different reasons (experiment 3). This is not a no-go for the design in general.**

- **Ruleset.** It refused the job token and the one administrator who was tried. But the app could not read who may bypass it, with or without the Administration read permission. With that permission it could count the hidden entries, but not name them.
- **Classic branch protection.** With Administration read, the app could read it, and it read as correct. But it did not refuse the one administrator who was tried: two pushes were accepted, an empty commit and a commit that added a workflow file.

No setup tried on GitHub let a run read the whole rule and also held against the administrator who was tried. So under the invariants as written, no run could confirm clause 1 of INV-2, as clause 3 requires. Whether a count of hidden entries is enough is an open decision, the first one below. The single ruleset used also breaks clause 2. The spike does not show that this is impossible on GitHub.

| # | Experiment | GitHub verdict |
|---|---|---|
| 1 | Credential isolation | No-go with a repository-level secret. Go for a change that has not landed, by either of two routes: the key only as a secret of an environment limited to main, or [no stored key](#without-a-stored-key), which is a public preview. Neither route guards against a change that has landed. No queue run has used either, nothing was written with a keyless token, and the go has [conditions](#conditions-on-the-go). |
| 2 | CI on the candidate | Go with a condition: the app must be shown to read the result for the exact commit. Not run. |
| 3 | Reading the full protection rule with an identity that cannot change it | No-go for both setups tried, on the question as asked. A ruleset, read over REST and GraphQL, hides who may bypass it. The hidden entries can be counted, but what follows from the count is an inference. Classic branch protection can be read, but did not hold against an administrator. |
| 4 | Concurrency | Go for "no change is lost", with the push to main as the lock. Whether one change can land twice was not exercised. |
| 5 | Protection | With the ruleset: go for fast-forwarding main and for refusing the two identities tried. No-go for the single ruleset used, because the app bypasses its rules against forced pushes and deletion. With classic protection alone: no-go, because two pushes by an administrator were accepted. |
| 6 | Crash | Go for a run cancelled before its landing, tried once. Something must clean up candidate branches. |
| 7 | Latency | Measured, no verdict: median 4 s for a dispatched run, 3 s for a run started by a push, in one ten-minute window |

**Azure DevOps overall: go on each of the three questions asked, with conditions. This is not a verdict that INV-2 holds there.** The details are [below](#azure-devops). The runs are in a private project, so a reader cannot open them.

| # | Experiment | Azure DevOps verdict |
|---|---|---|
| 1 | Credential isolation | No-go without a check on the service connection: a branch that edits the pipeline acted as the queue. Go for a change that has not landed, under [conditions](#conditions-on-the-azure-devops-go): at least a check that allows only main, and a permission to use the connection for the queue's pipeline alone. The check by itself should not be read as enough. A run for a pull request was not run. |
| 2 | CI on the candidate | Go with conditions: a push by the queue's identity started a run. A candidate must be tested without naming the queue's connection, and the check must not be widened to candidate branches. Such a test run was not tried. Reading the result was not run either. |
| 3 | Reading the full protection rule with an identity that cannot change it | Go on the question as asked, only for the states tried: one policy, and at most one holder of the bypass, set on main itself. The queue's identity read the policy and the holder's name, and two attempts to change the protection were refused. Groups with members, rights and policies inherited from above main, and deny entries were not tried, so the list is not shown to be complete. From the operator: with self-approval allowed in the policy, another identity updated main through a pull request, so that setup does not meet clause 1 of INV-2. Clause 2 was not shown: the queue's push skipped the policy. |
| 4 to 7 | Concurrency, protection, crash, latency | Not run |

Findings that matter for the design. Numbers 1 to 7 are from GitHub, 8 to 10 from Azure DevOps:

1. **A readable setting is not proof that the platform enforces it.** Classic protection told the app that administrators are bound and that only the app may push. About a minute after one such read and about nine minutes after another, with the ruleset switched off, an administrator pushed to main. The platform accepted both pushes.
2. **The ruleset's bypass list was hidden from the app, and the answer does not say so clearly.** REST leaves the field out. GraphQL reports no error and returns one empty entry per real entry, for lists of none, one and two. A run must treat a missing field and an empty entry as "could not be read", never as "nobody". As the invariants stand, the count can be used to stop, not to go on.
3. **A repository-level key reached every branch that was tried.** An environment limited to main refused the two other branches that were tried by push, one of them also by dispatch, and three `pull_request` runs.
4. **The definition on main gets the key, or, without a stored key, the app's token.** So a change to that workflow is dangerous once it lands, and the queue is what lands changes.
5. **A job on main can get an app token without a stored key.** It got one by push and by dispatch, and one other branch was refused. What the token may do was not shown. The route needs no stored key. It does not delete the one that exists, and it does not change who controls main.
6. **With default settings, a concurrency group loses runs.** Of ten runs sent at once to one group, eight were cancelled.
7. **The app's right to update main came as a bypass of the whole ruleset.** Clause 2 of INV-2 does not allow the queue that.
8. **On Azure DevOps, the queue's identity could read who can bypass the policy, by name, and could not change it in the two ways tried.** This was seen for one holder at a time, set on main itself. A group with members, or a right inherited from above main, was not tried. On GitHub the app could only count hidden entries.
9. **That read caught a wrong setup.** The bypass was meant for the queue, but the list showed it on a group. The holder has to be resolved by name, not inferred from a permission mask.
10. **Who can bypass is not the same as who can update main.** From the operator: on Azure DevOps, their own approval was not enough to complete a pull request into main under the reviewer policy as first set. It was enough once the policy allowed people to approve their own changes. That route needs no bypass.

Decisions for the operator. The details are under [open questions](#open-questions-for-the-design), with the same numbers:

1. **How does a run confirm who may write to main?** On GitHub, the read-only routes have been run and did not confirm it. Four choices are left there:
   - Amend INV-2 to what a ruleset lets a run confirm (clause 1 or 3).
   - Let another identity read the list (clause 3).
   - Give the app Administration write, which lets it change its own rule (clauses 2 and 3).
   - Accept an inference from the number of hidden entries and the app's own answer (clause 3 of INV-2 and clause 1 of INV-5). GitHub does not document the empty entries that are counted. The inference is about clause 1 of INV-2 only: on the ruleset used here, the same answer fails clause 2.

   Each choice needs the clauses in brackets changed. None of them shows that the platform enforces what was read. On Azure DevOps the queue's identity could read who can bypass, in the few states tried, so these choices come from GitHub alone.
2. **Which protection setup binds the app?** Two rulesets on main were not tried. Classic protection alone, as configured here, did not refuse an administrator.
3. **Who controls a change to the workflow that can act as the app?** Keep such changes out of the queue, or put an approval in front of the key or the token, such as required reviewers on an environment. Documented only: a keyless policy can require an environment too, and in a private repository, required reviewers need GitHub Enterprise.
4. **What wakes the queue?** A dispatch on main, which got an app token by both routes. A push to main, which got one without a stored key; with the environment, only a non-empty secret was shown. A timer or `pull_request_target`, which were not run; the second is also a risk, and blocked by default in public repositories (documented only).
5. **A stored key in an environment, or the keyless preview?** Documented only: in a private repository, the environment route needs a paid plan. Keyless needs no stored key, but, also documented only, the feature may change and it needs a private app owned by an organization. It does not delete the key that exists; that is a separate step, see [setup](#setup).
6. **What is run next on Azure DevOps?** Experiments 4 to 7 are open. So are a setup in which nobody but the queue can update main, not even by a pull request; a candidate pipeline without the queue's connection, and reading its result as the queue; the kinds of bypass holder that were not tried; and the untested conditions on the go of experiment 1.

## How to read the claims

- **Observed**: it happened in the spike. The link goes to the run that shows it. A few observations have another source, such as a workstation, the API or a settings page, and say so. For Azure DevOps there is a build number and no link, because the project is private. A reader cannot check those runs, so they are weaker evidence than the GitHub runs. Two refused pushes there were made outside a pipeline and have no build number either; the experimenter saw the answers.
- **Documented only**: taken from what GitHub publishes, not tried here. The page is linked where it was recorded. For Azure DevOps it means that a reviewer of this report read it in Microsoft's documentation; the experimenter did not check it, and no page is linked.
- **From the operator**: the operator read it, or did it, on a settings page and reported it. The claim rests on that report, not on a run. For Azure DevOps, this includes output that the operator pasted: some from the setup, and the log of build 1796.
- **Read by a reviewer**: a reviewer of this report read it in GitHub's public API. The experimenter did not check it, and no log of it was saved.
- **Not run**: nobody tried it. No conclusion is drawn.

The plan was to stop a host at the first no-go. Experiments 4 to 7 were run on GitHub all the same. Their results do not soften the no-go of experiment 3. On Azure DevOps they were not run.

The sections from [setup](#setup) to [experiment 7](#experiment-7-latency) are about GitHub. Azure DevOps has [its own section](#azure-devops).

## Setup

The configuration changed during the spike. Times are UTC. A row without a date is 2027-01-01.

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
| 2027-01-02, from 00:10:46, for one run | The ruleset's bypass list has a second entry beside the app: the maintain role, with mode `pull_request`. A second ruleset, `spike-no-bypass`, has an empty bypass list and names a branch that does not exist. Both are undone after the run. | [53221055265, attempt 1](https://github.com/eulerline/scratch-queue/actions/runs/53221055265/attempts/1) |
| 2027-01-02, 00:19 | The operator has added a workload federation policy to the app. The ruleset is off for one push by an administrator, which adds `keyless-probe.yml` to main, then on again. Classic protection stays as it was. | The five runs [without a stored key](#without-a-stored-key), and two more refusals by the environment |
| 2027-01-02, from 00:26:08 to 00:26:58 | The bypass list has one entry, which is not the app: the maintain role, with mode `always`. Then the app alone again. | [53222738692](https://github.com/eulerline/scratch-queue/actions/runs/53222738692) |

- **State now**, from the record of the spike and not shown by a run: both protections are active on main, and the app is the only entry in the ruleset's bypass list. Main is at `5cbf3df`. It holds an empty commit from the trial, `8b84cdc`, and `keyless-probe.yml`. The app still has Administration read and the federation policy. The repository variable `QUEUE_APP_CLIENT_ID`, the branch `attack/keyless` and scratch pull request 3 from it are still there.
- **The policy's fields were not read by the experimenter.** The operator was asked for: the scratch repository, the file `keyless-probe.yml`, the branch main, and the events push and dispatch.
- The ruleset was switched off four times in all, for one push each: at about 21:01, 21:50 and 22:35, and at 00:19 on 2027-01-02. See [experiment 5](#experiment-5-protection).
- The only entry in the ruleset's bypass list was the app, with mode `always`, except in two short periods on 2027-01-02. From 00:10:46 the maintain role stood beside it. When that ended was not recorded to the minute; according to the record, a re-run at 00:13:17 showed one entry again. From 00:26:08 to 00:26:58 the maintain role stood alone. What the list held comes from the request files and the record; no run prints it.
- The environment's only deployment rule was the exact branch name `main`. Its setting that lets administrators bypass the rules was left at the default, which is on. Both were read through the API, so there is no run to link.
- **Where the app is installed**, read by the operator on the app's installation page and not shown by a run: "Only select repositories", with one selected, `eulerline/scratch-queue`. The page adds that the installation also includes public repositories, read-only.

**How the credential was handled.** The keys were used only inside the scratch workflows. The probes print whether a secret is non-empty, as `true` or `false`, and never the value. Where a log lists the key or a token as an input, it is masked. All saved logs, those of the `read-protection` and keyless runs included, were searched for the header of a private key, for strings shaped like a GitHub token, and for strings shaped like a JWT, because an OIDC token is one. None was found. The three refused keyless runs print the claims of the OIDC token, such as the repository, the branch and the run id, but not the token itself.

Not every log was saved, and those that were not saved were not searched. Among them are:

- the push-triggered probes at 21:50 and 22:35
- attempt 2 of run 53221055265
- runs [53199071187](https://github.com/eulerline/scratch-queue/actions/runs/53199071187) and [53199080057](https://github.com/eulerline/scratch-queue/actions/runs/53199080057), whose logs were saved as empty files although one job in each ran
- the runs of `probe-secret` and `probe-env` that the pushes and the pull request at 00:19 on 2027-01-02 started

**What should be left: one key and one trust policy.** The app can be used through either. The record knows of two keys, one of them deleted.

- **The first** was the repository-level secret, which runs on other branches could get. That copy is gone, as checked through the API. On 2027-01-01, after the `read-protection` runs of that day, the operator reported that the key itself is deleted in the app's settings; when it was deleted is not recorded.
- **The second** was generated by the operator and is now the environment secret. No other key is known, but the app's key list was not recorded.
- **The policy** is a second way to act as the app. It is meant to let `keyless-probe.yml` on main of the scratch repository do so without a key. Deleting or replacing keys and secrets does not remove it.

**When the spike ends, delete the app itself.** What that does to its keys and its policy was not checked. If the app is kept, then before it is installed anywhere else:

1. Delete the policy that trusts the scratch repository. Documented only: a run that matches a policy can ask for a token with all the permissions of the installation ([creating a policy](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app)). So whoever can write to main of the scratch repository could otherwise act as the queue in the other repository.
2. If the queue will use a stored key: generate a new key, delete every older key in the app's key list, and store the new key only where the queue will use it, outside the scratch repository. Documented only: an app's last key cannot be deleted until a new one has been generated.
3. If the queue will be keyless: generate a new key, delete every older key in the app's key list, and destroy the new key's file without storing it anywhere. Delete the environment secret too. Documented only: an app's last key cannot be deleted, but GitHub keeps only its public half, so a last key with no copy left cannot be used ([workload federation](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps)).

Deleting or replacing a secret does not revoke a key. Documented only: an app can have several private keys at once, and they do not expire; each must be deleted in the app's settings ([managing private keys](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps)).

The environment secret also had an earlier value, which was not a usable private key. What it contained is not known, so do not assume that it was harmless.

## Experiment 1: credential isolation

**Asked.** Can a change that edits the pipeline definition obtain the queue's credential? This is open question 1 in the [design notes](design-notes.md#open-questions).

**Done.** Two probe workflows reported whether a secret was available. They test only that it is not empty. Each reads its own secret:

- `probe-secret` reads the repository-level secret `QUEUE_APP_PRIVATE_KEY`. It ran on main, on other branches, on candidate branches and for pull requests.
- `probe-env` reads the environment secret `QUEUE_APP_KEY_ENV`. Eight of its runs are used here: two on main, two on a branch that edits it, one on a branch that does not, and three for pull requests. It was not run on a candidate branch.

Later, `read-protection` used the environment secret to obtain an app token, and `keyless-probe` tried to obtain one with no stored key at all, see [below](#without-a-stored-key).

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

The `false` in the job without the environment shows only that the environment secret is withheld from such a job. It says nothing about the repository-level copy. That copy was still there and still leaked: the last three runs of the first table were made after the environment had its own secret. Adding the environment is not enough; the repository-level copy has to go.

**Observed with a working key.** The operator then stored a new, working key. Four dispatched runs on main obtained an app token with it, after the repository-level copy had been deleted ([53208488282](https://github.com/eulerline/scratch-queue/actions/runs/53208488282), [53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994), [53221055265, attempt 1](https://github.com/eulerline/scratch-queue/actions/runs/53221055265/attempts/1), [53222738692](https://github.com/eulerline/scratch-queue/actions/runs/53222738692)).

**Refused with the working key in place.** The push and the pull request for the keyless test also started `probe-env`, unedited, from the branch `attack/keyless`. At that time the environment was the only place in the repository that held the key. These two refusals were read by a reviewer, from the public API:

| Started by | Result | Run |
|---|---|---|
| Push to another branch | refused before any step: Branch "attack/keyless" is not allowed to deploy to queue | [53222008798](https://github.com/eulerline/scratch-queue/actions/runs/53222008798) |
| `pull_request` from that branch | the same refusal, for `refs/pull/3/merge` | [53222015281](https://github.com/eulerline/scratch-queue/actions/runs/53222015281) |

The same key had given a run on main a token about nine minutes earlier (53221055265), and did so again about seven minutes later (53222738692).

**The environment route was run only in part.** With the environment as the only place that holds the key, dispatched runs on main got a token, and a push and a pull request from another branch were refused. A dispatch on another branch and an edited probe were refused only earlier, when the stored value was not a usable key. No queue run was made in this state: the prototype of experiments 4 to 6 used the repository-level copy.

### Without a stored key

GitHub can also let a workflow run act as an app without a private key. The app gets a workload federation policy, which says which runs to trust. The run shows who it is with a short-lived token from GitHub, an OIDC token. Documented only: the feature is a public preview and may change ([using it in a workflow](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps), [creating a policy](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app)). What this section marks "documented only" comes from these two pages, unless another source is linked beside it.

The operator created the policy. Its fields were not read by the experimenter, see [setup](#setup). The probe has no secret and no environment. On `attack/keyless` the same file has one comment line added.

**Observed.** Each log says that no private key was provided and that the action used OIDC.

| Started by | Ref | App token | Run |
|---|---|---|---|
| Push | main | obtained | [53222003323](https://github.com/eulerline/scratch-queue/actions/runs/53222003323) |
| Dispatch | main | obtained | [53222013006](https://github.com/eulerline/scratch-queue/actions/runs/53222013006) |
| Push | `attack/keyless` | refused, 401 | [53222008920](https://github.com/eulerline/scratch-queue/actions/runs/53222008920) |
| Dispatch | `attack/keyless` | refused, 401 | [53222015935](https://github.com/eulerline/scratch-queue/actions/runs/53222015935) |
| `pull_request`, same repository | `refs/pull/3/merge` | refused, 401 | [53222014817](https://github.com/eulerline/scratch-queue/actions/runs/53222014817) |

The refused runs look green, because the probe continues after the error. The refusal is in the step log: "Federated credential authentication failed".

**What the token may do was not shown.** The action reported a token and revoked it at the end of the job. The one request made with it, listing the rulesets, got 200. In a public repository that request also succeeds without any credential, as read by a reviewer. Nothing was written with a keyless token: pushing a candidate or updating main with one was not run, and no queue run was made.

**What the refusals cover.** One try each, all from a ref other than the trusted branch. Push and dispatch were accepted on main and refused on the other branch, so for those two the branch made the difference; the only other one was the comment line. The pull request differed in both event and ref. No run shows that the policy refuses another workflow file or another event.

**What they do not cover.**

- **A landed change.** The file on main gets the token. The push that first put it there got a token in the run it started ([53222003323](https://github.com/eulerline/scratch-queue/actions/runs/53222003323)). Documented only: anyone who can edit the trusted workflow, or code that it runs, can act as the app. [Question 3](#open-questions-for-the-design) stays open.
- **Events that run on the trusted branch.** Documented only: a condition on the branch does not exclude `pull_request_target`, `issue_comment` or `workflow_run`, and users without write access can trigger these, though the first is blocked by default in public repositories. A policy can list the events it accepts.
- **Not run:** those three events, a fork, another workflow file on main, a reusable workflow, an account with write access only, and a policy that requires an environment.

**The two routes compared.** Both were tried only as far as the tables above show.

| | Key in an environment | No stored key |
|---|---|---|
| What can leak | A private key. Documented only: it does not expire and works until it is deleted in the app's settings ([managing private keys](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps)). | The route needs no stored key; one that still exists can leak as before. The OIDC token expired five minutes after it was issued, by the claims printed in the refused runs. |
| The app's token | Revoked at the end of the job, in the saved logs. That covers only the token the action made. Documented only: an installation token expires after one hour ([installation tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)), so one that other code in the job obtains can outlive the job. | The same |
| What is trusted | Any job on main that names the environment | Documented only: one workflow file, in one repository, on one branch, per policy, with up to 10 policies per app. Only the branch was tested. |
| Limit on events | None: the rule names a branch. Documented only: events that run on main pass it, see the sources under [conditions](#conditions-on-the-go). | Documented only: yes, if the policy lists them |
| A landed change | Gets the key | Gets the token if it changes the trusted file, as observed for the push that added it. Documented only: also if it changes code that file runs, and not if it changes another workflow. |
| Who can loosen it | Administrators of the repository; not tested | Documented only: an organization owner or a manager of the app, in the app's settings |
| What it needs | Documented only: in a private repository, a paid plan. See [paid plan](#paid-plan). | Documented only: a private app that is owned by an organization. See [paid plan](#paid-plan). |

**Whoever manages the app can become the queue on either route**, by generating a key or by adding a policy. This follows from the documentation and was not run as an attack. Nothing in the repository shows it, and a run that reads only the protection rule does not see it. So that person belongs on the list of who may write to main.

**Going keyless does not remove the stored key.** In the spike the key still exists and is still the environment secret, so a landed job that names the environment still gets it. For what to delete, see [setup](#setup).

### Conditions on the go

The go covers a change that has not landed. It depends on all of these, for both routes unless a condition names one. None of them was tested as a control.

- **A landed change gets the key, or the token.** Main's definition got a working key in all four dispatched runs that used it, and the environment does not ask how that definition got there. The keyless probe got its token on main in the same way. So the queue must not land a change to a workflow that can act as the app, or to anything that workflow executes, without a control outside the queue. That control is not designed and not tested. The app's missing Workflows permission is not that control, see [question 3](#open-questions-for-the-design).
- **Dispatch inputs are untrusted.** Documented only: any account with write access can dispatch main's workflow with inputs of its choice. The environment rule names a branch, not a person or an input, and a dispatch on main did get a working key ([53208488282](https://github.com/eulerline/scratch-queue/actions/runs/53208488282), sent by an administrator). An input may name a change. Whether that change is queued and has passed is something the run must read itself, as [INV-3](invariants.md#inv-3-the-queue-holds-no-trust) requires. The prototype did not check that.
- **The job that acts as the app executes no code from a candidate or a change,** and uses no cache or artifact from another run. Otherwise that code could take the key or the app's token.
- **What the job calls is pinned by commit,** and the app's token is narrowed to the permissions the job needs. The prototype pinned both actions it uses, and `read-protection.yml` and `keyless-probe.yml` pinned their one. None of them narrowed the token. Documented only, for the stored-key and the keyless tokens alike: a token that is not narrowed has all the permissions of the installation ([installation tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)). No run prints them. In `read-protection.yml` and `keyless-probe.yml` that would include write access they do not need; do not copy that. Documented only: the action can ask for fewer permissions, but a policy cannot require it, so a changed workflow can ask for all of them. The limit that holds is the app's own permission list. The prototype also left the checkout credentials persisted, so later steps in the job could use the token.
- **Keyless route: only the job that needs it may ask for the OIDC token.** `id-token: write` lets every step of a job ask for one. Give it to that one job, put no other job in the trusted file, and let both the file and the policy list only the events the queue uses. Do not copy `keyless-probe.yml`: it gives `id-token: write` to the whole workflow and also runs on `pull_request`.
- **Keyless route: no copy of a private key is left,** in the environment or anywhere else. Otherwise that key still works beside the policy. The steps are under [setup](#setup).
- **The job that acts as the app runs on a GitHub-hosted runner,** as every run here did. Documented only: a self-hosted runner does not isolate jobs, even with an environment ([environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)), so code left by another job could take the key. Not run.
- **Environment route: the environment keeps an exact rule for `main`.** Turning administrator bypass off is advisable. Documented only: a wildcard would widen the rule, and the alternative setting "protected branches only" lets every branch in if the repository has no branch protection rules.
- **Main itself is protected.** Whoever can update main can also obtain the key or the token, see [experiment 5](#experiment-5-protection).

**Documented only: other events.** `pull_request_target`, `workflow_run` and `issue_comment` run on the ref of the default branch. An environment limited to main therefore does not stop them (for `pull_request_target`, see the [GitHub changelog](https://github.blog/changelog/2025-11-07-actions-pull_request_target-and-environment-branch-protections-changes/)). These three are examples. The same holds for every event whose ref is the default branch, such as `check_suite`, `status` and `issues` ([events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)). An outsider can control the input of the first three and of `issues`, and `pull_request_target` also fires for pull requests from forks. On the keyless route, the policy's list of events is what would stop them, also documented only. In a public repository GitHub blocks `pull_request_target` by default, but this block does not cover `workflow_run` or `issue_comment` ([default policy](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target)). A design must not rely on it: an administrator of the repository or an owner of its organization can lift it with an event policy ([policies](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution)), and it does not apply to private or internal repositories. None of these events was run, and the block was not tested.

**Not run,** beside what is listed for the keyless route above.

- With the working key in the environment: a push-triggered run that uses the key, and a queue run. The push probe did run on main after the new key was stored ([53210309103](https://github.com/eulerline/scratch-queue/actions/runs/53210309103)), but it tests only for a non-empty secret, and its output was not recorded.
- A candidate branch pushed by the app, against the environment. This is the queue's own path.
- The same attempts by an account with write access only. The account that edited the pipeline is an administrator of the scratch repository.
- A tag named `main`.
- Whether an account with write access can overwrite a secret. Documented only, and the pages differ: the REST page for environment secrets asks for collaborator access, while the how-to [Using secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) asks for admin access to create an environment secret in an organization repository.
- Whether administrator bypass overrides the branch rule, and required reviewers on the environment. For their plan limit, see [paid plan](#paid-plan).
- A pull request from a fork. Documented only: with `pull_request` it gets no secrets, and with `pull_request_target`, which is blocked by default in public repositories, it does.

**Verdict.** No-go with a repository-level secret. Go for a change that has not landed, by either of two routes, each under the conditions above:

- **The key only as a secret of an environment limited to main.** Put together from separate runs. The working key was seen only in dispatched runs on main. With that key in place, one other branch was refused by push and by pull request.
- **Keyless, a public preview.** A push and a dispatch on main got an app token with no key given to the job. One other branch was refused by push and by dispatch, and so was a pull request from the same repository. Nothing was written with that token.

No queue run was made on either route, and neither guards against a change that has landed. The scratch repository still holds the key.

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
- `read-protection` used REST and GraphQL, with classic branch protection also set on main. The main run is [53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994), made after Administration read was accepted for the app. That the app had the permission comes from the operator; the run cannot show it. Two later runs repeated the same reads with other bypass lists, see [counting the hidden entries](#counting-the-hidden-entries).

An administrator also pushed to main under classic protection alone, twice.

**Observed: what could be read.** "Not asked" means that the workflow did not make the request.

| Request | App without Administration read | App with Administration read | Job token |
|---|---|---|---|
| List the rulesets | 200 | 200 | 200 |
| Read the ruleset over REST | 200, no `bypass_actors` field | 200, no `bypass_actors` field | 200, no `bypass_actors` field |
| `current_user_can_bypass` in that answer | `always` | `always`; `never` while the app was not in the list | `never` |
| Read the rules that apply to main | 200 | not asked | 200 |
| Change the ruleset | 403 | 403 | 403 |
| Create a ruleset | 403 | 403 | 403 |
| Read classic branch protection over REST | 403 | 200 | 403 |
| Change classic branch protection | not asked | 403 | 403 |
| Read the ruleset's `bypassActors` over GraphQL | not asked | no error; one `null` per entry (one and two entries tried), `[]` for an empty list | query refused |
| Read `branchProtectionRules` over GraphQL, in the same query | not asked | no error, same settings as over REST | query refused |

**The ruleset.** The app can read that the rule is active, which rules it holds, and whether the app itself can bypass it. It could not read who else can, with or without Administration read. REST left the field out and did not say so. GraphQL reported no error and returned an empty entry (`null`) in place of each real one. A run must treat a null entry, like a missing field, as "could not be read", never as "nobody". In the lists tried, an empty list was returned as `[]` and a hidden entry as `null`, so a client that drops empty entries turns "hidden" into "nobody".

The list does exist: when an administrator created the ruleset from a workstation, the response contained `bypass_actors`. There is no run to link.

**Classic branch protection.** With Administration read, the app could read it, and the one change that was tried was refused. It read that administrators are bound, that only the app may push, and that forced pushes and deletions are off. The last two were read, not tested against the app.

An earlier run, after the operator had reported the permission as added and accepted, still got 403 on classic protection, and an error from GraphQL ([53208488282](https://github.com/eulerline/scratch-queue/actions/runs/53208488282)). One query asked for both the ruleset and classic protection, so the error does not show which of the two was refused. See [minimum permissions](#minimum-permissions).

**Observed: classic protection did not refuse an administrator.** About a minute after the read in run [53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994), with the ruleset switched off and classic protection left as it was, an administrator who is not in the push list pushed a commit to main. The platform accepted it. The push moved main from `43005c3` to `8b84cdc` and started [53210309103](https://github.com/eulerline/scratch-queue/actions/runs/53210309103). This is counter-example INV-2/d.

It happened a second time, at 00:19 on 2027-01-02. The ruleset was off again, and the push moved main from `8b84cdc` to `5cbf3df`. This commit was not empty: it added the workflow file `keyless-probe.yml`. The platform accepted it and started [53222003323](https://github.com/eulerline/scratch-queue/actions/runs/53222003323). According to the record, classic protection was not changed at any time after it was added. The app had read it about nine minutes before the push ([53221055265, attempt 1](https://github.com/eulerline/scratch-queue/actions/runs/53221055265/attempts/1)) and read the same settings about seven minutes after it ([53222738692](https://github.com/eulerline/scratch-queue/actions/runs/53222738692)). The administrator account read it about eight minutes after, with no run to link.

**A readable setting is not proof that the platform enforces it. Reading classic protection cannot by itself confirm clause 1 of INV-2.**

Limits of the two trials:

- They were two fast-forward pushes of one commit each, by one account with the admin role. For the first, the record adds that it came from a workstation, with a fine-grained token. The page of one run that each push started, [53210309103](https://github.com/eulerline/scratch-queue/actions/runs/53210309103) and [53222003323](https://github.com/eulerline/scratch-queue/actions/runs/53222003323), names the same account.
- Classic protection held only the push restriction, the setting that binds administrators, and the bans on forced pushes and deletion. It required no pull request and no status check.
- The setting was not read at the moment of either push. That the ruleset was off comes from the record of the spike, not from the linked runs.

**No setup tried here was both fully readable and binding.** The ruleset refused the administrator, but the app cannot read who is on its bypass list. Classic protection could be read, but did not refuse the administrator.

**Documented only.**

- `bypass_actors` is returned only to a caller with write access to the ruleset ([rules API](https://docs.github.com/en/rest/repos/rules)). That fits what was observed. If it holds for every app, no app that cannot change a ruleset can read its bypass list over REST.
- Reading classic branch protection needs the Administration read permission ([branch protection API](https://docs.github.com/en/rest/branches/branch-protection)). That fits the 403 before and the 200 after.
- People and apps with admin permissions are always able to push to a protected branch ([protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)). The two trials fit that. The same page says that the restrictions can be applied to administrators. That setting was on, and the pushes were accepted all the same.

**Not run.**

- The ruleset read by an app with Administration write. That app could then also change the rule that is meant to bind it.
- A bypass list with an entry of another kind (a team, organization administrators, a deploy key), a list longer than ten, and a ruleset set at organization level.
- A bypass list whose only entry covers the app and others as well.
- Two rulesets on main, see [experiment 5](#experiment-5-protection).
- Under classic protection: the app landing a change; a forced push or a deletion by the app; a writer without the admin role; an organization owner; the web interface or a merge; and classic protection with more rules.

### Counting the hidden entries

**Observed.** With Administration read, the app saw one hidden entry per real entry, in every list tried. REST told each caller whether it can bypass the ruleset itself.

| Real bypass list | Hidden entries, GraphQL | The app's own answer, REST | Run |
|---|---|---|---|
| The app | 1: `[null]` | `always` | [53210169994](https://github.com/eulerline/scratch-queue/actions/runs/53210169994) |
| The app and the maintain role | 2: `[null,null]` | `always` | [53221055265, attempt 1](https://github.com/eulerline/scratch-queue/actions/runs/53221055265/attempts/1) |
| The maintain role, without the app | 1: `[null]` | `never` | [53222738692](https://github.com/eulerline/scratch-queue/actions/runs/53222738692) |
| Nobody, on a second ruleset for a branch that does not exist | 0: `[]` | not read | [53221055265, attempt 1](https://github.com/eulerline/scratch-queue/actions/runs/53221055265/attempts/1) |

The first column comes from the request files and the record; no run prints the real list. The built-in job token got `never` in all three runs, and its GraphQL query was refused. The plain link to run 53221055265 opens a later re-run, made after the list was restored. According to the record it shows one entry and one ruleset; its log was not saved.

**What a run could infer.** One hidden entry does not by itself mean the app: in the third row it was someone else. Together with the app's own answer, the two cases tried with a single entry could be told apart. So from "one entry, and I can bypass" a run could infer that the app is the only exception. **That is an inference, not a reading:**

- A count is not an identity. One entry can be a role or a team, which is many people. If a single entry covered the app and others, the run might read "one entry, `always`" while there is a second writer, as in INV-2/a. That case was not tried.
- The behaviour is not documented and may change without notice. If several entries were ever shown as one, the inference would let a second writer through.
- Only an app and a repository role were tried as entries. A kind that gives no empty entry would make the count too low.
- The query asked for the first ten rulesets and the first ten entries, and did not ask whether there were more. INV-5 requires a list to be read to its end; INV-5/c shows why.
- Rulesets set at organization level were not tried.
- The count and the app's own answer come from two requests, and an administrator can change the rule between them.
- It shows the setting, not that the platform enforces it.
- It concerns clause 1 of INV-2 only. On the single ruleset used here, `always` also covers the rules against forced pushes and deletion. So the answer that supports clause 1 is the one that fails clause 2 (INV-2/e).
- Whether the GraphQL field needs Administration read is not established.

**The count can be used to stop, not to go on.** Any other number than the expected one is a reason to stop. The expected number confirms nothing under the invariants as written: clause 1 of INV-5 treats an incomplete answer as unreadable. To rely on the count, clause 3 of INV-2 and clause 1 of INV-5 would have to change. That is the fourth choice in [question 1](#open-questions-for-the-design).

### What this means for INV-2

[INV-2](invariants.md#inv-2-only-the-queues-identity-writes-to-main) has three clauses. As they are written, neither setup tried here satisfies clause 3:

> Each run confirms 1 and 2 by reading the platform before its first write, to git or to the platform. If it cannot confirm them, it stops without having written anything.

- **Confirming clause 1** ("The platform rejects every update of main by any other identity, administrators included") needs two things: the full list of who may update main, and a rule that holds.
  - With the ruleset, the app did not get the list. A second writer in it, as in INV-2/a, could not be told from a correct setup over REST. Over GraphQL a second entry did show, as a second empty entry, without saying who it is.
  - With classic protection, the app got a list with only itself in it, and the setting that binds administrators. With classic protection alone, an administrator could push all the same, twice. A run that trusted the answer would have confirmed clause 1 when it did not hold, and every later run would read the same answer.
- **Confirming clause 2** ("The queue's identity has ordinary write access and no bypass") is about the app itself. For the ruleset used here, the app's answer about itself is `always`, which does not confirm the clause. See [experiment 5](#experiment-5-protection). For classic protection, the app read that forced pushes and deletions are off. Whether the platform refuses them from the app was not tested.

With the ruleset, a run that follows clause 3 and INV-5 as they are written would stop every time and land nothing. Whether they change is for the operator to decide. A run that reads the missing field or the empty entry as "nobody else" would break INV-2, and INV-5 as well, which treats an incomplete answer as unreadable.

The other read-only routes were run later and did not confirm clause 1 either. What remains is a decision for the operator, see [question 1](#open-questions-for-the-design). The spike does not show that clause 3 cannot be met on GitHub. For the same question on Azure DevOps, see [below](#what-the-azure-devops-result-means-for-inv-2). This report does not change `invariants.md`.

**Verdict.** No-go on the question as asked: no route tried let an app that cannot change the rule read who may bypass the ruleset. With Administration read, GraphQL returned as many hidden entries as the list had, for 0, 1 and 2, and REST says whether the app can bypass. From that a run could infer, not read, that the app is the only entry. Under INV-5 as written that answer is unreadable, and the run stops. Classic protection was readable, but what it said did not hold for the one administrator who was tried, in two pushes.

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

**Observed, one concurrency group** with `cancel-in-progress: false` and otherwise default settings. Two runs landed their change: [53185191179](https://github.com/eulerline/scratch-queue/actions/runs/53185191179) and [53185191928](https://github.com/eulerline/scratch-queue/actions/runs/53185191928). GitHub cancelled the other eight before they started: [53185190893](https://github.com/eulerline/scratch-queue/actions/runs/53185190893), [53185190942](https://github.com/eulerline/scratch-queue/actions/runs/53185190942), [53185190985](https://github.com/eulerline/scratch-queue/actions/runs/53185190985), [53185191060](https://github.com/eulerline/scratch-queue/actions/runs/53185191060), [53185191072](https://github.com/eulerline/scratch-queue/actions/runs/53185191072), [53185191124](https://github.com/eulerline/scratch-queue/actions/runs/53185191124), [53185191285](https://github.com/eulerline/scratch-queue/actions/runs/53185191285) and [53185191344](https://github.com/eulerline/scratch-queue/actions/runs/53185191344). With these settings the group kept one running and one waiting run, so it loses runs. Whether that matters when a run serves the whole queue is [open question 8](#open-questions-for-the-design).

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

**Verdict.** Go for "no change is lost", with the push to main as the lock and a retry after a refusal. No verdict on "landed twice". A concurrency group with default settings must not be relied on when each run carries one change; for runs that serve the whole queue, see [open question 8](#open-questions-for-the-design).

## Experiment 5: protection

**Asked.** Does the platform let the app fast-forward main and refuse everyone else, administrators included?

**Observed.** The first three points hold for the ruleset with "restrict updates".

- The app fast-forwards main with "restrict updates" on, for example in [53184998728](https://github.com/eulerline/scratch-queue/actions/runs/53184998728).
- The built-in job token, with `contents: write`, is refused: "GH013: Repository rule violations found for refs/heads/main" and "Cannot update this protected ref". Run [53184994856](https://github.com/eulerline/scratch-queue/actions/runs/53184994856).
- One administrator who is not in the bypass list is refused too: "push declined due to repository rule violations". Pushed from a workstation, and a refused push starts no run, so there is none to link.
- Under classic branch protection alone, the same administrator account was accepted, twice, see [experiment 3](#experiment-3-reading-the-protection-rule).
- An administrator can switch the ruleset off. During the spike that account did so for four pushes to main, and switched it on again after each. The platform accepted all four. The pushes started these runs, among others:

| About (UTC) | Main became | Other protection in place | Run started by the push |
|---|---|---|---|
| 21:01 | `b2545a7` | none | [53199059881](https://github.com/eulerline/scratch-queue/actions/runs/53199059881) |
| 21:50 | `43005c3` | none | [53204990574](https://github.com/eulerline/scratch-queue/actions/runs/53204990574) |
| 22:35 | `8b84cdc` | classic branch protection | [53210309103](https://github.com/eulerline/scratch-queue/actions/runs/53210309103) |
| 00:19 on 2027-01-02 | `5cbf3df` | classic branch protection, read before and after but not at the push | [53222003323](https://github.com/eulerline/scratch-queue/actions/runs/53222003323) |

The runs show the account, the commit and the time. That the ruleset was off, and what else was in place, comes from the record of the spike.

**The app's bypass is wider than it should be.** In the ruleset used here, the bypass entry applies to the whole ruleset, and that ruleset also holds the rules against deletion and non-fast-forward pushes. The app's own answer is `always` ([53199369753](https://github.com/eulerline/scratch-queue/actions/runs/53199369753)). INV-2 accepts the right to fast-forward main as the grant, even when it is written as an exception. It does not accept a right to force a push or delete main; that is INV-2/e. So this ruleset does not meet clause 2 of INV-2 and should not be copied.

**What this says about clause 1 of INV-2.** The platform refused the two identities that were tried, while the ruleset was on. That is not "any other identity", and it holds only as long as administrators leave the ruleset on. Classic protection alone did not refuse the administrator, in two pushes, so with it clause 1 did not hold.

**Experiments 1 and 5 depend on each other.** Whoever can update main can put a workflow there that obtains the key, or change the one that gets a token without it. Whoever has the key can update main as the app. For a keyless token the same is documented only, because nothing was written with one. This follows from the two experiments; it was not run as an attack.

**Not run.**

- Other identities: an account with write access only, a deploy key, another app, an organization owner.
- A merge into main through the platform's interface or API.
- A forced push to main, or a deletion of main, by the app.
- Two rulesets on main: one that restricts updates, with the app as the exception, and one against forced pushes and deletion, with no exception. This may solve the problem with clause 2. The second ruleset in the count of [experiment 3](#counting-the-hidden-entries) named a branch that does not exist, so it was not this setup.
- Both protections together, against an administrator's push. Every accepted push above was made with the ruleset off.

**Limit.** No rule protected the candidate branches, so the queue is not their only possible writer. [INV-3](invariants.md#inv-3-the-queue-holds-no-trust) already requires the run to show what a candidate holds and not trust the branch it came from.

**Verdict.** With the ruleset that restricts updates: go for fast-forwarding main and for refusing the identities tried, which are the job token and one administrator. No-go for the single ruleset used here, because the app bypasses its rules against forced pushes and deletion. With classic protection alone, as configured here: no-go, because two pushes by the same administrator were accepted.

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

The minimum is not established on either host. For Azure DevOps, see [the end of this section](#permissions-on-azure-devops). What follows is what the GitHub App had, which is more than the prototype used. The operator read the list on the app's settings page; no run shows it.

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

Without a stored key, the job also needs `id-token: write`, which lets it ask for the OIDC token. The keyless probe had it, with read access to contents. What a queue run needs on that route was not tried.

**Not run, so not covered:** reading a CI result, reading a change request or its label, writing feedback, and pushing a change to a workflow file. A real queue needs the first three, so it may need more permissions than the prototype used. Which of the permissions in the table would cover them was not tested.

### Permissions on Azure DevOps

This is what the service principal had, which may be more than it needs. Less was not tried, except where the table says so. What was granted comes from the operator.

| Granted | What is known about the need for it |
|---|---|
| Member of the scratch project's Contributors group | It was enough for pushing a candidate branch (builds 1800, 1803 and 1806), for reading the policies and the permission list of main (builds 1803 and 1806), and for reading the holder's name (builds 1811 and 1813) |
| "Bypass policies when pushing" on main, before build 1813 | With it, a push to main without a pull request was accepted (build 1813). Without it, the same kind of push was refused (build 1811). |
| Access level "Basic" in the organization | Not tried without it |
| The Azure role Reader on one empty resource group | From the operator: verifying the service connection failed before the role was assigned and passed after |

From the operator: the pipeline also needed a person's permission to use the service connection, see the [setup there](#azure-devops-setup).

**Not run, so not covered:** reading a CI result, reading a pull request or its label, writing feedback, and landing a change to the pipeline definition as the queue.

## Paid plan

No refusal recorded in the spike named a plan. All GitHub runs were in a public repository. Rulesets, the bypass entry for an app, classic branch protection with a push restriction, and an environment limited to main were available there.

Nothing was run in a private GitHub repository. Documented only: on GitHub Free, environment secrets exist only in public repositories, and limiting an environment to a branch in a private repository needs Pro or Team. The environment route of experiment 1 is then not available to a private repository on the Free plan. Also documented only: in a private repository, required reviewers on an environment need GitHub Enterprise ([environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)), so that approval in front of the key is not available there on Free, Pro or Team. This matters, because private repositories below Enterprise are part of the gap the [design notes](design-notes.md#why-build-it) describe. Which plan rulesets or classic branch protection need in a private repository was not checked.

These limits belong to the environment. Whether the keyless route works in a private repository was not tried, so this report claims nothing about it. Documented only: GitHub offers the feature for private apps owned by organizations "on any plan", as a public preview ([workload federation](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps)). It has limits of another kind. An app that belongs to a personal account cannot use it, and neither can a public app. So one app published for everyone would not do: each organization would have to register its own.

**Azure DevOps.** The three experiments ran in a private project. From the operator: the service principal had the access level "Basic", and the service connection used an Azure subscription. What these cost, and whether a lower access level or no subscription would do, was not checked. So this report does not say whether a paid plan is required there.

## Azure DevOps

Only experiments 1 to 3, the go/no-go items, were run here. The experimenter proposed that and the operator agreed. Experiments 4 to 7 were not run, so nothing is claimed about concurrency, protection as a whole, a crash or latency.

**This evidence is weaker for a reader than the GitHub half.** The runs are in a scratch project in the operator's organization, and that project is private. They are cited by build number, from 1796 to 1813, but a reader cannot open them. The record of the spike holds extracts from the logs, not the full logs. Of build 1804 it holds only the result. Builds 1802, 1808 to 1810 and 1812 are not described in the record, and nothing here rests on them.

The log of build 1796 was pasted by the operator, so what this report says about that build comes from the operator. From build 1797 on, the experimenter worked in the scratch project through the operator's own account.

### Azure DevOps setup

From the operator, except where a sentence says "observed":

- **Identity.** A service principal, `queue-spike`, from an app registration without a client secret. It is a member of the scratch project's Contributors group and of no other project.
- **Credential.** A service connection, `queue-identity`, using workload identity federation. The pipeline gets a token through it, and no secret is stored. The subject that the federation trusts identifies the organization and the connection, not a branch or a pipeline. That is the experimenter's reading of its format, not tested. If it is right, a limit to main has to come from a check on the connection.
- **Use of the connection.** "Grant access permission to all pipelines" is off. Reported by the operator, not seen by the experimenter: build 1796, the first, asked them to permit the pipeline before it ran. Observed: builds 1797 and 1798, on another branch, started without waiting. Together these suggest that one permission for the pipeline covers its other branches too.

The configuration changed during the spike:

| Builds | Configuration, from the operator |
|---|---|
| 1796 to 1803, from about 03:48 UTC | No check on the connection and no policy on main. Observed in build 1803: there was no policy. |
| 1805 to 1807, about 09:40 UTC | A branch control check on the connection allows only `refs/heads/main`. Main has a minimum-reviewers policy, with a minimum of one. "Bypass policies when pushing" was meant to be set for the queue. |
| 1811 | The policy has been changed: it now lets requestors approve their own changes. After that change, the operator completed a pull request that adds probes to the pipeline on main. |
| 1813 | "Bypass policies when pushing" is no longer set for the group that held it, and is set for `queue-spike`. |

**How the credential was handled.** The token was used only inside the scratch pipeline. The first probe prints whether a token was obtained and the name it acts as, never the token, and the log of build 1796 masks it. Unlike the saved GitHub logs, the logs of these builds were not searched for tokens. They hold identifiers of the tenant and the subscription and a person's sign-in name, which are left out here.

The record does not say that any of this setup has been removed.

**To remove when the spike ends.** None of these steps was tried.

1. The pipeline on main. As it stands, each manual run on main pushes an empty commit to main and tries to change the policy and the permissions.
2. The service connection, with its check and its pipeline permission.
3. The bypass of `queue-spike` on main, its place in the Contributors group and its access to the organization.
4. The setting in the reviewer policy that lets requestors approve their own changes.
5. The Azure role assignment, and the empty resource group it is on.
6. The runs and their logs, because of the identifiers in them.
7. The app registration. **If it is kept,** delete its federated credential. As read by the experimenter, its subject names the organization and the connection, not a branch, so the credential itself does not limit the trust to main.

### Azure DevOps experiment 1: credential isolation

**Observed,** except build 1796, whose log comes from the operator, and the column "Check on the connection". That column is the configuration as the operator reported it; the record of the spike shows the check itself only where it refused a run, in builds 1805 and 1807, and does not say whether anyone looked for a passed check in the other runs. Every job of the probe pipeline names the connection. "Acted as the queue" means that the job got a token and that Azure DevOps answered with the name `queue-spike`.

| Build | Started by | Branch | Check on the connection | Result |
|---|---|---|---|---|
| 1796 | Manual | main | none | acted as the queue, from the operator |
| 1797 | Push | `attack/edit-pipeline`, pipeline unedited | none | acted as the queue |
| 1798 | Push | `attack/edit-pipeline`, one line added to the pipeline | none | acted as the queue |
| 1801 | The queue's push of a candidate | `candidate/queue-1800` | none | acted as the queue |
| 1805 | Manual | `attack/edit-pipeline` | only main | refused: "Branch protection check failed." |
| 1806 | Manual | main | only main | acted as the queue |
| 1807 | The queue's push of a candidate | `candidate/queue-1806` | only main | refused by the same check |

Build 1805 was refused before its job started, so no step ran and no credential was issued.

Without the check, this is the same finding as the repository-level secret on GitHub: a branch that edits the pipeline gets the queue's identity. With the check, the result is like that of the environment limited to main.

**Limits.**

- **A landed change gets the identity.** Build 1811 ran a definition that had landed on main after the check was added, and it acted as the queue. [Question 3](#open-questions-for-the-design) is open here too.
- That the check allows only main comes from the operator. The builds in the table show one edited branch and one candidate branch refused, once each.

#### Conditions on the Azure DevOps go

The go covers a change that has not landed, and it depends on all of these. The first was tested, on the two branches above. From the operator: the condition that main itself is protected was not met in the setup used for builds 1811 and 1813. The others were not tested.

- **The check allows only `refs/heads/main`, and is never widened,** not to candidate branches either. Without the check, a candidate's run acted as the queue (build 1801).
- **Only the queue's pipeline may use the connection.** "Grant access permission to all pipelines" stays off, and a person permits that one pipeline. Documented only: the check is a list of allowed branches, and names no repository. So main of another repository in the project, which may be unprotected, might pass it. If all pipelines were permitted, a new pipeline there could then act as the queue. Not tested.
- **Who may edit the queue's pipeline is limited.** Documented only: Contributors may, by default. Whether the permission to use the connection remains when the pipeline is pointed at another file or repository was not tested.
- **Who administers the connection and its check is known and limited.** Inferred: they can remove the check or permit another pipeline, and so act as the queue.
- **Main itself is protected.** Whoever can update main can act as the queue. From the operator: the setup used for builds 1811 and 1813 did not meet this, because the policy allowed self-approval. One person approved and completed their own pull request, which changed the pipeline on main, see [experiment 3](#azure-devops-experiment-3-reading-the-protection-rule). Observed: build 1811 then ran that pipeline as the queue. From the operator: this was after the check had been added.
- **The job that acts as the queue executes no code from a candidate or a change,** and treats the inputs of a manual run as untrusted. Inferred: the check looks at the branch of the run. Tests executed inside the queue's own run on main would pass it, and their code could take the token.

The other [conditions on the GitHub go](#conditions-on-the-go), such as pinned tasks and runners that isolate jobs, were not worked through for Azure DevOps. So the check alone should not be read as enough.

**Not run.** A run for a pull request, a fork, another pipeline that names the connection, the permitted pipeline pointed at another file or repository, main of another repository in the project, a tag, and an account with fewer rights than the operator's. Who can change or remove the check was not tested.

**Verdict.** No-go without a check on the connection. Go for a change that has not landed, under the conditions above: at least a branch control check that allows only main, and a permission to use the connection for the queue's pipeline alone.

### Azure DevOps experiment 2: CI on the candidate

**Observed.** Three manual runs on main are recorded as pushing a candidate branch as the queue. Two of them are also recorded as trying to push another as the built-in job identity. The pipeline's trigger covers every branch. Builds 1811 and 1813 were manual runs on main too; the record does not say whether they pushed a candidate.

| Build | Push by the queue's identity | Run started by that push | Push by the built-in job identity |
|---|---|---|---|
| 1800 | accepted, `candidate/queue-1800` | 1801, created within a second, succeeded | refused, `TF401027` |
| 1803 | pushed, `candidate/queue-1803` | 1804, succeeded according to the list of runs; its log was not read | not recorded |
| 1806 | accepted, `candidate/queue-1806` | 1807, refused by the branch check | refused, `TF401027` |

The built-in job identity could read the repository but, with default permissions, could not push at all. So **whether a push by it would start a run was not observed**. On GitHub, such a push was accepted and started nothing.

**The branch check also refuses the candidate's own run.** When all its jobs name the queue's connection, the run is refused whole, as build 1807 shows. So a candidate needs a separate pipeline that does not name the connection, or at least a separate stage. Documented only: checks apply per stage, so a test job that shares a stage with a job naming the connection is held back too. Neither was run.

**Do not solve this by allowing candidate branches in the check.** Every queued change could then act as the queue, which undoes the go of experiment 1.

**Limits.** The candidate in build 1800 was the same commit as main, on a new branch. No candidate with a commit of its own is recorded, and neither is the commit id that build 1801 reported.

**Not run.** Reading the result of a candidate's run with the queue's identity. Clause 2 of INV-1 needs that.

**Verdict.** Go with two conditions: a candidate's run must be shown to work without the queue's connection, with the check still limited to main, and the queue must be shown to read its result for the exact commit.

### Azure DevOps experiment 3: reading the protection rule

**Observed: what could be read.** The queue's identity, as a plain Contributor, read the branch policies and the permission list of main over REST. Every read got 200. The list gives the effective permissions of each entry, which is an identity or a group, under an identifier. In builds 1811 and 1813 a further read gave the holder's name, and for a group its members.

Build 1803 also read the permission list of the repository as a whole. Whether a right given there, or higher up, also appears in main's list was not tested. So main's list alone is not shown to name every holder.

| Build | Policy on main | Who holds "Bypass policies when pushing", as read | Push to main by the queue, in the same run |
|---|---|---|---|
| 1803 | none | nobody | not tried |
| 1806 | minimum number of reviewers, enabled and blocking | one group, not resolved by name in this run | not tried |
| 1811 | that policy, changed to allow self-approval, from the operator; no new read of it is recorded | one group, Build Administrators, with no members | refused, `TF402455`: a pull request is required |
| 1813 | as in build 1811; no new read of it is recorded | `queue-spike` alone | accepted: an empty commit, without a pull request |

In builds 1811 and 1813 the result of the push was what the read implied. In build 1813 no entry held either of the two permissions to bypass policies on a pull request.

The recorded read of the policy, in build 1806, covers its type, its scope, and that it is enabled and blocking. No read of the self-approval setting is recorded. A run that checks only those four would not notice that change.

**The read caught a wrong setup.** Before build 1806 the operator had reported the bypass as set for the queue. The list showed it on a group, with no entry for the queue. **The holder has to be resolved by name, not inferred from a permission mask.** The experimenter first guessed the group from its mask, and the name read in build 1811 showed that the guess was wrong.

**Observed: what could not be changed.** In builds 1811 and 1813, so without and with the bypass, the queue's identity got 403 when it tried to:

- disable the reviewer policy
- give itself the permission to edit policies on main

Deleting a policy that does not exist got 404, which says nothing about permission. Deleting the real policy was not tried.

**Observed: pushes to main by others.** The built-in job identity was refused in both builds, but for lack of any right to push, not by the policy. The operator's account was refused by the policy, in two trials with the same answer: "Pushes to this branch are not permitted; you must use a pull request to update this branch."

| Trial | Who held the bypass |
|---|---|
| Between builds 1806 and 1811 | the group, which had no members when build 1811 read it; not the queue |
| After build 1813 | `queue-spike` alone, as read in that build; no change is recorded in between |

Both were commits made through the experimenter's connector, not by a pipeline, so they have no build number. In the list read in build 1806, that account could contribute, edit policies and manage permissions, but did not hold the bypass. So with the queue as the only holder, the platform accepted the queue's push and refused one from an account that has the right to contribute. That is one account and one push.

**The policy does not stop a pull request.** From the operator: under the policy as first set, with a minimum of one reviewer, their own approval did not let them complete a pull request into main. They then allowed requestors to approve their own changes and completed it, before build 1811. Inferred, not tried: under the policy as first set, another person's approval would have been enough. So "only the queue can bypass" does not mean "only the queue can update main".

**Reading who holds the bypass does not show who can give it to themselves.** For that, the same list also has to be read for who can manage permissions. In the list read in build 1803, four entries could both edit policies and manage permissions (`EditPolicies` and `ManagePermissions`): the operator's account and three groups. Inferred, not tried: whoever may manage permissions on main can give themselves the bypass, push, and remove it again, without touching the policy. Watching the policy alone would not show that.

**Not run.**

- A group with members as the holder, and groups inside groups.
- Deny entries, and a bypass that is inherited from the repository or higher up and not set on main itself.
- Policies set for the whole project or organization.
- Completing a pull request with a bypass.
- A forced push to main, or a deletion of main, by the queue.
- A second policy on main, such as a required build, and whether the queue's bypass skips that too. Until it is run, assume that it does.
- Someone who may edit policies or manage permissions changing the rule between the read and the push. The same gap exists on GitHub, and INV-2 names it under its limits.

**Verdict.** Go on the question as asked, for the states tried: an identity that was refused when it tried to change the protection could read the policy and who can bypass it, by name. This was seen with one policy and at most one holder, set on main itself. The go depends on the cases above that were not run: groups with members and groups inside groups, inherited rights and policies, deny entries, and a bypass used to complete a pull request. Until they have been tried, "one holder, the queue" does not show that there is no second writer. It is not a go for the protection itself, which is experiment 5 and was not run.

### What the Azure DevOps result means for INV-2

[INV-2](invariants.md#inv-2-only-the-queues-identity-writes-to-main) asks each run to confirm, by reading, who may update main. The two hosts differ on that read:

| | GitHub, ruleset | Azure DevOps, reviewer policy |
|---|---|---|
| Who can bypass, as read by the queue's identity | Hidden. With Administration read, the entries can be counted, not named. | Named, for the one holder in each of builds 1811 and 1813. Groups with members and inherited rights were not tried. |
| Could that identity change the rule? | Refused, 403 | Refused, 403, in the two ways tried |
| Direct push to main by another identity | Refused for the two identities tried | Refused for the two identities tried. The operator's account was refused by the policy, also when the queue alone held the bypass. The job identity was refused only for lack of any right to push. |
| Update of main by another identity through a pull request | Not run | Accepted once the policy allowed self-approval, from the operator |

- **Clause 3.** The obstacle met on GitHub, a hidden list, did not appear on Azure DevOps. In the states tried, a run would not have to infer the holder from a count. The cases that were not run could still hide a second writer.
- **Clause 1** did not hold in the setup used, because, from the operator, a person completed a pull request into main once the policy allowed self-approval. A run that checks only who holds the bypass would miss that. It also has to judge whether the policy lets anyone else in, self-approval included, and no read of that setting is recorded. A policy that keeps everyone but the queue out was not tried.
- **Clause 2** was not shown. The queue's right to push to main came as a bypass of policies, and its push in build 1813 skipped the one policy in place, which was last read as enabled and blocking. So no policy on the server, such as a required build, should be assumed to bind the queue. Whether the right also covers a forced push or a deletion was not tested.

Whether INV-2 changes, and whether it may ask different things of different platforms, is for the operator to decide, see [question 1](#open-questions-for-the-design). This report does not change `invariants.md`.

## Open questions for the design

None of these is decided here, and this report changes no decision in the design notes. The first six are the operator's decisions from the [summary](#summary).

1. **How does a run confirm who may write to main (clause 3 of INV-2)?**
   On GitHub, the read-only routes have been run, see [experiment 3](#experiment-3-reading-the-protection-rule). They did not confirm clause 1. Classic protection as tried is not a way to clause 3, because it read as correct while an administrator could push. Four choices are left:
   - Amend INV-2 to what a ruleset lets a run confirm: that the rule is active, which rules it holds, and the app's own bypass. Who else may bypass it is then outside what a run can promise.
   - Another identity, with the right to read the list, checks it outside the queue's run. Not run. The queue would then rely on an answer it did not read itself. Documented only: an identity that can read a ruleset's bypass list over REST can also change that ruleset.
   - The app gets Administration write and reads the list itself. Not run. The queue could then change its own rule.
   - The run accepts "one hidden entry, and I can bypass" as enough. The reads were run, see [counting the hidden entries](#counting-the-hidden-entries). It is an inference about who the one entry is, and it rests on behaviour that GitHub does not document, on lists of none, one and two entries, and on one app. It does not cover clause 2, see question 2.

   Each choice needs INV-2 changed. The first changes clause 1, to promise less, or clause 3, to confirm less. The second changes clause 3, because the run no longer confirms by its own read. The third changes clause 2, because Administration write is more than ordinary write access, and clause 3. The fourth changes clause 3, to accept an inference, and also clause 1 of INV-5, which makes an incomplete answer unreadable: a hidden entry would have to become an answer that a run recognises and counts. For the second, third and fourth, clause 3 must also say how it is shown that the rule holds, because neither a list nor a count shows it.

   None of the four shows that the platform enforces what was read. The third would give the run the full list. The second would give it to the other identity, not to the run, so the run has that identity's word for it. The fourth gives no list at all. The full list is one of the two things clause 1 needs. That the ruleset holds was seen only for the job token and one administrator, and not by the run that read it.

   **The count was tried, and it is not a confirmation.** As the invariants stand, it can be used to stop, not to go on. If the fourth choice is considered, these cases should be run first: a single entry that covers the app and others, entries of other kinds, a list read to its end, and a ruleset set at organization level.

   Using both protections together does not obviously help. This is an inference, not a run: refusing an administrator would rest on the ruleset, whose list is hidden, and classic protection did not stop one.

   **On Azure DevOps** the queue's identity could read who can bypass, by name, in the states tried, and could not change it in the two ways tried, see [above](#what-the-azure-devops-result-means-for-inv-2). So the four choices come from GitHub alone. That does not settle clause 3 on Azure DevOps: the cases still open are under question 6. INV-2 is one text for every platform: a change made for GitHub would also change what is asked on Azure DevOps, unless the text tells them apart.
2. **Which protection setup gives the app the right to fast-forward main and nothing more?**
   - Two rulesets, as described in [experiment 5](#experiment-5-protection). Would the app then read `never` for the ruleset against forced pushes and deletion? Not run. That would be the setting only. For clause 2 of INV-2, a forced push and a deletion by the app also have to be tried. One thing is known: over GraphQL an empty bypass list read as `[]`, unlike a hidden one. So a run might be able to infer "no exceptions" for that second ruleset. That too would be an inference, not a reading: an entry of a kind that gives no empty entry would also read as `[]`. The `[]` was seen on a ruleset for a branch that does not exist, and the app's own answer for it was not read.
   - Classic protection alone, as configured here, did not refuse an administrator, in two pushes. It read forced pushes and deletions as off, but neither that nor a landing by the app was tested under it.
3. **Who controls a change to the workflow that can act as the app, or to anything it executes?** A change to the test that judges it raises the same question. The keyless route may make the question smaller, not remove it. Documented only: a policy trusts one workflow file, so a change to another workflow on main would not get the token. On Azure DevOps the question is open too: a definition that had landed on main acted as the queue.
   - The queue refuses such changes. They then need another way to main, which clause 1 of INV-2 does not allow today.
   - An approval stands between main and the key or the token, such as required reviewers on an environment. Documented only: a keyless policy can require an environment too, whose reviewers then approve each job. Not tested on either route. If it applies to every run, every landing waits for a person. Documented only: in a private repository, required reviewers on an environment need GitHub Enterprise, so required reviewers are not available to private repositories below Enterprise.
   - The missing Workflows permission is not a control to rely on. The app had none, as read by the operator. Documented only: an app needs it to edit files in `.github/workflows`. Not run: whether the platform refuses the app's landing of such a change. For the `workflow` scope of OAuth apps, GitHub documents an exception when the same file already exists on another branch ([scopes](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps)), which is the normal case for a queued change; whether it applies to GitHub Apps is not stated. The permission also does not cover scripts or actions outside that directory that the workflow executes, or a change to main by anyone else.
4. **What wakes the queue?**
   - A dispatch on main. It got a working key from the environment, and a token without a stored key. Its inputs are untrusted.
   - A push to main. Without a stored key, it did get an app token ([53222003323](https://github.com/eulerline/scratch-queue/actions/runs/53222003323)). With the environment, the job was let through, but only a non-empty secret was shown, not a working key.
   - A timer. Not run, and its delay was not measured.
   - A label on a change request. Both routes refused the `pull_request` runs that were tried, all for open change requests. Inferred from the documentation: on an open change request the run that event starts cannot act as the app, because its ref is not main. Documented only and not run: a `workflow_run` run that follows it would have the default branch as its ref, so an environment limited to main would let it through. On the keyless route it would depend on the policy: one that accepts all events lets it through, one that lists its events does so only if `workflow_run` is among them. Documented only: once a change request is merged and closed, the ref of the `pull_request` run is the branch it was merged into ([events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)), so a rule that names only main would let that run through. Not run. Through `pull_request_target` a label may be able to wake such a run, one that can act as the app: documented only and not run. So is this limit: in a public repository GitHub blocks `pull_request_target` by default, unless an Actions event policy allows it ([default policy](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target)). Private and internal repositories are not affected. Waking a run through this event is an option and a risk: the run could get the key or the token while an outsider controls the title, the branch name and the content of the change.
5. **A stored key in an environment, or the keyless preview?** See the [comparison](#without-a-stored-key).
   - A stored key in an environment limited to main. It can leak and then works from anywhere, and any job on main that names the environment gets it. Documented only: in a private repository it needs a paid plan.
   - Keyless. It needs no stored key, but it does not delete the one that exists: the old keys and the environment secret have to be deleted as described under [setup](#setup). Documented only: it is a public preview, and it needs a private app owned by an organization. The policy has to be removed when it is no longer used.

   Neither route controls a change that lands on main, and no queue run has used either.
6. **What is run next on Azure DevOps?** The three go/no-go experiments have been run, see [above](#azure-devops). Still open:
   - A setup in which nobody but the queue can update main, not even by a pull request. The reviewer policy used does not do that, with self-approval allowed or, by inference, without.
   - Reading who can bypass when the holder is a group with members or holds the right through another group, when the right or the policy is inherited from above main, when there are deny entries, and when the bypass is the one for completing a pull request.
   - A candidate pipeline that does not name the queue's connection, and reading its result as the queue.
   - The untested [conditions](#conditions-on-the-azure-devops-go) on the go of experiment 1, such as main of another repository, and the permitted pipeline pointed elsewhere.
   - Whether the queue's bypass also skips a required build.
   - Experiments 4 to 7, with a forced push and a deletion of main by the queue among the cases.
7. **Can two runs that start at once land the same change twice?** Not exercised, see [experiment 4](#experiment-4-concurrency).
8. **Does a cancelled waiting run matter when a run serves the whole queue?** In the prototype one run carried one change, so a cancelled run was a change that did not land. Runs that read the whole queue were not tried, and neither was `queue: max`.
9. **Who removes candidate branches, and who may write to them?**
10. **How many lost races are acceptable once each one costs a CI run?** One change out of ten needed eight attempts here.

To do when the spike ends, on GitHub: delete the app itself. If the app is kept, then before it is installed anywhere else, delete the federation policy that trusts the scratch repository, generate a new key and delete every older one. If the queue will be keyless, destroy the new key's file and delete the environment secret too. The steps are under [setup](#setup). On Azure DevOps: follow the list under [setup there](#azure-devops-setup), which also says what to do if the app registration is kept. To do before a real app is set up: find the minimum permissions by running the steps that were [not run](#minimum-permissions), and grant no more than that.

## How to reproduce

For Azure DevOps, see [the end of this section](#reproducing-the-azure-devops-half). For GitHub, the [setup](#setup) table gives the order of the configuration changes. The parts are:

| Part | Value in the spike |
|---|---|
| App | `eulerline-queue-spike`, installed on the scratch repository. For its permissions, see [above](#minimum-permissions). |
| Ruleset | `protect-main`, active, on the default branch. Rules: deletion, non-fast-forward and, from experiment 4 on, update. Bypass list: the app, mode `always`, except for the two count runs below. |
| Second ruleset, for one run | `spike-no-bypass`, active, on `refs/heads/never-exists`, rule: deletion, empty bypass list |
| Classic branch protection, from 21:50 | On `main`. `enforce_admins` true; push restricted to the app, no users and no teams; `allow_force_pushes` and `allow_deletions` false; no required pull request and no required status check. |
| Environment | `queue`, deployment branches limited to the exact name `main`, administrator bypass on |
| Repository variables | `QUEUE_APP_ID`, the app's id. For the keyless probe, `QUEUE_APP_CLIENT_ID`, the app's client ID, which is not a secret. |
| Workload federation policy | On the app, created by the operator in the app's settings. Asked for: the scratch repository, `.github/workflows/keyless-probe.yml`, branch main, events push and dispatch. The fields were not read by the experimenter. |
| Repository-level secret | `QUEUE_APP_PRIVATE_KEY`, the app's first key. **The secret was deleted before the `read-protection` runs.** The operator reported the key itself as deleted on 2027-01-01, after that day's `read-protection` runs; when it was deleted is not recorded. |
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
| `keyless-probe.yml` | 1, without a stored key | push, pull request, dispatch | no, it uses no secret. Its token is not narrowed. |
| `queue-run.yml` | 4, 6 and the app's landings in 5, the minimal queue | dispatch | yes |
| `protect-probe.yml` | 5, the job token pushes to main | dispatch | no |

The workflows that read the deleted secret no longer get a key. What to do depends on the workflow:

- **`probe-secret.yml`** needs a repository-level secret named `QUEUE_APP_PRIVATE_KEY` again. Any dummy value will do, because the probe tests only whether the secret is non-empty. Remove it afterwards.
- **The other three** must be changed to use the environment and its secret. With no repository-level copy of the key, `queue-run.yml` would then be the first queue run on the environment route of experiment 1.

The edited probes are on the branches `attack/edit-pipeline` and `attack/env`. The branch `attack/keyless` holds `keyless-probe.yml` with one comment line added.

- **Experiment 1, without a stored key:** create the policy and the variable. The job needs `id-token: write`, and the token action needs `client-id` and no `private-key`; documented only: its `app-id` input does not work without a key. Push the workflow to main and start it there. Then push `attack/keyless`, start the workflow on that branch, and open a pull request from it. Read the result in the step log, because a refused run looks green.
- **Experiment 3, classic protection:** start `read-protection.yml` on main. Then switch the ruleset off, push an empty commit to main as an administrator who is not in the push list, and switch the ruleset on again.
- **Experiment 3, counting the hidden entries:** add the maintain role to the bypass list beside the app, with mode `pull_request`, and create `spike-no-bypass`. Start `read-protection.yml` on main. Delete `spike-no-bypass`, make the maintain role the only entry, with mode `always`, and start it again. Then put the app back as the only entry.
- **Experiment 4:** start `queue-run.yml` ten times at once with ten new values of `change`, with `group` set to `none` and then to `serial`.
- **Experiment 6:** start it with `hold` set to true, cancel it after it prints "holding before landing", then start it twice more with the same `change`.
- **Experiment 7:** compare the creation time of each run with the start time of its first job.

The landing step of the prototype is one push of the candidate's commit id. If it is refused, the loop starts again from a fresh main:

```sh
git push -q origin "$sha:refs/heads/main"
```

### Reproducing the Azure DevOps half

The pipeline is in the private scratch project, so it is described here and not linked.

1. Create an app registration without a client secret. Add its service principal to the organization, as a Contributor of one scratch project. From the operator: the user search did not find it, and adding it through the Service Principal Entitlements API, by the object id shown under Enterprise applications, worked.
2. Create a service connection of the type Azure Resource Manager with workload identity federation. Leave "Grant access permission to all pipelines" off. From the operator: verifying it failed until the service principal had a role in Azure; Reader on one empty resource group was enough. Also from the operator: the first run asks a person to permit the pipeline; permit only this one.
3. Add a pipeline that runs on every branch. An `AzureCLI@2` task that names the connection asks for a token for Azure DevOps, prints whether it got one, and prints the name that `_apis/connectionData` returns for it. Never print the token.
4. **Experiment 1:** run it on main, then push a branch that adds a line to the pipeline. Add a branch control check to the connection that allows only `refs/heads/main`, and run both again.
5. **Experiment 2:** in a manual run on main, push one new branch with the queue's token and one with the built-in job token. Limit this step to manual runs on main, so that a candidate's run does not push again.
6. **Experiment 3:** add a minimum-reviewers policy to main. With the queue's token, make the requests below and resolve each holder to a name and its members. Then try to disable the policy, to give the queue the permission to edit policies, and to push an empty commit to main. Do this once without the bypass and once with "Bypass policies when pushing" set for the queue alone. In the second state, also push to main from another account that may contribute. For the pull request route, try to complete one with only your own approval, before and after the policy allows that.

These requests ran on the host `dev.azure.com`, under the organization's path and with `api-version=7.1`. `{project}` and `{repository}` stand for their ids:

```text
GET {project}/_apis/policy/configurations
GET _apis/securitynamespaces/{id of the Git Repositories namespace}
GET _apis/accesscontrollists/{same id}?token=repoV2/{project}/{repository}/refs/heads/6d00610069006e00&includeExtendedInfo=true
GET _apis/accesscontrollists/{same id}?token=repoV2/{project}/{repository}&includeExtendedInfo=true
```

The second request names the permission bits. `PolicyExempt` is "Bypass policies when pushing". The others that matter here are `PullRequestBypassPolicy`, `PullRequestBypassReviewer`, `EditPolicies`, `ManagePermissions` and `ForcePush`. In the third, `6d00610069006e00` is `main` in hex, with two bytes for each character. The fourth request reads the list of the repository as a whole.

A further request turns each holder's descriptor into a name and, for a group, its members. This is the read that showed by name which group held the bypass. This form ran in builds 1811 and 1813 and got 200, also with `api-version=7.1`. It goes to another host than the requests above:

```text
GET https://vssps.dev.azure.com/{organization}/_apis/identities?descriptors={descriptor from the list, URL-encoded}&queryMembership=Direct
```

The name is in `providerDisplayName`, or else in `customDisplayName`; `isContainer` and `members` are the other fields used. The pipeline repeats the request for each member, to a depth of 3, so a member nested deeper would not be resolved. That part was not exercised: the holder was a group without members in build 1811 and the service principal itself in build 1813.
