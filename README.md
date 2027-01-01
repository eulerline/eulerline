# Eulerline

A merge queue that works on any git platform, with no server to run.

Eulerline directs the traffic of changes onto your main branch. Changes wait their turn, are tested together with everything ahead of them, and land only if that exact result passed CI.

> **Status: design stage.** There is no working code yet. The open issues are the plan.

## Why

- GitHub's merge queue is limited to public organization repos and Enterprise Cloud.
- GitLab's merge trains need Premium or Ultimate.
- Azure DevOps has no merge queue.
- Hosted queue products cover GitHub only.

Teams outside those cases, and anyone running many coding agents in parallel, have no good way to keep main green while changes arrive faster than they can be tested one by one.

## The name

In geometry, the Euler line is the single line that a triangle's independently defined centres all fall on. Independent changes, one line.

## Invariants

These hold on every platform. A design that breaks one is wrong.

1. **The tested commit is the landed commit.** Main only ever fast-forwards to a commit that CI passed, byte for byte.
2. **Only the queue's identity writes to main.** The platform enforces this, not the queue. Eulerline refuses to run where it cannot confirm it.
3. **The queue holds no trust.** It never records "tests passed" or "approved". It asks the platform every time.
4. **Stored state is a cache.** Everything that matters can be rebuilt from the platform and from git. A crashed run needs no recovery step.
5. **It fails closed.** An answer it cannot read is never treated as a pass.

[The invariants as a testable specification](docs/invariants.md) gives each one an id, `INV-1` to `INV-5`, and counter-examples a test can build.

## Shape

- **One program, no server.** It runs as a CI job on your platform, or from a terminal. Each run looks at the facts, takes the next step, and exits.
- **State lives in your repository**, on a protected branch, as commits. That is also the audit log.
- **A git-native core.** Building the candidate, testing it on a branch, and fast-forwarding main are plain git. This is the part that is the same everywhere.
- **Thin platform adapters** for what git cannot answer: reading a change request, reading a CI result for a commit, giving feedback, and checking branch protection.
- **A defined client interface** (commands, exit codes, an outcome record) so that people, scripts and agent harnesses can enqueue changes and read what happened.

Eulerline is one of a small family of tools. How they fit together, and what each one owns and does not own, is in the component map in [eulerline/design](https://github.com/eulerline/design).

Planned order of platforms: GitHub, then Azure DevOps, then GitLab.

## Not goals, for now

- A hosted service or a dashboard.
- Speculative parallel testing for very large teams.
- Queues that span several repositories.

## Contributing

It is too early for outside contributions to code, but comments on the design issues are welcome.

## License

Apache License 2.0. See [LICENSE](LICENSE).
