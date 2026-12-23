# Contributing to Goodput open source

Thanks for your interest in contributing. This guide applies to every goodput-dev repository that doesn't have its own CONTRIBUTING.md. Where a repository has its own guide (ultrallm and llmprogram do), follow that one first.

The open-source suite is [ultrallm](https://github.com/goodput-dev/ultrallm), [LMStore](https://github.com/goodput-dev/lmstore), [simllm](https://github.com/goodput-dev/simllm), [route-switch](https://github.com/goodput-dev/route-switch), [lmdistill](https://github.com/goodput-dev/lmdistill) and the [goodput](https://github.com/goodput-dev/goodput) CLI, plus the llmprogram libraries for [Python](https://github.com/goodput-dev/llmprogram), [TypeScript](https://github.com/goodput-dev/llmprogram-ts) and [Rust](https://github.com/goodput-dev/llmprogram-rs).

## Picking an issue

All open work is on the [Goodput OSS roadmap board](https://github.com/orgs/goodput-dev/projects/1). Each item has a Priority (P0 is most urgent) and a Size:

- **S**: under two hours
- **M**: about a day
- **L**: several days

Look for these labels:

| label | meaning |
|---|---|
| `good first issue` | Small, well-defined, good for a first contribution. |
| `help wanted` | Maintainers would welcome a contribution. |
| `agent-ready` | Scoped with file pointers and acceptance criteria, so it suits a coding agent (and anyone who likes a clear brief). |
| `integration` | Connects a project to another of our projects or to an outside tool. A good second issue once you know one codebase. |

Issues without `help wanted` usually need a maintainer decision or access to release credentials. You're welcome to comment on them, but please check before starting a PR.

Quick links: [all good first issues](https://github.com/search?q=org%3Agoodput-dev+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues) · [help wanted](https://github.com/search?q=org%3Agoodput-dev+is%3Aissue+is%3Aopen+label%3A%22help+wanted%22&type=issues) · [agent-ready](https://github.com/search?q=org%3Agoodput-dev+is%3Aissue+is%3Aopen+label%3Aagent-ready&type=issues) · [integration](https://github.com/search?q=org%3Agoodput-dev+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues). Not sure which project to start with? [Pick a track](https://github.com/goodput-dev) on the organisation page.

## Claiming an issue

Comment on the issue to say you're working on it, so two people don't do the same work. If you stop, say so in a comment. If a claimed issue has had no activity for two weeks, it's fine to ask whether you can pick it up.

## Making a change

1. Fork the repository and create a branch from the default branch, named after the issue, for example `fix/42-retry-header`.
2. Keep the change focused on one issue. Small PRs get reviewed faster.
3. Run the project's build, test, lint and format commands before you push. Each repository's AGENTS.md (or CLAUDE.md) lists them, and they match what CI runs.
4. Add or update tests for behaviour you change.
5. Open a pull request that links the issue (`Fixes #42`) and says how you tested it. CI must pass before merge.

Commit messages should say what changed and why in plain English. Coding agents are welcome: you're responsible for understanding and standing behind every line in the PR.

When you need a real LLM upstream in a test or a screenshot, use [simllm](https://github.com/goodput-dev/simllm), so the result is offline, deterministic and needs no keys.

## Credit

- **Contributor wall.** People whose work has landed in our public repositories appear on the contributor wall on the [goodput-dev profile](https://github.com/goodput-dev). It is refreshed every Monday.
- **Talent hub.** Once a pull request of yours is merged in a public goodput-dev repository, you can add a page to [goodput-dev/talent](https://github.com/goodput-dev/talent) that links your merged work. See [how to join](https://github.com/goodput-dev/talent/blob/main/JOINING.md).
- **Making it count.** [Standing out as a contributor](STANDING-OUT.md) has tips on making your work easy to find, on CVs and on writing about what you built.

## Design questions and ideas

If an issue needs a design choice, or you want to propose something new, start a thread in the project's Discussions under **Ideas** before writing a lot of code. Open questions already under discussion are posted there as RFCs.

## Questions

Ask in the project's Discussions under **Q&A**.

## Mentorship

Goodput runs a voluntary [Open Source Mentorship Programme](https://github.com/goodput-dev/.github/discussions/6): review, help scoping work, and credit for people who want to grow by contributing. To join, introduce yourself in [Mentorship: introduce yourself](https://github.com/goodput-dev/.github/discussions/5), or open a PR on a `good first issue` and mention that you'd like mentorship.

## Becoming a member

Invitations to the organisation's **Contributors** team are considered once someone has **at least four merged pull requests** here and has helped others (reviews, answers, triage). It's a judgement, not an automatic step. (The first three outside members of the team were invited earlier, at the maintainers' discretion; from then on, four merged pull requests is the minimum.) Access is per repository: members get triage access on the repositories where they have had pull requests merged, so they can label and close issues, request reviews and help steer pull requests there. When your first pull request is merged in another repository, you are added to that repository too. Membership is a thank-you, not an obligation, and you can leave at any time. Once you accept, you can choose to show your membership publicly on the organisation page.

## Security

Never report a security problem in a public issue, pull request or discussion. Instead, open the affected repository's **Security** tab and choose **Report a vulnerability**. Private vulnerability reporting is enabled on every public repository, and only the maintainers can see the report.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

By contributing, you agree that your contributions are licensed under the licence of the repository you're contributing to.
