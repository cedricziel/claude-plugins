# claude-plugins

Cedric Ziel's plugin marketplace for [Claude Code](https://docs.claude.com/en/docs/claude-code), Codex, and OpenCode.

## Install

```
/plugin marketplace add cedricziel/claude-plugins
/plugin install toolkit@cedricziel   # everything, personal use
/plugin install oss@cedricziel       # generic practice only, for any repo (day job, OSS, ...)
/plugin install skills@cedricziel    # generic tool-integration skills only (CodeRabbit, Forgejo, Pangolin, dashboards)
```

### Codex

All four plugins ship a `.codex-plugin/plugin.json` and appear in the Codex
marketplace. Add the marketplace, then install the plugins you want:

```
codex plugin marketplace add cedricziel/claude-plugins
codex plugin add common@cedricziel
codex plugin add oss@cedricziel
codex plugin add skills@cedricziel
codex plugin add toolkit@cedricziel
```

Codex does not install the Claude manifest dependencies automatically, so install
`common` explicitly when using `oss`, `skills`, or `toolkit`. The Codex `toolkit`
package includes the SignalDB, repository setup, project review, and reflection skills. Its Claude `Workflow`
engine, agents, and enforcement hooks do not run in Codex. `common`, `oss`, and
`toolkit` include Codex SessionStart instructions; Codex requires the user to
trust plugin hooks before they run. Codex also receives automatic formatting,
stack reminders, and the toolkit's TDD and rebase reminders.

### OpenCode

Every plugin is also an [OpenCode V2](https://opencode.ai/docs/) plugin package
(`package.json` plus `opencode/index.js`). Install the layers you want from Git:

```
opencode plugin add 'github:cedricziel/claude-plugins#main::path:plugins/common'
opencode plugin add 'github:cedricziel/claude-plugins#main::path:plugins/oss'
opencode plugin add 'github:cedricziel/claude-plugins#main::path:plugins/skills'
opencode plugin add 'github:cedricziel/claude-plugins#main::path:plugins/toolkit'
```

For a local checkout, point `plugins` in `opencode.json` at the directories
instead:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "./claude-plugins/plugins/common",
    "./claude-plugins/plugins/oss",
    "./claude-plugins/plugins/skills",
    "./claude-plugins/plugins/toolkit"
  ]
}
```

OpenCode does not install the layered dependencies automatically either. Add
`common` when using `oss` or `skills`. Add `common`, `oss`, and `skills` when
using `toolkit`. Each plugin registers its skills, a slash command for every
skill, and, where it has them, its shared instructions. `common` also runs the
auto-format hook; `oss` adds the PR-stack reminder; `toolkit` adds TDD and rebase
reminders and exposes the host-neutral skills from `host-skills/`. The Claude
`Workflow` engine, workflow-backed skills, and scoped agents do not run in
OpenCode. OpenCode
already discovers project `.claude/skills` and `.agents/skills`, and reads
`CLAUDE.md` when a directory has no `AGENTS.md`; if both exist, put required
rules in `AGENTS.md`. Project-local skills and instructions need no adapter.

## Plugins

Four plugins, layered by audience — `common` → (`oss` and `skills`) → `toolkit` —
each depending on the ones before it, so installing a later plugin pulls in the
earlier ones automatically:

- **`common`** — universal hygiene with no assumptions about the repo, host, or
  employer.
- **`oss`** — generic engineering practice reusable in any repo, whether it's an
  OSS project or a private one (day job included).
- **`skills`** — generic tool-integration skills reusable by anyone who uses that
  tool: CodeRabbit, the Forgejo CLI, the Pangolin API, and dashboard design/review.
- **`toolkit`** — my personal layer: global working instructions, SignalDB
  observability, and the GitHub issue/PR orchestration engine.

### common

Shared building blocks used by `oss` and `toolkit` (and installable on its own).

**Skills** (loaded automatically when relevant)

| Skill           | Purpose                                                                                                                    |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `unslop`        | Strip AI tells from prose and add voice — vendored from [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT) |
| `code-comments` | When a code comment earns its place; referenced from `instructions/shared.md` below                                        |
| `test-strategy` | What deserves a test, what kind (unit/integration/e2e), and when; referenced from `instructions/shared.md` below           |

**Hooks**

| Event                      | What it does                                                                                                                                                                                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PostToolUse` (Edit/Write; Codex `apply_patch`; OpenCode `edit`/`write`/`patch`) | Auto-formats edited files (cargo fmt/rustfmt, goimports/gofmt, swiftformat/swift-format, dart, ruff/black, prettier) — fail-open |
| `SessionStart` (Claude/Codex) or model-step `context` hook (OpenCode) | Injects `instructions/shared.md` plus `instructions/claude.md`, `instructions/codex.md`, or `instructions/opencode.md`, depending on the host. Re-injected after compaction. Disable with `COMMON_INSTRUCTIONS_DISABLE=1` |

