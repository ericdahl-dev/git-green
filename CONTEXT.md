# git-green

A terminal dashboard that shows live GitHub CI status across multiple repos, updating automatically via polling.

## Language

**Repo**: A GitHub repository being monitored. Identified by `owner/name`.
_Avoid_: project, service

**Workflow**: The primary display unit. A named CI workflow within a Repo (e.g. `CI`, `Deploy`). Shows the status of its latest Run.
GitHub's built-in CodeQL scanning (its default setup) counts as a Workflow named `CodeQL`, since it is often a Repo's only one. Its other built-ins — Dependabot's update jobs and Copilot's PR reviews — are not CI and are never shown.
_Avoid_: pipeline, action

**Run**: A single execution of a Workflow, triggered by a push, PR, or manual dispatch. Has a status (queued, in_progress, success, failure, cancelled). <!-- spelling: ok: GitHub API status values -->
_Avoid_: build, execution

**Job**: A named unit of work within a Run. Drill-down target below Workflow.
_Avoid_: step (Step is a lower-level concept within a Job)

**Step**: The lowest-level unit within a Job. Not a primary display target.

**Org**: A GitHub organization. Token configuration is scoped to Org, not Repo.
_Avoid_: organization, account

**PR**: An open GitHub Pull Request within a Repo. The dashboard shows each open PR as an expandable row with its own Stoplight, derived from Workflow Runs on that PR's head SHA.
_Avoid_: pull request (use PR), change, diff

