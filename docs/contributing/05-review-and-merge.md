<a href="https://openondemand.org/"><img src="https://openondemand.org/sites/default/files/svgs/ood-logo.svg" align="right" width="80" alt="Open OnDemand" hspace="10"/></a>

# Review and merge

<br clear="right"/>

<p align="center">
  <a href="04-style-guide.md">← Style guide</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a> ·
  <a href="06-ai-usage.md">AI usage →</a>
</p>

## Who reviews your PR

Today, most reviews are handled by the OOD core team at OSC.

> [!WARNING]
> The role structure below is a **proposal, pending Phase 2 ratification**. Role names, ordering, and responsibilities may change before this becomes active policy.

| Role | What they can do | Status |
| :--- | :--------------- | :----- |
| **Contributor** | Submit PRs, comment, open issues | Open to anyone (contribution terms TBD) |
| **Reviewer** | Approve small bug fixes, comment on larger changes | Proposed. Not yet active. |
| **Approver** | Required approval for major features, architecture, release cadence | Proposed. Not yet active. |
| **Maintainer** | Long-term owner of a feature area | Proposed. Not yet active. |

> [!NOTE]
> Full governance document is **TBD**.

## What reviewers look at

- **Correctness and scope.** Does the PR do what the issue describes and only that?
- **Tests.** See [Writing tests](03-writing-tests.md).
- **Style.** Most things are caught by linters. See [Style guide](04-style-guide.md).
- **Documentation.** New user-facing behavior gets a doc update.
- **Edge cases** the author may not have considered.
- **Scope.** Whether the PR should be split into smaller PRs.

## Large features

1. **Open an issue first.**
2. **Discuss scope and approach there.**
3. **Open the PR** only after rough agreement.

> [!TIP]
> This avoids the worst outcome: a large PR that cannot be merged because the approach needs rework.

## Merge mechanics

- All development happens in `master`.
- Release tags are cut from `master` as `v<version>`.
- A `release_<version>` branch is created at the same commit as the tag.
- Bug fixes are backported to the active release branch. Patch releases are tagged from the release branch.

## Post-merge

In practice, OSC often picks up ongoing maintenance of merged code, but this is not a guarantee. The scope and formal commitments around post-merge ownership are being defined as part of the Phase 2 governance work. Staying engaged (watching the repo, responding to follow-on issues, reviewing PRs that touch your code) is optional, not expected.

A lightweight protocol to proactively ping original contributors on bug reports and feature follow-ups is in design. It will be opt-in.

---

<p align="center">
  <a href="04-style-guide.md">← Style guide</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a> ·
  <a href="06-ai-usage.md">AI usage →</a>
</p>
