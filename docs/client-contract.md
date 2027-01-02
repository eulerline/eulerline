# Client contract

How a person, a script or an agent harness drives the queue without knowing how it works inside. Each of these is called the **client** here.

This document follows the conventions in [eulerline/design](https://github.com/eulerline/design) (`conventions.md`). The words **platform**, **change**, **queued**, **run**, **candidate**, **landing**, **eject** and **stop** are used as defined in the [invariants](invariants.md#terms). **Main** is the default branch of the repository, as the platform reports it.

There is no program yet, so nothing here is enforced by code. What CI checks today is that the [schemas](#documents-and-schemas) are valid and that their examples match them. Not everything here has the same standing: [what is decided, and by whom](#what-is-decided-and-by-whom) tells decisions from this contract's own choices, and the [open points](#open-points) are neither.

## Overview

A client puts a label on a change request. The queue sees the label, builds a candidate, waits for CI, and moves main to the candidate or ejects the change. The client then reads what happened.

| Command | The question it answers | Needs |
|---|---|---|
| [`enqueue`](#enqueue) | Is the change queued now? | The right to label the change request |
| [`dequeue`](#dequeue) | Is the change out of the queue without having landed? | The right to label the change request |
| [`status`](#status) | Where does each change stand? | The right to read |
| [`run`](#run) | What became of the changes that this step decided? | The queue's identity |

The first three act as whoever calls them. Only `run` lands or ejects a change.

`enqueue` and `dequeue`, as described here, conflict with clause 3 of `INV-2` as it is written today. The proposed change to that clause does not cover these two commands as it is worded now, so accepting it would not end the conflict, see [open point 3](#3-what-enqueue-and-dequeue-confirm-before-they-write).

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
- When a change is ejected, the run removes the label. Setting it again queues the change again.

The label's name is [configuration](#configuration).

### The label admits one head

**The label admits the head it was set on, and no other.** If the head moves afterwards, the next run that sees it ejects the change, with the reason `head-moved`. Any move counts, also one back to an earlier commit, with the one exception below. What was tested for the old head does not land (`INV-3`). For a move before the candidate is built, this rule rests on this contract alone, see [open point 12](#12-no-invariant-covers-a-head-that-moved-before-the-candidate-was-built).

- **The exception is a move onto a commit that main already contains**, before the admitted head has landed. Main then [contains the change](#when-main-contains-a-change), so there is nothing to land and nothing to eject (`INV-5`, clause 4). The run that sees it removes the label and gives no record, and `status` shows `landed` with `outcome` set to null. The admitted head did not land, and nothing claims that it did.
- To queue the change at its new head, somebody has to label it again: with `enqueue`, or by removing the label and setting it. Until a run has ejected the change, `status` still shows it as `queued`.
- Whether the head has moved since the label was set is read from the platform's own record, like the label itself. If that cannot be read, the change does not land (`INV-5`). Which record that is on each platform is [open point 9](#9-how-the-program-knows-which-head-a-label-was-set-on).
- A label admits the head that the platform has at the moment it is set, by hand or by `enqueue`. That can be newer than the commit that somebody looked at. What `enqueue` does about it is described [there](#enqueue).

### When main contains a change

Main **contains** a change when one of these holds:

- the head that the platform reports for the change now is reachable from main;
- git or the platform links the change to a candidate that the queue landed with an earlier head of it, and that earlier head is reachable from main. A link that names a head that main does not hold shows nothing.

If the first does not hold and the link cannot be read, it is not known whether main contains the change. `status` then shows it as `unknown`, and the other commands answer `stopped`.

The second one matters where a change request stays open after its landing and somebody pushes to it. The push does not undo the landing: the change is not queued, whatever label it has, and `enqueue` refuses it as `already-landed`. The new commits need a change request of their own.

That main contains a change does not say that the queue put it there, or that CI passed. Somebody may have merged it before the repository used Eulerline, or past the queue, or its commits may have arrived inside another change. Only an [outcome record](#outcome-records) says that the queue landed it.

## Required reviews

Eulerline has no review policy of its own. It does not ask for a review, count approvals or record one. It does not land a change while the platform reports a required review as missing.

| What the platform reports | What happens |
|---|---|
| No review is required, or the required review is there | The review does not hold the change back. |
| A required review is missing | The change waits. It stays queued, it is not ejected for that and it has no outcome. `status` shows it as `queued`, with `waiting_on` set to `required-review`. |
| Anything else, or no readable answer | Indeterminate. The change does not land (`INV-5`). In v1 the run stops; whether it should eject the change instead is [open point 4](#4-a-change-that-blocks-the-queue). |

- **Missing** means that the platform requires a review and says that the requirement is not met, whatever the cause: nobody has reviewed yet, or a reviewer asked for changes. A review that someone requested but that the platform does not require holds nothing back.
- That no review is required has to be the platform's answer. An empty answer that the platform also gives to a caller who may not see the rule is not readable.
- The run that lands a change reads the review state itself. The last answer before the push counts, as for the CI result (`INV-3`).
- A change that waits for a review does not hold up the changes behind it.

## Command line

```text
eulerline <command> [flags]
```

Flags are long and in kebab case, and there are no positional arguments besides the command. The program works on the repository whose clone it is called in.

| Flag | Commands | Meaning |
|---|---|---|
| `--change <id>` | `enqueue`, `dequeue`: required. `status`: optional | The platform's id of the change request, such as its number. 1 to 64 characters: letters `a` to `z` in either case, digits, `-` and `_`, with a letter or digit first |
| `--metadata <json>` | `enqueue`: optional | [Client metadata](#client-metadata). The default is `{}` |
| `--remote <name>` | All: optional | The name of a git remote that is configured in the clone and leads to the repository on the platform. The default is `origin` |
| `--help` | All | Prints help for people and exits 0 |
| `--version` | The program and all commands | Prints the version on one line and exits 0 |

`--remote` takes one of the names that git lists for the clone, and not one that starts with `-`. A URL, a path or a name that is not configured is not allowed, and git never gets such a value.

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

### What is safe to print into a CI log

`run` is called by CI jobs, and some CI systems carry out commands that they find in a job's log, such as `##vso[...]` anywhere in a line or `::error::` at its start. Metadata, a file name or a message from the platform can hold such text, so every command neutralises it:

- **In a document**, every `#` and every control character inside a string is written as an escape: `#` as `\u0023`. This holds for every string, including `reason`, the metadata and the names of its members. A document therefore has no `#` in it at all, and no line of it starts with `::`. A JSON reader gets the same strings as before.
- **On standard error**, text that is not the program's own, such as an id, a name, or a message from git or the platform, appears only as a JSON string, in quotes and with the same escapes, after words of the program's own. The program's own text has no `#` in it, and no line of it starts with `::`.

A client that takes a string out of a document and prints it in a CI job has to do the same itself.

**A tool that reformats a document undoes the escapes.** One that reads JSON and writes it again, such as `jq`, turns `\u0023` back into `#`. So a job prints a document to its log only as the command wrote it, and never a reformatted one.

## Commands

Each result below has a kind: positive, negative or indeterminate. The result `stopped` is the indeterminate one in every command. It means that an answer the command needed could not be read, as `INV-5` defines it. That includes an outage, a refused permission and an unknown value. For `enqueue` it also covers a head that moved while the command worked, even if every answer could be read. So a client does not treat `stopped` from `enqueue` as a plain outage and simply try again: the new call admits the head that is present then, see [`enqueue`](#enqueue).

An answer that something is not there is not readable either, if the platform would say the same to a caller who may not see it. So a change request that the platform says does not exist is `stopped`, and so is a label that the caller may not see.

### `enqueue`

Queues a change at its present head. It judges whether the change is queued at that head when the command ends.

Flags: `--change` (required), `--metadata`, `--remote`.

It first reads the change and main. If the change can be queued, it hands over the metadata and then sets the label, in that order. If the label is there already, but the head has moved since it was set, `enqueue` removes the label and sets it again, which admits the present head.

It answers `queued` only after the platform has shown three things: the metadata as it was passed, the label on the change, and that the label was set on the head in `data.head`. A client that looked at one particular commit compares `data.head` with it after `queued`, and calls `dequeue` if they differ.

**If the head moves while the command works**, the label may have been set on the new head, and then it admits that head. So if `enqueue` finds, after setting the label, that the head is not the one it read before, it removes the label again and answers `stopped`. If it cannot confirm that the label is gone, `reason` says that the label may still be set.

**After `stopped`, the change may be queued at a head that nobody looked at.** The command may have ended before it could look at the head again, or before it could remove the label. A client does not leave it there. It calls `dequeue`, or it calls `enqueue` again and compares `data.head` with the commit it looked at.

| Result | Kind | Exit code | When |
|---|---|---|---|
| `queued` | Positive | 0 | The change is queued at `data.head`. This is also the answer if it was queued at that head before. |
| `refused` | Negative | 3 | The change cannot be queued. Nothing was written. |
| `stopped` | Indeterminate | 65 | It is not known whether the change is queued at its present head, or the head moved while the command worked. The metadata may have been written, and the label set or removed. |

`data.refusal` says why a change was refused. The set is closed:

| Value | Meaning |
|---|---|
| `closed` | The change request is closed on the platform, and main does not contain the change. |
| `already-landed` | Main already [contains the change](#when-main-contains-a-change), whether or not the queue landed it. |
| `wrong-target` | The change request does not target main. |

A missing review, a failed CI run or a conflict is no reason to refuse.

Calling `enqueue` again never queues a change twice. But **each call admits the head that is present at that moment**, also one that was pushed since the last call. So a client that repeats a call compares `data.head` every time, and not only the first.

The latest call that wrote the metadata decides it, whatever that call answered, and a call without `--metadata` empties it. So after `stopped`, the metadata may be that of this call or that of an earlier one. Calling again settles it: `queued` means that the metadata of that call is in place.

Output: [`enqueue.v1.schema.json`](schemas/enqueue.v1.schema.json). Examples: [queued](schemas/examples/enqueue.v1/queued.json), [refused](schemas/examples/enqueue.v1/refused.json), [stopped](schemas/examples/enqueue.v1/stopped.json).

### `dequeue`

Takes a change out of the queue. It judges whether the change is out without having landed.

Flags: `--change` (required), `--remote`.

It removes the label, and then reads the change and main. Taking a change out gives it no outcome. If it was ejected at an earlier time, `status` goes on showing that.

| Result | Kind | Exit code | When |
|---|---|---|---|
| `dequeued` | Positive | 0 | The label is not on the change, and main does not contain the change. This is also the answer if it was not queued before. |
| `already-landed` | Negative | 3 | Main [contains the change](#when-main-contains-a-change), whether or not the queue landed it. This is also the answer if the queue landed it and its head has moved since. |
| `stopped` | Indeterminate | 65 | It is not known whether the change is out of the queue. |

`dequeued` is true at the moment of the answer. A run that read the label just before it was removed may still land the change; `INV-3` names this limit.

No command shows whether a run is in progress. A client that has to be sure looks at the platform's CI for the jobs that call `run`, waits until every one that had started before the answer has ended, and then reads `status`. A run started from a terminal cannot be seen there, so where people do that, this gives no certainty. A late landing is not hidden: from then on, `status` shows the change as `landed`.

Output: [`dequeue.v1.schema.json`](schemas/dequeue.v1.schema.json). Examples: [dequeued](schemas/examples/dequeue.v1/dequeued.json), [already landed](schemas/examples/dequeue.v1/already-landed.json), [stopped](schemas/examples/dequeue.v1/stopped.json).

### `status`

Shows where changes stand. With `--change` it shows that one change, queued or not. Without it, it shows every queued change. It writes nothing.

Flags: `--change`, `--remote`.

It judges only whether the state could be read. What became of a change is in the document and never in the exit code.

| Result | Kind | Exit code | When |
|---|---|---|---|
| `reported` | Positive | 0 | The state of every change asked about was read. |
| `stopped` | Indeterminate | 65 | At least one state, or the list of queued changes, could not be read. |

`data.changes` has one entry for each change, with a `state`. The first row that applies gives the state, so every change has exactly one:

| State | Meaning | `waiting_on` | `outcome` |
|---|---|---|---|
| `unknown` | Something that this entry needs could not be read: its state, what it waits for, or what links it to its candidate. Only in a `stopped` document. | Null | Null |
| `landed` | Main [contains it](#when-main-contains-a-change). | Null | The [outcome record](#outcome-records), or null if the answers were read and show no link to a candidate |
| `queued` | The label is on it. | Set | Null |
| `ejected` | There is a record that it was ejected. | Null | The latest such record |
| `not-queued` | None of these. | Null | Null |

- **`landed` says where the change is, and the outcome record says how it got there.** With `outcome` set to null, main contains the change, and nothing is claimed about CI or about the queue. A client that needs to know that CI passed reads the record and not the state. A client that waits for an outcome stops waiting at `landed`, also when `outcome` is null. In that case the head that was queued may not be in main, so a client that cares checks in git whether main contains the `data.head` that it got from `enqueue`.
- `ejected` shows the latest outcome, and it does not say that nothing happened since. A change that was ejected, queued again and then taken out is shown as `ejected`, with the record of that ejection.

`waiting_on` says what a queued change waits for. The set is closed:

| Value | Meaning |
|---|---|
| `required-review` | The platform reports a required review as missing. This value is used whenever it applies, also if the change waits for something else too. |
| `ci` | A candidate with this change at its present head has been built and has not landed. |
| `turn` | Neither of these: the change waits for its turn, or for the run that will eject it. |

- After `stopped`, the list may be incomplete. That a change is not in it says nothing.
- The order of the list has no meaning.
- Why a change was ejected is safe to lose, see [stored state](invariants.md#stored-state). If that record is lost, the change shows as `not-queued`. It is never shown as landed because of that.

Output: [`status.v1.schema.json`](schemas/status.v1.schema.json). Examples: [a queue](schemas/examples/status.v1/queue.json), [an empty queue](schemas/examples/status.v1/empty-queue.json), [waiting for a review](schemas/examples/status.v1/waiting-for-review.json), [landed](schemas/examples/status.v1/landed.json), [landed without a record](schemas/examples/status.v1/landed-without-record.json), [ejected](schemas/examples/status.v1/ejected.json), [not queued](schemas/examples/status.v1/not-queued.json), [stopped](schemas/examples/status.v1/stopped.json).

### `run`

Takes one step of the queue and exits. A step is, for example, building a candidate and sending it to CI, landing a candidate that passed, or ejecting a change. `run` is called by a CI job or a timer, or from a terminal.

Flags: `--remote`. No flag names a change: the queue decides which one is next.

It judges the changes that this step decided.

| Result | Kind | Exit code | When |
|---|---|---|---|
| `landed` | Positive | 0 | At least one change landed through the queue, and none was ejected. |
| `ejected` | Negative | 3 | At least one change was ejected. |
| `stopped` | Indeterminate | 65 | The run stopped. This includes a run that cannot confirm who may write to main (`INV-2`). |

`data.outcomes` has one [outcome record](#outcome-records) for each change that the run decided. If a run decides several changes, its own result is the worst one: `stopped` is worse than `ejected`, and `ejected` is worse than `landed`. So the list can hold a landed change in every one of the three, and a client reads the list and not only the exit code.

**Exit code 75.** A run that decided no change, and did not have to stop, exits 75 and prints no document. That is the case when:

- nothing is queued;
- it built a candidate, or the candidate is still being tested;
- every queued change waits for a required review;
- another run holds the turn, or landed first (`INV-5`);
- it put a change back to wait;
- it found the label on a change that main already contains, and the answers it read show no link to a candidate. The run removes the label. It decided nothing about that change, so there is no record. If the link cannot be read, the run stops and leaves the label.

"Requeued" is not an outcome. A change that is put back to wait has no outcome yet, and `status` shows it as `queued`.

For the job that calls `run`: 0, 3 and 75 mean that the queue works. 64, 65 and any other code mean that somebody may have to look.

Output: [`run.v1.schema.json`](schemas/run.v1.schema.json). Examples: [landed](schemas/examples/run.v1/landed.json), [ejected](schemas/examples/run.v1/ejected.json), [stopped](schemas/examples/run.v1/stopped.json), [stopped after a landing](schemas/examples/run.v1/stopped-after-landing.json).

## Outcome records

A change has one of two outcomes: **landed** (positive) or **ejected** (negative). The record of it is a document of its own, with the same envelope as the others. It appears inside the output of `run` and `status`, and it can be passed on alone.

**A landed record is a claim that the queue landed the change**, and with it that CI passed the candidate. It is given only if git or the platform links the change to its candidate (`INV-4`), the head that the link names is reachable from main, and every field in `data` can be read from there. The stored state alone is not enough, and no field is ever filled with a guess.

Without a record, two cases are kept apart. If the answers were read and show no link, `status` shows `landed` with `outcome` set to null. If the link, or a commit that belongs in `data`, cannot be read, `status` shows `unknown` and answers `stopped`, and never `landed` with a null outcome. A run stops. What the link is on each platform belongs to [open point 7](#7-how-a-landed-change-is-recognised).

| Field | Landed | Ejected |
|---|---|---|
| `data.change` | The platform's id of the change request | The same |
| `data.eject_reason` | Null | One of the values below |
| `data.head` | The head of the change that landed, also if the change has a newer one now | The head of the change that was judged. For `head-moved` it is the new head, which the label did not admit |
| `data.base` | The tip of main that the candidate was built on | The same, or null if none was tried |
| `data.candidate` | The commit that CI passed and that main was moved to (`INV-1`) | The candidate, or null if none was built |
| `metadata` | What the client passed at `enqueue` | The same |

All commits are full hashes. `reason` in the envelope is a sentence for people, and a program reads `data.eject_reason` instead. The set of eject reasons is closed. If more than one applies, the record has the first of them in this table:

| Value | Meaning | `base` | `candidate` |
|---|---|---|---|
| `closed` | The change request was closed on the platform without having landed. | May be null | May be null |
| `wrong-target` | The change request does not target main. | May be null | May be null |
| `head-moved` | The head of the change moved after the label was set, and main does not contain the change. A candidate built from the admitted head is not in the record, because the record names the new head. | Null | Null |
| `conflict` | No candidate could be built, because the change conflicts with main. | Set | Null |
| `invalid-config` | The candidate holds a [configuration file](#configuration) that the program would refuse. | Set | Set |
| `ci-failed` | CI finished for the candidate, and the platform reports a result that the program recognises and that is not a pass. | Set | Set |

An outage, a CI result that is missing or cannot be read, or a platform that cannot show whether the head moved, is none of these, so in v1 it ejects nothing (`INV-5`). A change to the queue's own workflow, or to anything that workflow runs, is ejected with a reason that this table does not have yet, see [open point 10](#10-a-change-to-the-queues-own-workflow).

More than one run may print the same record, or none, if a run ended before it could print. A client that must not miss an outcome reads `status` and does not rely on having seen the output of a run. Two copies of a record can differ in `version` and in the sentence in `reason`.

Output: [`outcome.v1.schema.json`](schemas/outcome.v1.schema.json). Examples: [landed](schemas/examples/outcome.v1/landed.json), [closed](schemas/examples/outcome.v1/ejected-closed.json), [wrong target](schemas/examples/outcome.v1/ejected-wrong-target.json), [head moved](schemas/examples/outcome.v1/ejected-head-moved.json), [conflict](schemas/examples/outcome.v1/ejected-conflict.json), [invalid configuration](schemas/examples/outcome.v1/ejected-invalid-config.json), [CI failed](schemas/examples/outcome.v1/ejected-ci-failed.json).

## Client metadata

A client can pass a JSON object at `enqueue`, to recognise the change later. It comes back in the answer of `enqueue` and in the outcome record.

- **The queue never looks inside it and never acts on it** (`INV-3`). It checks the form and the size below, and nothing else.
- **The form.** One JSON object in valid UTF-8. No object in it has the same name twice, no string has half of a surrogate pair, every number is finite when it is read as a 64-bit float (so `1e999` is not allowed), and it is at most 32 levels deep, with the object itself as the first level. Without these checks, one change's metadata could make a whole document unreadable for some JSON readers, and hide the outcomes of the other changes in it.
- **The limit is 4096 bytes**, counted in UTF-8 on the value as it was passed. It is never cut short.
- A value that breaks the form or the limit is a usage error at `enqueue`.
- **The same checks, the one on numbers included, are made when the value is read back**, because somebody else may have changed it in between. There the size is counted without white space between the parts and with only the escapes that JSON requires, which is never more than what was passed. A value that fails is not printed. What happens then is part of the open point below.
- **Unchanged** means the same JSON value: the same members, the same strings, and numbers of exactly the same value, never rounded. White space, the order of members and the escapes in strings may differ, and [`#` is always escaped](#what-is-safe-to-print-into-a-ci-log).
- A change that was queued by setting the label by hand has the metadata `{}`. Whether that can hold after an earlier `enqueue` of the same change is part of the open point below.
- It is not secret, and it is no proof of anything. Whoever can read the change request may be able to read it, and others may be able to change it. A client puts no credential and no personal data in it.

Where it is kept is an [open point](#1-where-client-metadata-is-kept).

## Configuration

The file is `.eulerline/eulerline.json`, a JSON object. It is read from the commit at the tip of main, which is the protected base branch, after git has fetched that commit from the platform. It is never read from the working tree, and a change never configures the run that judges it.

| Setting | Default | Meaning |
|---|---|---|
| `label` | `eulerline-queue` | The name of the label that admits a change. 1 to 50 characters: letters `a` to `z` in either case, digits, space and `- _ . : /`, with a letter or digit first and last |

- If that commit has no such file, the defaults apply. Only the fetched commit decides that. An answer from the platform's API that there is no file does not count, because a caller who may not see the file can get the same one. If the commit cannot be fetched, the answer is indeterminate (65).
- A path that is not a regular file, a file that is not a JSON object, a setting that the program does not know, a setting given twice and a value that is not allowed are usage errors (64).
- **A run does not land a candidate whose own copy of this file it would refuse** by the rule above. It ejects the change with the reason `invalid-config`. Otherwise one typing error on main would make every command exit 64, and the repair could not land through the queue either. The run only checks that copy and does not apply it. A candidate without the file is fine.
- The default is a name that a repository is unlikely to use for something else already. Changing the setting changes what is queued at once: a change that has only the old label is not queued any more.

## Documents and schemas

Every document has the envelope that the conventions define: `schema`, `tool`, `version`, `kind`, `result`, `reason`, `data` and `metadata`. `tool` is always `eulerline`. `metadata` is what the caller passed to the command, so it is always `{}` in the answers of `dequeue`, `status` and `run`.

| `schema` | Printed by | File |
|---|---|---|
| `eulerline/eulerline/enqueue/v1` | `enqueue`, after 0, 3 and 65 | [`enqueue.v1.schema.json`](schemas/enqueue.v1.schema.json) |
| `eulerline/eulerline/dequeue/v1` | `dequeue`, after 0, 3 and 65 | [`dequeue.v1.schema.json`](schemas/dequeue.v1.schema.json) |
| `eulerline/eulerline/status/v1` | `status`, after 0 and 65 | [`status.v1.schema.json`](schemas/status.v1.schema.json) |
| `eulerline/eulerline/run/v1` | `run`, after 0, 3 and 65 | [`run.v1.schema.json`](schemas/run.v1.schema.json) |
| `eulerline/eulerline/outcome/v1` | Inside the output of `run` and `status` | [`outcome.v1.schema.json`](schemas/outcome.v1.schema.json) |

The files are JSON Schema, draft 2020-12. Each schema has examples in `docs/schemas/examples/`, in a directory with its name. The schemas do not carry the limits on the size and form of client metadata, or the escaping of `#`: a document can match its schema and still break those rules.

**What may change within v1.** A new field may be added, so a reader ignores a field that it does not know. Nothing else may change: the conventions say that adding a field does not break a reader, and they say that of nothing else.

**The sets are closed.** This holds for the kinds, results, states, refusals, eject reasons and values of `waiting_on`. Adding a value means a new schema version, because a reader that checks a document against v1 would refuse it.

**v1 is not frozen yet.** The two rules above hold from the moment it is. Open points 4, 5, 6, 10 and 11 may each add a value to a closed set, so they have to be settled before that.

**What a reader does with a value it does not know.** It treats the answer as indeterminate. It never takes the value for the one that looks closest, and never for a landing. The same holds for a `schema` that it does not know. There is one exception: an `eject_reason` that it does not know, in a record whose `result` is `ejected`, still means that the change did not land. Only the reason is unknown.

## What is decided, and by whom

**Decided by the maintainer.** The first three are recorded in the [design notes](design-notes.md#decisions):

- a label admits a change, it is read from the platform on every run, and a comment is not a trigger;
- the label admits the head it was set on, and a change whose head moves leaves the queue;
- Eulerline has no review policy of its own, and a change whose required review is missing waits;
- the queue refuses a change to its own workflow or to anything that workflow runs, and ejects it with a reason of its own ([issue 30](https://github.com/eulerline/eulerline/issues/30)). Which value v1 gives that reason is [open point 10](#10-a-change-to-the-queues-own-workflow).

**Given by the conventions** in eulerline/design: the kinds, the exit codes, the envelope, the form of the flags, and that configuration comes from the protected base branch. The **invariants** hold as they are written. Open point 3 names the one conflict with them, and open point 12 a rule of this contract that they do not cover.

**Everything else is this contract's own choice.** It can be changed by a pull request to this file, without reopening a decision. These are the choices that a client is most likely to notice:

- the default label `eulerline-queue`, and which characters a label may have;
- the file name `.eulerline/eulerline.json`;
- the limits on client metadata: 4096 bytes and 32 levels;
- the flag `--remote`, and the form of an id in `--change`;
- the refusals, eject reasons, states and values of `waiting_on`. That a change leaves the queue when its head moves is decided, and the name `head-moved` is not;
- that a run ejects a change that would put an invalid configuration on main;
- that `landed` without an outcome record is how `status` shows a change that main contains and that has no link to a candidate, also after its head was moved onto a commit of main. The other way was a state of its own. It was not taken, because `already-landed` and `INV-5` also use the word for whatever main contains, and because a null record already claims nothing about CI;
- that a push to a change after its landing does not make it a new change;
- that a change waiting for a review does not hold up the changes behind it;
- that `run` exits 75 on an empty queue.

## Open points

These are not decided. Some of what is described above depends on one of them, and the point then says so.

### 1. Where client metadata is kept

The label can be the only source of what is queued. It cannot carry metadata, so the metadata has to be kept somewhere else between `enqueue` and the outcome. The state branch does not fit: it is a cache that may be lost (`INV-4`), while the metadata cannot be rebuilt, and a client would need the right to write to it. Returning metadata in an outcome depends on this point.

**Proposal.** `enqueue` writes it on the change request itself, as one record that a later `enqueue` replaces. This is no second source of what is queued: a record without the label queues nothing, and no run decides anything from what it holds. Still to settle:

- in what form, for example a comment that the program recognises. That would still be no trigger;
- what happens when the record was created, edited or deleted by somebody else. Anybody who may comment could then plant one, and the job that holds the queue's credential would print it. The escapes and checks above limit what it can do there, but they do not show who wrote it;
- what `run` and `status` do when they cannot read the record, or when it fails the checks;
- how a record left by an earlier `enqueue` is told apart when the label is set by hand later. Until then, a run could return the old metadata instead of `{}`.

If it is kept on the state branch after all, it needs a row in the table of [stored items](invariants.md#stored-state).

### 2. Where the record of an ejected change is kept

That a change landed can be read back from git. Why a change was ejected cannot. The invariants count it as history on the state branch, which is safe to lose. The state `ejected` in `status` depends on this record. **Proposal:** keep it there, and also write it on the change request as feedback for people.

### 3. What `enqueue` and `dequeue` confirm before they write

Each run has to confirm the rule on main before its first write (`INV-2`, clause 3), and the invariants define a run as one execution of the program. `enqueue` and `dequeue` are executions of the program, and they write: only the label and the metadata, with the caller's own rights. The caller may not be allowed to read the rule. In that case this contract has them write, and the clause forbids it.

**So both commands, and what the [overview](#overview) says they need, conflict with the clause as it is written.** This contract does not change the invariant. There is a proposal to change the clause, [issue 27](https://github.com/eulerline/eulerline/issues/27), but **as it is written it does not cover these two commands**. It changes how each run confirms the rule, still before the run's first write, and by the definition above both commands are runs. So the conflict stays if the proposal is accepted as it is, and also if it is rejected.

What ends it is one of two things. Either the clause or the definition of a run is changed to say what holds for these two commands, in issue 27 or apart from it. Or both commands confirm the rule first and answer `stopped` if they cannot, and their callers need the right to read it. Setting the label by hand is not affected.

### 4. A change that blocks the queue

If something about one change stays unreadable, such as its review state or whether its head has moved, this contract lets the run stop. `INV-5` would also allow ejecting that change, and the invariants leave the choice open. Until it is made, such a change can hold up the queue until somebody removes its label. **Proposal:** decide it with the adapter contract. Ejecting would need a new eject reason.

### 5. A change that CI never answers for, or that is tried again and again

There is no time limit and no limit on retries here, so there is no eject reason for either. Retry tiers are still an undecided behaviour in the [design notes](design-notes.md#a-ready-made-test-plan).

### 6. A change request marked as a draft

Nothing here says what happens to one. **Proposal:** it waits, as for a missing review. That would need a new value of `waiting_on`.

### 7. How a landed change is recognised

Main contains the head of a change that was merged, but not the head of one that was rebased. This is question 4 in the [design notes](design-notes.md#open-questions). Until it is answered, this contract covers merged changes only. A change that somebody squashed or rebased onto main past the queue is not recognised either, and shows as if main did not contain it.

The same question decides what links a landed change to its candidate. The outcome record of every landed change depends on that link, and so does recognising a change that got a new head after its landing. Whatever is chosen, four things are required of it:

- it is in git or on the platform (`INV-4`);
- **it names the change itself, and not only a head.** That a change has the same head as one that landed is no link, because an author can move a change onto the landed head of another change;
- a change that was merged past the queue cannot look as if it had one;
- **it cannot come from content that the author of a change or a commenter controls**, such as a commit message, a branch name, a title, a description or a comment. Otherwise the author of one change could write a link that names another one. `status` would then show that other change as landed, and a run would take its label off.

### 8. What is left to the adapter contract

Which answers of each platform count as a pass, as a missing required review and as unreadable, and how a command is given its credential.

### 9. How the program knows which head a label was set on

A label on a change request does not name a commit. The program has to read from the platform's own record whether the head moved after the label was last set, whatever kind of push moved it. If the record cannot put the two in order, that is not a readable answer.

Nothing else can stand in for the record. Stored state and client metadata cannot (`INV-3`). The dates in a commit are chosen by whoever makes it. And the head that a run saw first may already be a later one than the head that was labelled.

**Not settled: whether every platform has such a record.** None has been checked for it yet. There is a doubt about GitHub, which comes first: it may show when a label was set and when a branch was force-pushed, but for an ordinary push only the commits, with the dates they carry.

**The risk.** On a platform without the record, this contract lands nothing, because the answer is unreadable for every change. Landing there anyway would mean that whoever can push to a labelled change decides what lands: somebody reads and labels a harmless commit, another one is pushed, CI passes, and it lands unseen. A required review prevents that only if the platform drops the review on a new push.

**Proposal:** check each platform before its adapter is written, GitHub first. If one has no such record, the maintainer decides whether to leave that platform out or to accept the risk there, and this file says which.

### 10. A change to the queue's own workflow

It is decided that the queue refuses a change to its own workflow or to anything that workflow runs, and that such a change is ejected with a reason of its own ([issue 30](https://github.com/eulerline/eulerline/issues/30)). Two things are open:

- **the value.** v1 has no eject reason for it yet, so no record can show such an ejection. It must be settled before v1 is frozen;
- **how the program determines what that workflow runs**, such as scripts and actions in other files.

### 11. Which head the client meant

`enqueue` admits the head that it finds, and the client compares afterwards. Between the two, a head that nobody looked at can be queued, and a run can land it if CI has passed. `status` does not show which head a label admitted, so there is no way to look without writing.

**Proposal**, for both gaps and not part of v1 as described here:

- a flag on `enqueue` with the head that the client expects. If the change has another head, `enqueue` does not leave it queued. If that answer gets a refusal of its own, it is a new value in a closed set;
- the admitted head in each queued entry of `status`, as a new field.

Until then, a client follows the rules [after `stopped` and after a repeated call](#enqueue).

### 12. No invariant covers a head that moved before the candidate was built

Somebody labels a change at one head, another head is pushed, and only then does a run build a candidate, from the new head. CI passes, and the candidate lands. That breaks [the rule here](#the-label-admits-one-head), but no invariant and no counter-example. `INV-3`, clause 4, asks that the change is still queued at the head that the candidate was built from, and "queued" there means only that the platform shows the label and main does not contain the change. `INV-3/d` covers a head that moves while CI runs.

**Proposal:** amend the invariants, with a counter-example for this case, before tests are written from them. This contract does not change them.
