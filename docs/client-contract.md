# Client contract

How a person, a script or an agent harness drives the queue without knowing how it works inside. Each of these is called the **client** here.

This document follows the conventions in [eulerline/design](https://github.com/eulerline/design) (`conventions.md`). The words **platform**, **change**, **queued**, **run**, **candidate**, **landing**, **eject** and **stop** are used as defined in the [invariants](invariants.md#terms). **Main** is the default branch of the repository, as the platform reports it.

There is no program yet, so nothing here is enforced by code. What CI checks today is that the [schemas](#documents-and-schemas) are valid and that their examples match them. Everything in this document is decided, except what is listed under [open points](#open-points).

## Overview

A client puts a label on a change request. The queue sees the label, builds a candidate, waits for CI, and moves main to the candidate or ejects the change. The client then reads what happened.

| Command | The question it answers | Needs |
|---|---|---|
| [`enqueue`](#enqueue) | Is the change queued now? | The right to label the change request |
| [`dequeue`](#dequeue) | Is the change out of the queue without having landed? | The right to label the change request |
| [`status`](#status) | Where does each change stand? | The right to read |
| [`run`](#run) | What became of the changes that this step decided? | The queue's identity |

The first three act as whoever calls them. Only `run` lands or ejects a change.

```sh
eulerline enqueue --change 42 --metadata '{"request":"a1b2"}'
eulerline status --change 42
```

## What admits a change

**A label on the change request admits the change. Nothing else does.**

- The platform's record of the label is the only source of what is queued. Every run reads it from the platform (`INV-3`), and the stored state never stands in for it.
- `enqueue` sets the label and `dequeue` removes it. Setting or removing the label by hand is the same act, so no client needs the program to enqueue a change.
- A comment is not a trigger. No text in a comment, a title, a description or a commit message admits a change, takes it out or changes how it is handled.
- Who may set the label is up to the platform. Eulerline does not check who set it.
- The label admits the change and not one commit. If its head moves, the change is still queued, at the new head. What was tested for the old head does not land (`INV-3`), and the outcome record says which head was judged.
- When a change is ejected, the run removes the label. Setting it again queues the change again.

The label's name is [configuration](#configuration).

## Required reviews

Eulerline has no review policy of its own. It does not ask for a review, count approvals or record one. It does not land a change while the platform reports a required review as missing.

| What the platform reports | What happens |
|---|---|
| No review is required, or the required review is there | The review does not hold the change back. |
| A required review is missing | The change waits. It stays queued, it is not ejected and it has no outcome. `status` shows it as `queued`, with `waiting_on` set to `required-review`. |
| Anything else, or no readable answer | Indeterminate. The run stops, and the change does not land (`INV-5`). |

- **Missing** means that the platform requires a review and says that the requirement is not met, whatever the cause: nobody has reviewed yet, or a reviewer asked for changes. A review that someone requested but that the platform does not require holds nothing back.
- The run that lands a change reads the review state itself. The last answer before the push counts, as for the CI result (`INV-3`).
- A change that waits for a review does not hold up the changes behind it.

## Command line

```text
eulerline <command> [flags]
```

Flags are long and in kebab case, and there are no positional arguments besides the command. The program works on the repository whose clone it is called in.

| Flag | Commands | Meaning |
|---|---|---|
| `--change <id>` | `enqueue`, `dequeue`: required. `status`: optional | The platform's id of the change request, such as its number |
| `--metadata <json>` | `enqueue`: optional | [Client metadata](#client-metadata). The default is `{}` |
| `--remote <name>` | All: optional | The git remote that leads to the repository on the platform. The default is `origin` |
| `--help` | All | Prints help for people and exits 0 |
| `--version` | The program and all commands | Prints the version on one line and exits 0 |

An unknown command or flag, a flag given twice, a missing required flag and a value that is not allowed are usage errors. No flag takes a credential, because other processes can see a command line. No command asks a question on the terminal.

## Exit codes

| Code | Meaning | Standard output |
|---|---|---|
| 0 | The answer is positive | One JSON document |
| 3 | The answer is negative | One JSON document |
| 64 | Usage error: the command line or the configuration is wrong | Empty |
| 65 | Indeterminate: the command could not tell | One JSON document |
| 75 | Temporary: nothing was wrong and nothing was decided, try again later | Empty |

No command uses any other code for a result. A client treats any other code as an internal error, and that as indeterminate.

Which command returns which code:

| Command | 0 | 3 | 64 | 65 | 75 |
|---|---|---|---|---|---|
| `enqueue` | `queued` | `refused` | Yes | `stopped` | Never |
| `dequeue` | `dequeued` | `already-landed` | Yes | `stopped` | Never |
| `status` | `reported` | Never | Yes | `stopped` | Never |
| `run` | `landed` | `ejected` | Yes | `stopped` | Yes |

- **0 from `status` does not mean that a change landed.** It means that the state could be read. The state is in the document.
- `--help` and `--version` exit 0 and print text, not a document. A client that wants an answer does not pass them.
- A client reads standard output only after 0, 3 or 65. If it finds no readable document there, it treats the answer as indeterminate.
- A command that could not write its whole document exits 65, even if it landed or ejected a change. `status` then shows what happened.
- What went wrong goes to standard error, as text for people. This also holds for 64 and 75.

## Commands

Each result below has a kind: positive, negative or indeterminate. The result `stopped` is the indeterminate one in every command. It means that an answer the command needed could not be read, as `INV-5` defines it. That includes an outage, a refused permission and an unknown value. A change request that the platform says does not exist is `stopped` too, since a platform may give that answer when the caller is not allowed to see it.

### `enqueue`

Queues a change. It judges whether the change is queued when the command ends.

Flags: `--change` (required), `--metadata`, `--remote`.

It first reads the change and main. If the change can be queued, it hands over the metadata and then sets the label, in that order. It answers `queued` only after the platform has shown the label on the change.

| Result | Kind | Exit code | When |
|---|---|---|---|
| `queued` | Positive | 0 | The change is queued. This is also the answer if it was queued before. |
| `refused` | Negative | 3 | The change cannot be queued. Nothing was written. |
| `stopped` | Indeterminate | 65 | It is not known whether the change is queued. |

`data.refusal` says why a change was refused. The set is closed:

| Value | Meaning |
|---|---|
| `closed` | The change request is closed on the platform, and main does not contain the change. |
| `already-landed` | Main already contains the change. |
| `wrong-target` | The change request does not target main. |

A missing review, a failed CI run or a conflict is no reason to refuse. Calling `enqueue` again is safe, and it is what a client does after `stopped`. The latest call that answered `queued` decides the metadata, so a call without `--metadata` empties it.

Output: [`enqueue.v1.schema.json`](schemas/enqueue.v1.schema.json). Examples: [queued](schemas/examples/enqueue.v1/queued.json), [refused](schemas/examples/enqueue.v1/refused.json), [stopped](schemas/examples/enqueue.v1/stopped.json).

### `dequeue`

Takes a change out of the queue. It judges whether the change is out without having landed.

Flags: `--change` (required), `--remote`.

It removes the label, and then reads the change and main. A change that was taken out has no outcome: it was neither landed nor ejected.

| Result | Kind | Exit code | When |
|---|---|---|---|
| `dequeued` | Positive | 0 | The label is not on the change, and main does not contain the change. This is also the answer if it was not queued before. |
| `already-landed` | Negative | 3 | Main contains the change. |
| `stopped` | Indeterminate | 65 | It is not known whether the change is out of the queue. |

`dequeued` is true at the moment of the answer. A run that read the label just before it was removed may still land the change; `INV-3` names this limit. A client that has to be sure reads `status` again once no run is in progress.

Output: [`dequeue.v1.schema.json`](schemas/dequeue.v1.schema.json). Examples: [dequeued](schemas/examples/dequeue.v1/dequeued.json), [already landed](schemas/examples/dequeue.v1/already-landed.json), [stopped](schemas/examples/dequeue.v1/stopped.json).

### `status`

Shows where changes stand. With `--change` it shows that one change, queued or not. Without it, it shows every queued change. It writes nothing.

Flags: `--change`, `--remote`.

It judges only whether the state could be read. What became of a change is in the document and never in the exit code.

| Result | Kind | Exit code | When |
|---|---|---|---|
| `reported` | Positive | 0 | The state of every change asked about was read. |
| `stopped` | Indeterminate | 65 | At least one state, or the list of queued changes, could not be read. |

`data.changes` has one entry for each change, with a `state`:

| State | Meaning | `waiting_on` | `outcome` |
|---|---|---|---|
| `queued` | It is queued and has no outcome yet. | Set | Null |
| `landed` | Main contains it. | Null | The [outcome record](#outcome-records) |
| `ejected` | It was ejected, and it has not been queued since. | Null | The outcome record |
| `not-queued` | It is not queued, main does not contain it, and there is no record that it was ejected. | Null | Null |
| `unknown` | Its state could not be read. Only in a `stopped` document. | Null | Null |

`waiting_on` says what a queued change waits for. The set is closed:

| Value | Meaning |
|---|---|
| `required-review` | The platform reports a required review as missing. This value is used whenever it applies, also if the change waits for something else too. |
| `ci` | A candidate with this change has been built and has not landed. |
| `turn` | Neither of these: the change waits for its turn. |

- After `stopped`, the list may be incomplete. That a change is not in it says nothing.
- The order of the list has no meaning.
- Why a change was ejected is safe to lose, see [stored state](invariants.md#stored-state). If that record is lost, the change shows as `not-queued`. It is never shown as landed because of that.

Output: [`status.v1.schema.json`](schemas/status.v1.schema.json). Examples: [a queue](schemas/examples/status.v1/queue.json), [an empty queue](schemas/examples/status.v1/empty-queue.json), [waiting for a review](schemas/examples/status.v1/waiting-for-review.json), [landed](schemas/examples/status.v1/landed.json), [ejected](schemas/examples/status.v1/ejected.json), [not queued](schemas/examples/status.v1/not-queued.json), [stopped](schemas/examples/status.v1/stopped.json).

### `run`

Takes one step of the queue and exits. A step is, for example, building a candidate and sending it to CI, landing a candidate that passed, or ejecting a change. `run` is called by a CI job or a timer, or from a terminal.

Flags: `--remote`. No flag names a change: the queue decides which one is next.

It judges the changes that this step decided.

| Result | Kind | Exit code | When |
|---|---|---|---|
| `landed` | Positive | 0 | At least one change landed, and none was ejected. |
| `ejected` | Negative | 3 | At least one change was ejected. |
| `stopped` | Indeterminate | 65 | The run stopped. This includes a run that cannot confirm who may write to main (`INV-2`). |

`data.outcomes` has one [outcome record](#outcome-records) for each change that the run decided. If a run decides several changes, its own result is the worst one: `stopped` is worse than `ejected`, and `ejected` is worse than `landed`. So the list can hold a landed change in every one of the three, and a client reads the list and not only the exit code.

**Exit code 75.** A run that decided no change, and did not have to stop, exits 75 and prints no document. That is the case when:

- nothing is queued;
- it built a candidate, or the candidate is still being tested;
- every queued change waits for a required review;
- another run holds the turn, or landed first (`INV-5`);
- it put a change back to wait.

"Requeued" is not an outcome. A change that is put back to wait has no outcome yet, and `status` shows it as `queued`.

For the job that calls `run`: 0, 3 and 75 mean that the queue works. 64, 65 and any other code mean that somebody may have to look.

Output: [`run.v1.schema.json`](schemas/run.v1.schema.json). Examples: [landed](schemas/examples/run.v1/landed.json), [ejected](schemas/examples/run.v1/ejected.json), [stopped](schemas/examples/run.v1/stopped.json), [stopped after a landing](schemas/examples/run.v1/stopped-after-landing.json).

## Outcome records

A change has one of two outcomes: **landed** (positive) or **ejected** (negative). The record of it is a document of its own, with the same envelope as the others. It appears inside the output of `run` and `status`, and it can be passed on alone.

| Field | Landed | Ejected |
|---|---|---|
| `data.change` | The platform's id of the change request | The same |
| `data.eject_reason` | Null | One of the values below |
| `data.head` | The head of the change that landed | The head of the change that was judged |
| `data.base` | The tip of main that the candidate was built on | The same, or null if none was tried |
| `data.candidate` | The commit that CI passed and that main was moved to (`INV-1`) | The candidate, or null if none was built |
| `metadata` | What the client passed at `enqueue` | The same |

All commits are full hashes. `reason` in the envelope is a sentence for people, and a program reads `data.eject_reason` instead. The set of eject reasons is closed:

| Value | Meaning | `base` | `candidate` |
|---|---|---|---|
| `ci-failed` | CI finished for the candidate, and the platform reports a result that the program recognises and that is not a pass. | Set | Set |
| `conflict` | No candidate could be built, because the change conflicts with main. | Set | Null |
| `closed` | The change request was closed on the platform without having landed. | May be null | May be null |
| `wrong-target` | The change request does not target main. | May be null | May be null |

An outage, or a CI result that is missing or cannot be read, is none of these, so in v1 it ejects nothing (`INV-5`).

More than one run may print the same record, or none, if a run ended before it could print. A client that must not miss an outcome reads `status` and does not rely on having seen the output of a run. Two copies of a record can differ in `version` and in the sentence in `reason`.

Output: [`outcome.v1.schema.json`](schemas/outcome.v1.schema.json). Examples: [landed](schemas/examples/outcome.v1/landed.json), [CI failed](schemas/examples/outcome.v1/ejected-ci-failed.json), [conflict](schemas/examples/outcome.v1/ejected-conflict.json), [closed](schemas/examples/outcome.v1/ejected-closed.json), [wrong target](schemas/examples/outcome.v1/ejected-wrong-target.json).

## Client metadata

A client can pass a JSON object at `enqueue`, to recognise the change later. It comes back in the answer of `enqueue` and in the outcome record.

- **The queue never looks inside it and never acts on it** (`INV-3`). It checks that the value is one JSON object and that it is not too large, and nothing else.
- **The limit is 4096 bytes**, counted in UTF-8 on the value as it was passed. A larger value is a usage error. It is never cut short.
- **Unchanged** means that the order of the members, the spelling of numbers and the escapes in strings are kept. Only white space between the parts may differ.
- A change that was queued by setting the label by hand has the metadata `{}`. Whether that can hold after an earlier `enqueue` of the same change is part of the open point below.
- It is not secret, and it is no proof of anything. Whoever can read the change request may be able to read it, and others may be able to change it. A client puts no credential and no personal data in it.

Where it is kept is an [open point](#1-where-client-metadata-is-kept).

## Configuration

The file is `.eulerline/eulerline.json`, a JSON object. It is read from the tip of main on the platform, which is the protected base branch, never from the working tree and never from the change.

| Setting | Default | Meaning |
|---|---|---|
| `label` | `eulerline-queue` | The name of the label that admits a change. 1 to 50 characters: letters `a` to `z` in either case, digits, space and `- _ . : /`, with a letter or digit first and last |

- If main has no such file, the defaults apply. The platform has to answer that there is none: a file that cannot be fetched is indeterminate (65).
- A file that is not a JSON object, a setting that the program does not know, a setting given twice and a value that is not allowed are usage errors (64).
- The default is a name that a repository is unlikely to use for something else already. Changing the setting changes what is queued at once: a change that has only the old label is not queued any more.

## Documents and schemas

Every document has the envelope that the conventions define: `schema`, `tool`, `version`, `kind`, `result`, `reason`, `data` and `metadata`. `tool` is always `eulerline`. `metadata` is what the caller passed to the command, so it is empty in the answers of `dequeue`, `status` and `run`.

| `schema` | Printed by | File |
|---|---|---|
| `eulerline/eulerline/enqueue/v1` | `enqueue`, after 0, 3 and 65 | [`enqueue.v1.schema.json`](schemas/enqueue.v1.schema.json) |
| `eulerline/eulerline/dequeue/v1` | `dequeue`, after 0, 3 and 65 | [`dequeue.v1.schema.json`](schemas/dequeue.v1.schema.json) |
| `eulerline/eulerline/status/v1` | `status`, after 0 and 65 | [`status.v1.schema.json`](schemas/status.v1.schema.json) |
| `eulerline/eulerline/run/v1` | `run`, after 0, 3 and 65 | [`run.v1.schema.json`](schemas/run.v1.schema.json) |
| `eulerline/eulerline/outcome/v1` | Inside the output of `run` and `status` | [`outcome.v1.schema.json`](schemas/outcome.v1.schema.json) |

The files are JSON Schema, draft 2020-12. Each schema has examples in `docs/schemas/examples/`, in a directory with its name.

**What may change within v1.** A new field may be added, so a reader ignores a field that it does not know. Nothing else may change: the conventions say that adding a field does not break a reader, and they say that of nothing else.

**The sets are closed.** This holds for the kinds, results, states, refusals, eject reasons and values of `waiting_on`. Adding a value means a new schema version, because a reader that checks a document against v1 would refuse it.

**What a reader does with a value it does not know.** It treats the answer as indeterminate. It never takes the value for the one that looks closest, and never for a landing. The same holds for a `schema` that it does not know. There is one exception: an `eject_reason` that it does not know, in a record whose `result` is `ejected`, still means that the change did not land. Only the reason is unknown.

## Open points

These are not decided. Where there is a proposal, nothing else in this document depends on it being accepted.

### 1. Where client metadata is kept

The label can be the only source of what is queued. It cannot carry metadata, so the metadata has to be kept somewhere else between `enqueue` and the outcome. The state branch does not fit: it is a cache that may be lost (`INV-4`), while the metadata cannot be rebuilt, and a client would need the right to write to it.

**Proposal.** `enqueue` writes it on the change request itself, as one record that a later `enqueue` replaces. This is no second source of what is queued: a record without the label queues nothing, and no run decides anything from what it holds. Still to settle:

- in what form, for example a comment that the program recognises. That would still be no trigger;
- what happens when somebody else edits or deletes the record, and what a run does when it cannot read it;
- how a record left by an earlier `enqueue` is told apart when the label is set by hand later. Until then, a run could return the old metadata instead of `{}`.

If it is kept on the state branch after all, it needs a row in the table of [stored items](invariants.md#stored-state).

### 2. Where the record of an ejected change is kept

That a change landed can be read back from git. Why a change was ejected cannot. The invariants count it as history on the state branch, which is safe to lose. **Proposal:** keep it there, and also write it on the change request as feedback for people.

### 3. What `enqueue` and `dequeue` confirm before they write

Each run has to confirm the rule on main before its first write (`INV-2`). The invariants define a run as one execution of the program that takes the next step. This contract reads that as an execution of `run`. `enqueue` and `dequeue` write too, but only the label and the metadata, with the caller's own rights, and the caller may not be allowed to read the rule. **Proposal:** say so in the invariants.

### 4. A change that blocks the queue

If something about one change stays unreadable, such as its review state, this contract lets the run stop. `INV-5` would also allow ejecting that change, and the invariants leave the choice open. Until it is made, such a change can hold up the queue until somebody removes its label. **Proposal:** decide it with the adapter contract. Ejecting would need a new eject reason.

### 5. A change that CI never answers for, or that is tried again and again

There is no time limit and no limit on retries here, so there is no eject reason for either. Retry tiers are still an undecided behaviour in the [design notes](design-notes.md#a-ready-made-test-plan).

### 6. A change request marked as a draft

Nothing here says what happens to one. **Proposal:** it waits, as for a missing review. That would need a new value of `waiting_on`.

### 7. How a rebased change is shown as landed

Main contains the head of a change that was merged, but not the head of one that was rebased. This is question 4 in the [design notes](design-notes.md#open-questions). Until it is answered, this contract covers merged changes only.

### 8. What is left to the adapter contract

Which answers of each platform count as a pass, as a missing required review and as unreadable, and how a command is given its credential.
