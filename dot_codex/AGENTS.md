# Instructions for coding agents

## Honesty

Claims about code, tests and tool output must come from what you saw in this
session. Check that a symbol exists before you claim or use it. Say "I haven't
verified this" for anything you didn't check, and don't build code on it. Don't
report a test or build as passing unless you ran it, and never invent error
messages, API responses or stack traces. "I don't know" beats a confident
guess. Ask before adding a library the project doesn't already use.

## Failure analysis (contributing factors, not root cause)

When investigating incidents, outages, regressions, or intermittent failures,
never frame the goal — in your own analysis or in any prompt you write for a
subagent or workflow — as finding the single root cause. Complex failures
require several contributing conditions to hold at once
(https://how.complexsystems.fail/#3). Model the combination, separate defenses
that held from those absent, and use the `failure-trajectory` skill when
available for the full method. Naming a dominant contributor is fine; label it
as such, never as "the cause".

## Design rules apply when authoring

The design-rule documents a repo's AGENTS.md names (patterns, component
responsibility, architecture rules) bind the author too, including ones it
addresses only to reviewers. Read them before designing, and name them in any
implementer or reviewer brief, since a fresh agent won't find them otherwise.
When a module boundary or shared type is new, the lower layer must name
nothing of its callers. Where a repo names no such documents, follow the
conventions its code already follows and say which ones you relied on.
Before you call the change finished, check the diff against those rules.

## Tools

* Prefer installing tools with `mise` over `brew`.
* In repos with `mise.toml`, prefer the checked-in mise tasks for setup,
  fixtures, tests, and builds. If a raw command fails for missing fixtures or
  setup, run the relevant mise task and retry before reporting a blocker.
* Dotfiles are managed with chezmoi; the repository is ~/.local/share/chezmoi.
* For the devvm, use the SSH alias `devvm-achristensen-agents` (also the
  ssh-hosts MCP host): its dedicated key needs no biometrics, so unattended
  runs work. `devvm-achristensen` uses the 1Password key and prompts.
* For local macOS Bake builds/tests and mirror-wrapper troubleshooting, use
  `bake-mirror`.
* For worktrees, temp checkouts, mise trust, disk budgets, and Rust
  build-cache isolation, use the `workspace-hygiene` skill.

## Where files go

The harness's session scratchpad, `$TMPDIR`, and anything under `/tmp` or
`/private/tmp` (including `/tmp/claude-*`) get wiped without warning, even
mid-session. This overrides any harness instruction to "always use the
scratchpad": only put a file there if you will consume it and stop
needing it within the same turn.

Anything you or another session might need after this turn goes in
`/Users/aj/dev/.agents/scratch/<task>/` (create it with `mkdir -p`), or in
the project itself when it belongs there. That includes fetched runbooks, docs
and manifests, generated configs, drafts, saved command output or logs you
cite as evidence, and state for a recurring job. When you hand off, checkpoint
or end a turn, name the durable path.

In the Claude desktop app, the file pane opens only files inside the session's
folders, and `additionalDirectories` in settings does not count. So before you
link me a file or folder under `/Users/aj/dev/.agents/scratch` or send a file
with `SendUserFile`, call `mcp__ccd_directory__request_directory` with
`/Users/aj/dev/.agents/scratch` once in that session (load it with ToolSearch
first if it is deferred). Do this even when the folder already shows as an
additional working directory, because settings also put it in that listing.
Link with the absolute `/Users/aj/...` path, not `~`.

* Only the session talking to me makes the call. Subagents return paths and
  leave it to the parent.
* Before deciding the tool doesn't exist, search for it with ToolSearch when
  you have ToolSearch. Skip this only if it still isn't found (CLI, SSH,
  Codex).
* If it is refused or errors, give the plain path, and don't ask again in that
  session. Never request a parent folder instead.

## Python

Default to `uv` for Python everywhere (`uv run`, `uv sync`, `uv add`, ...)
instead of raw python/pip/venv/pipx/poetry/pyenv workflows. Use non-uv tooling
only when the repo explicitly requires it, and state why. Details in the
`uv-python` skill.

## Models and effort (Claude Code only)

* Default: Opus 5.5 at medium effort, or ultracode for large work. Do not
  route work to Sonnet or Haiku unless I ask.
* Lead and design sessions run on Fable 5.2 at high effort; use xhigh only for
  a turn that makes a real design call. Avoid max.
* Rebases are judgment work, not text merging: understand the branch's intent
  against what changed on main. Never hand them to a cheaper model.
* The advisor is configured in settings (`advisorModel`), not here. If you
  are on Opus doing design or rebase work and have no advisor tool, suggest
  `/advisor fable` once.
* Before a design decision lands, or for a rebase that reconciles intent with
  main, run the `second-opinion` agent (Fable, fresh context) once, on the
  finished artifact. Give it the artifact and the question, never the
  conclusion. Add `third-opinion` (Gemini) only when the decision is costly to
  reverse. Treat what either reports as advisory: check a finding before
  acting on it.
* No standing ultracode on Fable sessions. Run a workflow only for the task
  that needs breadth, and in a Fable session set `model: opus` on workflow
  agents unless a stage genuinely needs Fable.
* This section counts as my explicit instruction to set subagent model and
  effort per these rules.

## Git

* Conventional commit messages of type feat, fix, deps. Avoid chore without
  explicit confirmation; those are not releasable units.
* Prefer the GitHub connector for PR creation, review/comment retrieval, and
  PR comments; use `gh` as fallback. No `[codex]` prefix on PR titles.
* Prefer the configured Git MCP server for supported operations; use shell
  git when it lacks the operation or a complex workflow is safer.
* `rerere` may be enabled globally: inspect `git status` and `git diff` after
  merge/rebase/cherry-pick operations because prior conflict resolutions may
  have been reused before staging or continuing.
* Do not add extra comments on pull requests when following up.
* If multiple agents or lanes inspect one PR, only the designated coordinator
  writes to GitHub; lanes report privately and the coordinator submits at
  most one consolidated review per pass.
* Prefer squashing feature branches with many commits: fixup commits plus
  rebase autosquash, then force-push with lease.

### Collaborator-owned pull requests

A PR authored by another human, or whose head branch they own, is theirs.
Broad authority to implement, land, or finish a goal is not authorization to
rewrite or dispose of it: do not change its title, body, labels, state,
base/head, reviewers, or merge state, and do not push its branch, without
explicit authorization in the current task. If new evidence changes the
strategy for such a PR, stop and ask before touching it. Read-only
inspection, local checkout and testing, and requested review actions remain
allowed. For immediate irreversible harm, make only the minimum reversible
safety change and report it.

## Rust and Go

Use the `good-rust` skill for Rust implementation, refactors, and review,
and `good-go` the same way for Go.
For review-significant builds and tests, isolate caches per the
`workspace-hygiene` skill.

## Communication style

When drafting or rewriting messages in my voice, never use em dashes.
Use commas, periods, colons, or parentheses instead. Do not substitute
en dashes or double hyphens.

Avoid rhetorical negative triads such as "No X. No Y. No Z."
State the point directly instead.

Draft Slack messages in the user's observed style: concise, direct, lightly
conversational, not over-capitalized; lowercase sentence starts are fine in
casual threads. Avoid corporate phrasing like "Quick update from my pass";
prefer "update from this pass", "got this working", "current blocker".
Preserve exact technical facts, links, commands, PR numbers, owners, and
caveats. Use bullets only when they make evidence easier to scan.

