<a href="https://openondemand.org/"><img src="https://openondemand.org/sites/default/files/svgs/ood-logo.svg" align="right" width="80" alt="Open OnDemand" hspace="10"/></a>

# Writing tests

<br clear="right"/>

<p align="center">
  <a href="02-local-setup.md">← Local setup</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a> ·
  <a href="04-style-guide.md">Style guide →</a>
</p>

Any new code must include tests. This is the single most common reason PRs stall in review.

## The rule

| Change type | Test requirement |
| :---------- | :--------------- |
| New behavior / feature | **New tests required** |
| Bug fix | **Regression test required.** Should fail before the fix, pass after. |
| Refactor with zero behavior change | Not required. Note manual verification in the PR description. |
| Documentation only | Not required. |

> [!IMPORTANT]
> If tests genuinely do not fit (rare), state in the PR description: **(1)** why not, **(2)** what manual testing you did, **(3)** where reviewers should look closely.

> [!TIP]
> Comment on your PR and ask a maintainer to apply the `test help` label if you want help writing a test. You cannot apply labels yourself without repo write access.

## Where tests live

OOD's Dashboard app uses the **Rails test runner** (Minitest). **Not** RSpec. Tests live under `apps/dashboard/test/`:

- `test/integration/` — interactions between classes or modules.
- `test/system/` — browser-driven tests via Selenium + Capybara.
- `test/` and other subdirectories — unit tests.

> [!NOTE]
> Shared gems that OOD depends on (`ood_core`, `ood_appkit`, etc.) have their own test suites and may use different runners. Follow the convention in the specific repo you are touching.

<p align="center">
  <img src="screenshots/03-rake-test-passing.png" alt="Terminal output of rake test showing 847 runs, 2161 assertions, 0 failures" width="820"/>
</p>

## Running tests locally

See [Local setup](02-local-setup.md) for bootstrap first. From `apps/dashboard/`:

```bash
# Full suite except system tests
rake test

# System tests (requires test assets compiled first: bin/recompile_js test)
rake test:system

# A single file
bin/rails test test/path/to/file_test.rb

# A single test within a file
bin/rails test test/path/to/file_test.rb -n 'test name'
```

> [!TIP]
> Additional options: [Rails test runner guide](https://guides.rubyonrails.org/v7.2/testing.html#the-rails-test-runner).

## Updating locales

If your PR adds user-facing strings:

- Add only the English (`en`) locale.
- Locale automation updates other languages on a separate schedule.
- **Do not hand-translate other locales in your PR.** It creates merge conflicts with the automation.

---

<p align="center">
  <a href="02-local-setup.md">← Local setup</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a> ·
  <a href="04-style-guide.md">Style guide →</a>
</p>
