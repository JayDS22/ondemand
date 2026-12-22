<a href="https://openondemand.org/"><img src="https://openondemand.org/sites/default/files/svgs/ood-logo.svg" align="right" width="80" alt="Open OnDemand" hspace="10"/></a>

# AI usage

<br clear="right"/>

<p align="center">
  <a href="05-review-and-merge.md">← Review and merge</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a>
</p>

AI tools can help with code, docs, or review. The rule: a person must understand, review, and take responsibility for what they submit.

## What is allowed

- Using AI to draft, refactor, or review code you submit, provided you read and understand every line.
- Using AI to generate test scaffolding you then verify.
- Using AI to write or edit documentation you have fact-checked.

## What is not allowed

> [!CAUTION]
> **Bots or AI agents submitting PRs or interacting with the community on someone's behalf.** Content submitted without meaningful human involvement will be closed. Repeated violations may result in a block or report.

## Disclosing AI use

If you used AI in a meaningful way, flag it in the PR description. There is no penalty for disclosure. Hiding it causes problems when reviewers find out later.

The PR template includes a **Code Authorship & Understanding** checkbox pair where you confirm human accountability and disclose any AI assistance. Check both before requesting review.

> [!TIP]
> Once the automated rubric is live, an `ai:used` label will be set based on detected signal. Self-disclosure in the PR description is still the preferred signal.

## The automated rubric

> [!WARNING]
> **Status: planned for Phase 1, not yet live.** The section below describes the labeling behavior OSC intends to ship. Until it lands, PRs run through the existing CI only ([`lint.yml`](https://github.com/OSC/ondemand/blob/master/.github/workflows/lint.yml), [`tests.yml`](https://github.com/OSC/ondemand/blob/master/.github/workflows/tests.yml), [`e2e.yml`](https://github.com/OSC/ondemand/blob/master/.github/workflows/e2e.yml)). Nothing you do today needs to anticipate these labels.

Before a human looks at your PR, GitHub Copilot will run a first-pass rubric and set labels. Reviewers use these labels to triage.

| Tag | Meaning |
| :-- | :------ |
| `contributor:new` | First-time contributor. Reviewer should expect more guidance on process. |
| `contributor:returning` | Prior merged PRs. Standard review path. |
| `ai:used` | AI assistance disclosed or detected. |
| `merge-risk:low` | Small, isolated change. Lint and tests pass cleanly. |
| `merge-risk:medium` | Touches multiple components or changes non-trivial behavior. |
| `merge-risk:high` | Large change, architectural impact, or missing tests. |

> [!NOTE]
> Tags are heuristic. They inform review; they do not approve or block a PR on their own.

## Why Copilot rather than an external vendor

Copilot already has access to the codebase under OSC's GitHub organization. Running the rubric there keeps all code inside the existing data-handling boundary, with no additional vendor to review from a code-sharing or compliance standpoint.

---

<p align="center">
  <a href="05-review-and-merge.md">← Review and merge</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a>
</p>