### oss

Generic engineering practice, reusable in any repo — OSS or private, day job
included. Depends on `common@cedricziel`. Meant to be depended on directly by
other repos' own plugins, not just installed by me.

A SessionStart hook injects `instructions/shared.md` plus host-specific guidance.
Both hosts use `technical-writing` for documentation. Personal model routing
and mandatory documentation delegation belong to `toolkit`, not `oss` or its
`common` dependency. Off switch: `OSS_INSTRUCTIONS_DISABLE=1`.

UI edits also run the `ux-design` linter: the four unambiguous slop defects
(shipped placeholder copy, a `div` acting as a button, a removed focus ring, an
image without `alt`) are blocked before they land, and the rest arrive as a
short nudge on the next step. Off switches: `UX_LINT_DISABLE=1` or a
`.no-ux-lint` file at the repo root.

**Hooks**

| Event                      | What it does                                                                                                                                                                                                                                                                       |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SessionStart` (Claude/Codex) or model-step `context` hook (OpenCode) | Injects `instructions/shared.md` plus host-specific guidance. Disable with `OSS_INSTRUCTIONS_DISABLE=1` |
| `UserPromptSubmit` (Claude/Codex) or prompt hook (OpenCode) | When the branch is at least `STACK_HOOK_MIN_COMMITS` (default 2) commits ahead of the default branch, and a remote is on GitHub, reminds the agent to ship a native stack with `gh stack` (`init`/`add`/`submit`/`link`) per `git-stacked-prs` instead of one oversized PR. Throttled per branch and head commit. Claude state lives under `~/.claude/hooks/oss/stack`; Codex under `${CODEX_HOME:-~/.codex}/hooks/oss/stack`; OpenCode under `${XDG_STATE_HOME:-~/.local/state}/opencode/plugins/oss/stack`. |
| `PreToolUse` / `PostToolUse` (Claude), `PostToolUse` (Codex), `execute.after` (OpenCode) | Runs the `ux-design` linter on UI edits: blocks the four unambiguous defects (placeholder copy, `div`-as-button, removed focus ring, image without `alt`) before they land, and attaches up to six findings to the next step, once per session. Off: `UX_LINT_DISABLE=1` or `.no-ux-lint`. |


**Skills** (loaded automatically when relevant)

| Skill               | Purpose                                                                                                                                                        |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `commit-discipline`  | Atomic semantic commits, small always-shippable PRs                                                                                                             |
| `git-stacked-prs`    | Split large changes into a stack of reviewable PRs                                                                                                              |
| `writing-tests`      | Test-writing principles from the TDD canon                                                                                                                      |
| `issue-create`       | `/issue-create <context>` — draft and file a well-structured GitHub issue from context                                                                          |
| `no-comments`        | `/oss:no-comments` — spawns the `comment-sicko` agent to purge narration comments and suppressions, then fixes the root causes — vendored from pstack (MIT)     |
| `technical-writing`  | `/oss:technical-writing` — Diátaxis + Google style + STE + Global English standard for docs, RFCs, READMEs, PR descriptions — vendored from pstack (MIT)        |
| `release-notes`      | Draft informative, non-bloated, user-value-focused release notes for a GitHub release: output shape, include/omit rules, input gathering with `gh`, grounding and unslop gates |
| `skill-maintenance`  | When to add, edit, or delete a skill, at which scope, and how to lay out references and scripts |
| `ux-design`          | IA, screen structure, forms, states, microcopy, accessibility, design systems, and research planning — backed by a cited reference library |

**Agents**

| Agent     | Purpose                                                                                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `oss:coder`   | Scoped implementation engineer for any repo/language — failing test first, targeted builds, `/simplify` pass, semantic commit; delegate a planned task to it directly |
| `oss:technical-writer` | Writes or rewrites user-facing prose — readme, guide, reference page, RFC, release notes — applying the `technical-writing` standard and `unslop`; grounds every claim in the code |
| `oss:comment-sicko` | Purges narration comments and suppressions; spawned by `no-comments` above — vendored from pstack (MIT)                                               |

### skills

Generic tool-integration skills, reusable by anyone who uses that tool —
not personal, not part of the orchestration engine. Depends on
`common@cedricziel` and `coderabbit@claude-plugins-official`.

**Skills** (loaded automatically when relevant)

| Skill          | Purpose                                                     |
| -------------- | ------------------------------------------------------------ |
| `coderabbit`   | Working with CodeRabbit reviews on PRs                       |
| `forgejo-cli`  | Using `fj` against Forgejo/Codeberg instances                |
| `pangolin-api` | Publishing and managing services through a Pangolin proxy's API |
| `dashboarding` | Designing and reviewing operational dashboards                |
| `openspec-doctor` | Initializing, updating, and tuning a repo's OpenSpec config from code and PR reviews |

### toolkit

My personal layer on top of `oss` and `skills`: global working instructions,
SignalDB observability, and the GitHub issue/PR orchestration engine — so a
fresh machine only needs this plugin, not a synced `~/.claude/CLAUDE.md`.
`instructions/fleet-brief.md` is the checklist handed to code-committing
subagents. Depends on `common@cedricziel`, `oss@cedricziel`, and
`skills@cedricziel`.

**Skills** (loaded automatically when relevant)

| Skill                | Purpose                                                                                                                                                                     |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `adversarial-review` | `/adversarial-review [PR\|branch]` — runs the multi-agent workflow below                                                                                                    |
| `deep-review`        | `/deep-review [PR\|branch]` — categorized review with severities, nitpicks and committable suggestions; report only, never touches GitHub                                  |
| `pr-review`          | `/pr-review <PR>` — the same engine, then submits one real GitHub review (decision, summary, inline suggestions)                                                            |
| `reflect`            | Review recent conversations and maintain project, user, or toolkit skills from recurring friction                                                                          |
| `project-review`     | Review the whole project from relevant angles and suggest a fix chat for each confirmed finding, preserving model choices and carrying fixes through merge |
| `issue-run`          | `/issue-run <ref> [--review] [--no-watch] [--yes]` — sequences the issue workflows below with human gates between them                                                     |
| `new-repository`     | `/new-repository <name> [--private] [--adopt]` — repo settings, CI, semantic PR titles, release-please, Dependabot, CLAUDE.md, and the plugin pin with its auto-update workflow |
| `signaldb-observe`   | Instrument an app with OpenTelemetry and ship to SignalDB                                                                                                                   |

**Hooks**

| Event                      | What it does                                                                                                                                                   |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SessionStart` (Claude/Codex) or model-step `context` hook (OpenCode) | Injects `instructions/shared.md` plus host-specific guidance. Codex receives compact OpenAI model routing; Claude receives its workflow rules; OpenCode receives Zen and Go model routing. Disable with `TOOLKIT_INSTRUCTIONS_DISABLE=1` |
| `PostToolUse` (Edit/Write; Codex `apply_patch`; OpenCode `edit`/`write`/`patch`) | Nudges once per file when source changes with no test changed on the branch, and points at `test-strategy`/`writing-tests` on the first test edit. Claude state lives under `~/.claude/hooks/toolkit/tdd`; Codex under `${CODEX_HOME:-~/.codex}/hooks/toolkit/tdd`; OpenCode under `${XDG_STATE_HOME:-~/.local/state}/opencode/plugins/toolkit/tdd`. |
| `UserPromptSubmit` (Claude/Codex) or prompt hook (OpenCode) | Reminds to rebase when the branch has fallen behind the default branch, on every host. OpenCode keeps reminder state under `${XDG_STATE_HOME:-~/.local/state}/opencode/plugins/toolkit/rebase`. |

