<a href="https://openondemand.org/"><img src="https://openondemand.org/sites/default/files/svgs/ood-logo.svg" align="right" width="80" alt="Open OnDemand" hspace="10"/></a>

# Your first PR

<br clear="right"/>

<p align="center">
  <a href="../../CONTRIBUTING.md">← Contributing home</a> ·
  <a href="02-local-setup.md">Local setup →</a>
</p>

This page covers the full flow from opening an issue to merge.

> [!TIP]
> **Reference PR.** [#6302 Fix saved settings with slashes in the name](https://github.com/OSC/ondemand/pull/6302). 71 lines. Closes [#5963](https://github.com/OSC/ondemand/issues/5963). Merged by an external contributor on their first PR. Use as a template.

## 1. Open or find an issue

- Browse [existing issues](https://github.com/OSC/ondemand/issues) first.
- Looking for a starter? Filter by [`good first issue`](https://github.com/OSC/ondemand/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
- No matching issue? Open one and apply any relevant [labels](https://github.com/OSC/ondemand/labels). Best-guess is fine. The OOD team re-triages weekly.
- "Is this a bug or a feature?" conversations belong on [Discourse](https://discourse.openondemand.org/), not in an issue.

<p align="center">
  <img src="screenshots/01-new-issue.png" alt="GitHub new-issue template picker on OSC/ondemand" width="820"/>
</p>

## 2. Set up locally

See [Local setup](02-local-setup.md). Two supported paths:

- **Fullstack container.** Works on any machine. Good for first-time contributors.
- **Dashboard on an existing OOD install.** Preferred if you already have access to one; exercises the real HPC backend.

## 3. Fork and branch

1. [Fork the repo](https://help.github.com/articles/fork-a-repo/).
2. Clone your fork locally.
3. Branch off `master`:

```bash
# Feature work tied to issue #6302
git checkout -b feature/short-name-6302

# Bug fix tied to issue #5963
git checkout -b bug-fix/saved-settings-slashes-5963

# Small fix with no filed issue (typo, docs, dependency bump)
git checkout -b bug-fix/typo-in-readme
```

> [!IMPORTANT]
> **Issue suffix is a strong convention when an issue exists.** Drop it when no issue exists. Do not fabricate a number.

<p align="center">
  <img src="screenshots/01-fork-and-push.png" alt="Fork button on OSC/ondemand highlighted, plus terminal showing clone, branch, commit, push" width="820"/>
</p>

## 4. Open the PR

1. Push your branch to your fork.
2. Open a pull request against `OSC/ondemand:master`.
3. In the PR **description**, include `Closes #<issue>` or `Fixes #<issue>`. This auto-closes the issue on merge.
4. Do **not** put the issue number in the PR **title**. Keep titles descriptive (e.g. "Fix saved settings with slashes in the name").

<p align="center">
  <img src="screenshots/01-pr-closes-highlight.png" alt="GitHub PR description field with the Closes #5963 line highlighted in yellow and annotated as 'triggers auto-close'" width="820"/>
</p>

### Bot checks

After opening the PR, watch the bot comments. If any bot requests an action (sign-off, missing field, failed check), its comment explains what to do. Follow those instructions.

## 5. Automated checks

Once the PR opens, CI runs:

- **Lint.** RuboCop (Ruby), ESLint (JavaScript), codespell (prose). [`lint.yml`](https://github.com/OSC/ondemand/blob/master/.github/workflows/lint.yml)
- **Tests.** Ruby and JavaScript suites. [`tests.yml`](https://github.com/OSC/ondemand/blob/master/.github/workflows/tests.yml)
- **End-to-end.** [`e2e.yml`](https://github.com/OSC/ondemand/blob/master/.github/workflows/e2e.yml)
- **PR labels.** Routing labels based on which paths changed.

> [!WARNING]
> **Copilot rubric is planned, not live.** A future Copilot-based rubric will tag PRs with contributor type, AI-usage flag, and merge-risk level before human review. Do not expect those labels yet. See [AI usage](06-ai-usage.md).

### If CI goes red

1. Click the failing check on your PR to see the log.
2. Fix locally, commit, push. CI reruns automatically on each push.
3. If a failure looks unrelated (flaky E2E, infra glitch), say so in a PR comment and a maintainer will rerun.
4. For anything you cannot resolve, see [mid-PR help](#mid-pr-help) below.

## 6. Human review

Once CI is green, a reviewer picks it up.

> [!NOTE]
> **Timing** varies with team capacity. If your PR has been silent for two or more weeks, ping on the PR.

For the specific things reviewers check and the merge mechanics, see [Review and merge](05-review-and-merge.md).

## Mid-PR help

- **On the PR itself.** Comment with a specific question to get a core maintainer's attention. If silent for a few business days, cross-post the PR link in [Discourse](https://discourse.openondemand.org/) for broader visibility.
- **Ask for a label.** Comment on your PR asking a maintainer to add `test help` if you need help writing tests. You cannot add labels yourself without repo write access.

---

<p align="center">
  <a href="../../CONTRIBUTING.md">← Contributing home</a> ·
  <a href="02-local-setup.md">Local setup →</a>
</p>