**Stack**: A GitHub stacked-PR group — an ordered chain of PRs, each based on the one below it, rooted on a trunk branch. GitHub numbers Stacks out of the same counter as PRs, so a Stack number sits alongside the PR numbers it holds (PR #271 lives in Stack #272). Created with `gh stack`. The dashboard renders a Stack as one collapsible row between the Repo and its PR rows.
_Avoid_: chain, series, stacked PRs (use Stack)

**Branch section**: The default/configured-branch CI rows rendered above PR rows when a Repo is expanded. Shows the latest Run per Workflow for the tracked branch.

**Config file**: The user-managed file at `~/.config/git-green/config.toml` that lists which Repos to watch and any per-Org token overrides. Can be edited directly or managed via the in-TUI Repo manager.

**Repo manager**: The in-TUI CRUD screen (key: `m`) for adding, editing, deleting, and toggling Repos. A Repo is entered as `owner/name` or a pasted GitHub URL. Changes are written to the Config file immediately and the Poller reloads automatically.
_Avoid_: settings screen, config editor

## Relationships

- A **Repo** belongs to exactly one **Org**
- A **Repo** has one or more **Workflows**
- A **Workflow** has many **Runs**; the dashboard shows only the latest per branch or PR head SHA
- A **Run** has one or more **Jobs**
- A **Job** has one or more **Steps**
- A **PR** has a head SHA; the dashboard fetches the latest Run per Workflow for that SHA
- A **PR** belongs to at most one **Stack**; a **Stack** holds two or more **PRs** in a fixed bottom-to-top order
- A **Stack** keeps counting **PRs** that have already merged, so its size can exceed the number of open **PRs** the dashboard shows
- A **Repo** may be **disabled** (`enabled = false`), in which case it is excluded from all Poller activity and makes no API calls

## Example dialogue

> **Dev:** "Why is the CI red for git-green?"
> **User:** "The `CI` **Workflow** is failing — the latest **Run** has a **Job** called `test` that errored."

> **Dev:** "Why is PR #42 yellow?"
> **User:** "The `CI` **Workflow** **Run** on that **PR**'s head SHA is still in progress."

## Stoplight

The visual health indicator for a Repo or PR. Aggregates across all Workflows using worst-case: the worst individual Workflow status determines the Stoplight color.

| Color | Meaning | GitHub statuses |
|---|---|---|
| 🟢 Green | Healthy | `success`, `neutral`, `skipped` |
| 🔴 Red | Broken or blocked | `failure`, `timed_out`, `action_required`, `startup_failure` |
| 🟡 Yellow | In progress | `queued`, `in_progress`, `requested`, `waiting`, `pending` |
| ⚪ Gray | No signal | `cancelled`, no runs yet <!-- spelling: ok: GitHub API conclusion value --> |

A Run's effective status is its conclusion once it has one, and its status until then. This one table drives the Stoplight, the Run and Job icons, which Runs `f` can re-run (a finished 🔴 Run), and stuck alerts (🔴 is a prolonged failure, 🟡 is prolonged in progress).

_Avoid_: badge, indicator, light

## Review

Where a PR stands with its reviewers, shown as a glyph after the PR number. It is separate from the Stoplight, which stays CI-only, so Review never affects Active-first sorting or auto-expand.

| Glyph | Meaning |
|---|---|
| `✓` | Approved |
| `±` | Changes requested — outranks any approval |
| `○` | Waiting — a review is required or requested, none given yet |
| (none) | No Review signal |

GitHub's `reviewDecision` is used when set, which it only is when branch protection requires reviews. Otherwise each reviewer's latest review decides it, then any pending review requests.

_Avoid_: approval status, review badge

## Active-first sorting

Repos, Stacks, and PRs are sorted by Stoplight priority so the most actionable items appear at the top: 🟡 in-progress → 🔴 failing → 🟢 passing → ⚪ no signal. Order is stable within each tier.

Active-first is the default Repo order. Pressing `s` cycles the Repo order through active-first → name (A→Z, case-insensitive) → open PRs (most first, ties A→Z) and back. The choice lasts for the session and only reorders Repos; PRs and Stacks inside a Repo stay active-first.

**Stacks are the exception.** Members of a Stack always render bottom-to-top, in the order they have to merge, because reordering them by Stoplight would hide that order. The Stack as a whole still sorts active-first against other Stacks and standalone PRs.
_Avoid_: bubbling, floating

## Dashboard tree

The Dashboard renders a two-level expandable tree:

```
▶ 🔴  owner/repo                     2 PRs open
▼ 🟡  owner/other-repo               CI · in_progress
      branch: main
          ●  CI
             ●  test
      ▼ 🔴  stack #272 · 4 PRs · wse-1937-id-search
            ▶ 🟢  1/4  PR #268 · feat: parse ids
            ▶ 🔴  2/4  PR #270 · feat: export rows
      ▶ 🟡  PR #7 ✓ · feat: something
      ▼ 🔴  PR #3 · fix: auth bug
            ✗  CI
               ✗  test
```

- **Repo row**: expand/collapse with `enter`/`space`. When expanded shows Branch section, then Stack rows and standalone PR rows. A Repo opens on its own when its CI starts running or failing (its branch Stoplight, or any PR it has loaded, goes 🟡 or 🔴) and closes again when it goes quiet, so a calm dashboard sits collapsed. This only fires when that state changes, so a Repo the user opened or closed by hand stays that way until its CI moves. Collapsed Repos do not fetch PR runs, so PR-only activity on a collapsed Repo does not open it.
- **Branch section**: non-navigable; always rendered above PR rows when a Repo is expanded.
- **Stack row**: navigable; expand/collapse with `enter`/`space` to show its member PR rows. Its Stoplight is the most actionable of its members', and `f` and `o` act on the first failing member so a collapsed Stack still exposes what broke.
- **PR row**: navigable; expand/collapse with `enter`/`space` to show that PR's Workflow runs and each one's Jobs. A PR inside a Stack renders one level deeper and carries its `position/size`. A Review glyph follows the PR number when there is a Review signal.

Expansion and the cursor stay attached to what a row shows — the Repo by name, a Stack or PR by its number — so they survive PRs opening and closing, config reloads and active-first re-sorting.

_Avoid_: detail view, drill-down screen

## Polling

The mechanism by which the TUI fetches fresh data from the GitHub API. Runs on a configurable interval (default: 15 seconds). On API failure, the last known status is retained and shown with a staleness indicator rather than blanking the row.

Each poll cycle makes the following API calls per enabled Repo:
- 1 × `Repositories.Get` (first poll only, when no branch is configured — result cached)
- 1 × `ListRepositoryWorkflowRuns` (branch runs)
- 1 × `PullRequests.List`
- 1 × GraphQL query for Stack membership and Review status, only for an expanded Repo with 1+ open PRs. A host that rejects the Stack fields gets one Review-only retry. A failure here costs only the grouping and Review glyphs — PRs still render.
- 1 × `ListRepositoryWorkflowRuns` per open PR (head SHA runs)
- 1 × `ListWorkflowJobs` per Workflow Run, on the branch and on each PR, so an expanded PR row lists its Jobs the way GitHub's checks do

Every GET is a conditional request: the Poller keeps one client per token for
the life of the app, and each remembers the ETag of the last response per URL.
When nothing changed GitHub answers `304 Not Modified`, which costs no budget,
and the stored response is used instead. A quiet dashboard therefore costs
close to nothing, and Pacing counts only the calls that were actually spent.

Disabled Repos are skipped entirely — no API calls are made for them.

The Poller runs one poll cycle at a time, fetching at most 4 Repos at once:
GitHub's secondary rate limit keys on concurrency, so a burst of every Repo
trips it long before the hourly budget runs low. A force refresh (`r`, expanding a
Repo) or a Repo manager edit asks for the next cycle now rather than starting
another alongside it, and requests made while one is waiting collapse into it.
The Poller works from its own copy of the Config file, taken on each reload.

A failed fetch retains the last known status and marks the Repo stale. A Repo
skipped by **Pacing** is not stale — nothing failed, it is simply not due yet.

_Avoid_: refresh, sync, watch

## Stuck alert

A webhook POST (`branch_stuck` or `pr_stuck`) sent when a Repo's branch or one
of its PRs has stayed bad for the stuck threshold (`stuck_threshold_minutes`,
default 30). Bad means a 🔴 Run (`prolonged_failure`), a 🟡 Run
(`prolonged_in_progress`), or, for a PR, a merge conflict (`conflict`).

- Fires once per incident. Recovering re-arms it, and a changed reason is a
  new incident with a fresh clock.
- A collapsed Repo fetches no PR Runs; that is not a recovery, so the clock
  keeps running.
- Delivered in the background: a slow endpoint never holds up polling.

_Avoid_: notification, stuck event

## Pacing

The adjustment of poll frequency to a token's remaining GitHub REST budget.
GitHub reports the budget on every response (`x-ratelimit-remaining`,
`-reset`), so the Poller always knows how much is left and when the window
resets.

Rather than polling flat-out until a 403 and then going dark for the rest of
the hour, the Poller spreads what is left across the time remaining:

```
spendable  = remaining - Reserve
affordable = spendable / cost per cycle
interval   = max(configured, time to reset / affordable)
```

- **Reserve**: 100 calls per token that git-green never spends. A token is
  usually shared with `gh` and other tooling, and polling it to zero takes
  those down too. When not even one cycle is affordable, the Poller waits out
  the window rather than dipping into the Reserve.
- **Cost per cycle** is measured, not assumed — every fetch reports how many
  REST calls it made. Expanding a Repo raises it (see the Polling call list),
  so the pace re-prices itself each cycle.
- **Scoped to the token, not the Org.** Orgs sharing a token share one budget,
  so they are paced together; pacing them separately would spend it twice.
- A healthy token is never held back: while there is budget to spare the
  formula lands below the configured interval, and the configured one wins.
- **Rate limited**: when GitHub refuses a token anyway (a 403 with a reset,
  or a secondary limit with retry-after, or 60s when it gives none), that
  token is held until the reset, or the latest one when several fetches were
  refused at once. Its Repos go stale with the reason, unlike
  paced Repos, which just wait, and the title bar says the token is rate
  limited and when it retries.

When a token is paced below its configured interval, the title bar says so —
which Org, how much budget is left, the pace, and when it recovers. Healthy
tokens show nothing.

_Avoid_: throttling (use Pacing), backoff, rate limiting (that is GitHub's
403, which Pacing exists to avoid)

## Keybindings

### Dashboard

| Key | Action |
|---|---|
| `↑` / `k` | Navigate up |
| `↓` / `j` | Navigate down |
| `enter` / `space` | Expand/collapse Repo, Stack, or PR row |
| `f` | Re-run the failed Workflow Run on the selected row (`enter` confirms, `esc` cancels) |
| `r` | Force refresh |
| `o` | Open run in browser |
| `m` | Open Repo manager |
| `q` | Quit |
| `?` | Toggle help overlay |
| `esc` | Close help overlay |

**Re-run** is the only write action. It calls `RerunFailedJobsByID` for the
selected row's first failed Workflow Run, falling back to `RerunWorkflowByID`
when GitHub reports there are no individually-failed jobs, and needs a token
with `actions: write` for that org. The confirmation and the outcome (including
a 403 from a read-only token) both render in the dashboard hint line.

_Avoid_: fix, retry

### Repo manager

| Key | Action |
|---|---|
| `↑` / `k` | Navigate up |
| `↓` / `j` | Navigate down |
| `t` / `space` | Toggle enable / disable |
| `a` | Add Repo |
| `e` | Edit Repo |
| `d` | Delete Repo |
| `esc` | Back to Dashboard |

## Install

- **Homebrew**: `brew install ericdahl-dev/tap/git-green`
- **Go**: `go install github.com/ericdahl-dev/git-green@latest`

## CLI

- **`git-green`** (no args) — start the dashboard; requires a valid config file.
- **`git-green init`** — interactive starter config (`--force` overwrites an existing file).
- **`GIT_GREEN_DEBUG`** — when non-empty, emit debug logs for each repo poll (stderr).

## Flagged ambiguities

- "monitor" — resolved: means live dashboard display, not notification/alerting
- "detail view" — resolved: removed in favor of inline expand/collapse tree on the Dashboard
- "enabled/disabled" — resolved: `enabled = false` in config suppresses all API calls for that Repo; the Repo manager toggles this at runtime