Knobs and off-switches are documented in the headers of `plugins/{common,oss,toolkit}/scripts/*.sh`.
Disable per repo with `.no-stack-nudge` / `.no-rebase-nudge` / `.no-format-hook` / `.no-tdd-nudge`.

**Workflows**

Composable leaves; `/issue-run` sequences them and stops for approval at every gate. Judgment steps run on `opus`, implementation and investigation on `sonnet`, and read-only fetches and scripted `gh` calls on `haiku`. Every leaf returns `refused: null` on success or a reason string for any early exit (budget floor, too small, unreproduced bug).

```mermaid
flowchart TD
    I([issue ref]) --> T[issue-triage]
    T --> G1{gate 1<br/>decision}
    G1 -->|close / duplicate / needs-info| R[issue-resolve]
    G1 -->|fix-stack| S[[openspec propose → /stack-execute]]
    G1 -->|fix-small, ≥50 lines| P[fix-plan]
    G1 -->|fix-small, tiny| F
    P --> G2{gate 2<br/>plan}
    G2 --> F[fix-small]
    F -->|refused / not ok| X([report, no PR])
    F -->|--review, ≥100 lines| A[adversarial-review]
    F --> G3{gate 3<br/>open PR?}
    A --> G3
    G3 --> O[pr-open]
    O --> W[pr-watch]
    W --> D([report])
```

