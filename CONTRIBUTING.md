<a href="https://openondemand.org/"><img src="https://openondemand.org/sites/default/files/svgs/ood-logo.svg" align="right" width="180" alt="Open OnDemand" hspace="20" vspace="10"/></a>

# Contributing to Open OnDemand

A web portal for running HPC workloads. Ruby on Rails plus JavaScript. Stewarded by [OSC](https://www.osc.edu/) and widely deployed across HPC centers.

[![CI](https://github.com/OSC/ondemand/actions/workflows/tests.yml/badge.svg)](https://github.com/OSC/ondemand/actions/workflows/tests.yml) [![License](https://img.shields.io/github/license/OSC/ondemand)](LICENSE) [![Discourse topics](https://img.shields.io/discourse/topics?server=https%3A%2F%2Fdiscourse.openondemand.org&label=discourse)](https://discourse.openondemand.org/)

<br clear="right"/>

**Jump to:** [Your first PR](docs/contributing/01-your-first-pr.md) · [Local setup](docs/contributing/02-local-setup.md) · [Tests](docs/contributing/03-writing-tests.md) · [Style guide](docs/contributing/04-style-guide.md) · [Review and merge](docs/contributing/05-review-and-merge.md) · [AI usage](docs/contributing/06-ai-usage.md)

---

> [!TIP]
> **New contributor?** Start at [Your first PR](docs/contributing/01-your-first-pr.md). For a worked example, see [PR #6302](https://github.com/OSC/ondemand/pull/6302): a recent external-contributor bug fix, 71 lines, one issue, merged on first pass.

## What you need, where to go

| What you need | Page |
| :------------ | :--- |
| Open an issue, submit your first PR, branch naming, CI | [Your first PR](docs/contributing/01-your-first-pr.md) |
| Set up OOD locally (container or existing install) | [Local setup](docs/contributing/02-local-setup.md) |
| Write tests, update locales | [Writing tests](docs/contributing/03-writing-tests.md) |
| Ruby, JavaScript, HTML, CSS conventions | [Style guide](docs/contributing/04-style-guide.md) |
| Role structure, what reviewers check, merge path | [Review and merge](docs/contributing/05-review-and-merge.md) |
| Using Copilot or other AI on PRs | [AI usage](docs/contributing/06-ai-usage.md) |

## The short version

1. Fork [OSC/ondemand](https://github.com/OSC/ondemand) and clone your fork. New to this? [GitHub's fork guide](https://docs.github.com/en/get-started/quickstart/fork-a-repo).
2. Branch off `master`. Push. Open a PR. CI runs linters, tests, and size checks.
3. If CI goes red, push a fix to the same branch. CI reruns automatically.
4. Once CI is green, a reviewer picks it up.
5. After merge, OSC often picks up ongoing maintenance of contributed code, but this is not a guarantee. Staying engaged is welcome, not required.

> [!NOTE]
> **Response time** varies with team capacity. If your PR has been silent for two or more weeks, ping on the PR.

## Where to ask

| Need | Where |
| :--- | :---- |
| General help, "where does this go" questions | [Discourse](https://discourse.openondemand.org/) |
| Stuck mid-PR | Comment on your PR for a core maintainer's attention. If silent for a few business days, cross-post the PR link in [Discourse](https://discourse.openondemand.org/) for broader visibility. |
| A good first issue | [Issues tagged `good first issue`](https://github.com/OSC/ondemand/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) |
| Community Hub, GOOD Jam, events | [ondemand.connectci.org](https://ondemand.connectci.org) |
| Code of Conduct | [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) |
| Docs site repo | [`OSC/ood-documentation`](https://github.com/OSC/ood-documentation) |
| Core library repo | [`OSC/ood_core`](https://github.com/OSC/ood_core) |

---

<sub>Full style and reviewer handbook: <a href="docs/contributing/">docs/contributing/</a></sub>