| Workflow             | Question it answers                                                                                                                                                                                                                   | Agents             |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| `issue-triage`       | Is this issue real? Fetch, verify claims against HEAD (code, history, tracker, repro test in a worktree), size, propose a decision. No outward actions.                                                                               | 6                  |
| `issue-resolve`      | Apply a non-fix decision: comment, label, close / mark duplicate.                                                                                                                                                                     | 1                  |
| `fix-plan`           | What exactly changes? Files, the failing test, steps, risks, out-of-scope; a planning critic objects once. Refuses to shrink a stack into a PR.                                                                                       | 2–3                |
| `fix-small`          | Does the fix work? Worktree, TDD from the repro test, lint, simplify, semantic commits; a fresh-eyes verifier writes an independent test from the issue text and checks for test-gaming; one repair round. Refuses unreproduced bugs. | 2–4                |
| `adversarial-review` | Does it survive attack? 5 lenses → 3 refuters per finding (distinct angles) → majority survives → critic names gaps. Skipped under 100 lines.                                                                                         | ~31                |
| `code-review`        | What is wrong, and what would fix it? Nests `adversarial-review`, adds style nitpicks, a single-line committable suggestion per finding where one is safe, a severity-driven decision and a summary. Posts nothing.                   | ~35–40             |
| `pr-review-submit`   | Post the verdict: one atomic GitHub review — decision, summary, inline comments. Falls back to a comment-free review if GitHub rejects the line anchors, so the verdict survives.                                                     | 1                  |
| `pr-open`            | Is CI green? Draft PR with problem / approach / tests / risk / where to look, `Closes #N`; watch the newest run; fix a lint-only red once.                                                                                            | 2–4                |
| `pr-watch`           | Are reviewers satisfied? Per round: collect new threads → classify apply / push back once / escalate → one push, replies, resolves, re-request. Marks ready when nothing is left. Never merges.                                       | 3/round, ≤3 rounds |

```mermaid
flowchart LR
    subgraph issue-triage
        direction LR
        F1[fetch] --> C[code] & H[history] & K[tracker] & M[premise / repro]
        C & H & K & M --> D[decide<br/>opus]
    end
```

```mermaid
flowchart LR
    subgraph fix-small
        direction LR
        I1[implement<br/>worktree] --> V1[verify<br/>fresh eyes + independent test]
        V1 -->|problems| I2[repair] --> V2[verify #2]
    end
```

```mermaid
flowchart LR
    subgraph adversarial-review
        direction LR
        L1[correctness] & L2[security] & L3[concurrency] & L4[tests] & L5[spec drift] --> DD[dedupe + rank]
        DD --> R1[refute: unreachable?] & R2[refute: existing guard?] & R3[refute: reproduce?]
        R1 & R2 & R3 --> MJ{majority<br/>survives}
        MJ --> CR[critic: what was missed?]
    end
```

```mermaid
flowchart LR
    subgraph pr-watch
        direction LR
        CO[collect threads + CI] --> CL[classify<br/>opus]
        CL -->|apply| AP[fix, push once, reply, resolve]
        CL -->|push back| PB[reply with evidence, once]
        CL -->|escalate| ES[reply: needs a maintainer]
        AP & PB & ES --> RR[re-request review] --> CO
        RR -->|nothing left| RD[ready for review]
    end
```

Design rules are in `CLAUDE.md`; the evidence behind them (reproduce first, plan on the strong model, refute findings, independent verification, bounded rounds, draft-first PRs) is summarised in `docs/superpowers/specs/2026-08-28-issue-workflow-research.md`.

toolkit no longer has any freeform commands — `/issue` was replaced by `/issue-run`,
and the freeform `/pr-review` and `/issue-create` commands by the `pr-review`
(toolkit) and `issue-create` (oss) skills above.

## Keep plugins up to date in other repos

`actions/update-plugin` pins the marketplace in `.claude/settings.json` and
`.codex/config.toml` to the same commit, opens a PR, and enables auto-merge. It
creates missing marketplace entries and enables the bootstrap plugin lists.
Codex defaults to `common,oss`, independently of the `plugins` input; `toolkit`
remains a personal opt-in. Existing plugin choices and unrelated settings are preserved.
Drop this into `.github/workflows/update-claude-plugins.yml` in any repo:

```yaml
name: Update Claude plugins
on:
  schedule:
    - cron: "0 6 * * 1"
  workflow_dispatch:
permissions:
  contents: write
  pull-requests: write
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: cedricziel/claude-plugins/actions/update-plugin@275b2981d29e4953625b908037939f7e988fa1b4 # Codex support
        with:
          plugins: oss # enabled only when bootstrapping
          # token: ${{ secrets.PLUGIN_UPDATE_TOKEN }}
```

Auto-merge needs "Allow auto-merge" in the repo settings and at least one required
check on the base branch. PRs opened with the default `GITHUB_TOKEN` don't trigger
other workflows, so if checks are required, pass a PAT or GitHub App token as `token`.
It also adds `.claude/hooks/install-claude-plugins.sh` and registers it as a `SessionStart`
hook: in remote (cloud) sessions it installs the enabled plugins, since `settings.json`
alone doesn't do that there. Set `session-hook: "false"` to skip it; an existing script is never overwritten.
Codex uses a Git marketplace source with its `ref` pinned to the resolved commit.
Project config applies only in trusted projects; plugin hooks still require user
trust. See the [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference).
Set `codex-config: ""` to skip Codex, or use `codex-plugins` to choose its bootstrap
plugins. Gitignored configs are skipped independently; set `settings-file: ""`
for a Codex-only repository. The action does not install Codex
or modify user-level config.

Inputs: `marketplace`, `repo`, `plugins`, `ref`, `settings-file`, `codex-config`,
`codex-plugins`, `session-hook`, `token`, `merge-method`, `base`.

## Development

```
python3 -m pip install -r actions/update-plugin/requirements.txt
python3 -m unittest discover -s tests
python3 scripts/validate.py
claude --plugin-dir plugins/toolkit   # local smoke test
# OpenCode: point `plugins` in opencode.json at plugins/{common,oss,skills,toolkit}
```

## License

MIT. `common`'s `skills/unslop` and `oss`'s `skills/no-comments`, `skills/technical-writing` and `agents/comment-sicko` are vendored from pstack (© Lauren Tan, MIT — see its `LICENSE`).
