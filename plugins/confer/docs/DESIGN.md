# Design

Confer has commands to plan, review, and answer a question, and none to build. It is a mod that
uses native events only. Under some managed settings, a user plugin's `classic.*` events and
`skill.prompt` are skipped, but mods still load and native events still run.

## The two sides

- Codex runs as a second harness, through `codex exec --json`. Running a GPT model as a Claude Code
  subagent through a proxy such as LiteLLM was considered and declined.
- The Claude side runs as a subagent, so its model and effort can differ from the session's.
  Its tools are `Read`, `Grep`, `Glob`, and `mcp__confer__git`, which runs read-only git commands.
  It has no Bash because it may read a hostile branch, and Bash is not sandboxed on macOS.
- The session that runs the rounds makes the `Agent` call for the Claude side, and the mod rewrites
  it in `agent.spawn`. A hook cannot wait for a subagent within its 10 s budget, and an `Agent`
  call made by a plugin is refused. `$.agent.spawn` takes no effort, so one reviewer agent type is
  registered per effort, `reviewer-low` through `reviewer-max`.
- The model and effort for both sides come from the run's tier ([references/tiers.md](../references/tiers.md)).
  The Claude model and effort and the Codex model for each tier are plugin settings. Codex has no
  model aliases and passes the model id to its provider as given. The provider is set in Codex's
  config, never by Confer.
- By default, Fable runs the Claude side at the critical tier, at high, and at the escalation tier,
  at xhigh. On FrontierCode 2.0 in the 2026-11-09 launch post, Fable 5.2 scored 45.3% at high for
  $6.72 a task, against 43.4% for $5.18 for Opus 5.5 at xhigh. At max it scored below its xhigh
  for about three times the cost, so it is not run at max at any tier by default.
- About half the cost of the Claude side's first round is output tokens, and under a fifth is cached
  input read again. On 2026-12-05, three changes were each measured once against a baseline on a
  30-file change in a large monorepo, at the critical tier, with costs summed from the reviewer's
  transcript. The baseline round cost $6.69 in 13.8 minutes, $3.07 of it output. With the diff in
  the prompt, it cost $6.99, so the diff is still read through the Git tool. When the reviewer was told
  in the review brief to give each Grep a path and a `head_limit` and to read a file once, the
  round cost $5.12, with 75K characters of Grep results against 117K, so that sentence was kept. At medium
  effort it cost $3.55 in 6.3 minutes, but the one medium finding of the baseline was not raised,
  so the critical tier stays at high. None of the three can be ranked from the review
  eval: at the critical tier, 20 of 22 planted defects were found with the baseline and with the
  brief sentence, and 22 at medium effort.
- By default, Codex runs `gpt-6.2-sol` at the routine and complex tiers and `gpt-6.3-astra` at the
  critical and escalation tiers. In the review eval at the critical tier on 2026-12-12,
  `gpt-6.3-astra` and `gpt-6.2-astra` each found 19 of the 21 planted defects in the 11 cases, with
  no failed or partial run, for $5.33 and $5.74 of Codex usage. In the review eval on 2026-11-25,
  `gpt-6.2-sol` and `gpt-6.2-astra` each found all seven planted defects at their tiers with no
  failed or partial run, as `gpt-6.1-sol` and `gpt-6-astra` did, so the models are not ranked by
  that eval. Developers report that `gpt-6.2-astra` stops early on a
  long task, but at the critical tier on the 25-file `warehouse-sync` case each model raised all
  six planted defects in its first round, including the five in the last files of the diff.
- Claude Code resolves a model alias through its `ANTHROPIC_DEFAULT_*_MODEL` pin, for a reviewer
  spawn and for `$.model.complete` alike, so Confer passes the alias as is.
- Where a tier's Claude model is the `fable` alias, Confer sends a one-line completion to that alias
  before the run. Where that call is refused by the engine or answered with a 404, the run falls
  back to Opus one effort level up. Which Fable answers is not visible to that check, so an account
  served an older Fable is set to Opus in the settings instead. A model set with `--claude-model` is
  never checked.
- Each default model is the newest one at the release, and an account that is not served a default
  is set per tier in the model settings. Codex has no such check: an unserved id ends the attempt
  with "The '<id>' model is not supported", and Confer adds the name of the tier's Codex model
  setting to that error. An automatic fallback list was designed and declined on 2026-12-12 as more
  code than one setting change per release is worth.
- Fable usage is not reported to a hook: `$.session.usage()` returned only a `seven_day` window
  on 2026-11-13, even after a Fable call. The desktop app's `get_usage` tool reports it, so the
  conductor passes it as `fableUsedPercent`. At 80% or more, every Fable tier but escalation falls
  back to Opus with no check. An escalation run is started only at the user's request, so it still
  runs on Fable.
- Each side starts a fresh session every round.
- Confer checks `codex --version` against a minimum before a run starts.

## Rounds

- Each side agrees with or disputes every open point, or withdraws one of its own, with evidence.
  Each side sees the other's reply verbatim.
- The rulings are kept in one `state.json` per run. Consensus and the early stop are computed from
  that file, never judged by the session that runs the rounds.
- Codex runs inside the round's tool call, where nothing else is shown until the call returns. Each
  reviewer's start and end is written with `$.ui.log`, a transcript line the model does not see,
  which reaches a headless run as a `ui_log` message.
- Tokens and estimated cost for both sides are reported for each run, with no budget cap.
- A review starts with the settled findings of earlier complete reviews of the same base commit,
  read from their `state.json` files at `review_start` and listed in both briefs. A withdrawn or
  refuted finding is listed with the reason, and is raised again only with new evidence. An agreed or
  confirmed finding is listed as a known defect, which a reviewer reports again where the tree still
  has it and disputes only with evidence that the tree no longer has it. Four reviews of one branch
  on 2026-11-25 and 2026-11-26 each settled the same three points again. Runs are matched by base
  commit alone: a commit is in one repository's history, so a review from another worktree matches
  with no path compared. A rebased branch has a new base and starts with no earlier findings, as
  does a review of an uncommitted change after a commit, since its base is `HEAD`. Earlier findings
  are available for as long as the run directory is, a week after the run ended. Only the first
  review's findings are listed, without those a fix review fixed, and the newest runs are kept up
  to 64,000 characters. None are listed for a checkout on Windows, where Codex has no sandbox and
  an earlier review of someone else's code would arrive without the consent question. A repeat of
  the third of the four reviews, given the first two, ended in three rounds with no dispute and no
  probe, against five rounds, eight disputes, and three probes, and its reviewers cost $3.46
  against $12.20.
- After round one of a review, a new finding is taken only at high or medium severity. A new
  finding needs one more round from both sides, and in four reviews on Confer 0.19.0, seven of the
  eight findings raised in rounds two and three were low; one run's fourth round cost $2.65 for two
  of them. A new low finding is dropped from the reply rather than failing it, and is listed in the
  report's `droppedLow` as not ruled on. In a fix review, a low finding is kept when it has `of`,
  since a fix outcome is computed from it, or `preexisting`, since it needs no ruling. In a plan
  review, every new point is kept.
- In `/confer:ask`, each side answers in the first round without seeing the other's answer, and the
  session only relays. A draft to critique, or one side critiquing the other's first answer, anchors
  both on its framing. `/confer:plan` starts from the session's draft, since only that session can
  interview the user.

## Robustness

- A run is built to survive timeouts, interrupts, errors, and the runs of other sessions on the
  same machine, which share `~/.claude/tmp/confer` and a repo's worktree list. After any failure,
  the next run can still start.
- Each hook call is limited to 10 s of the hook's own time. `$.clock` waits count toward it, but
  process and file calls do not. Past it, the engine answers the call with no result. No hook
  waits on the clock: a worktree that cannot be removed is left for a later cleanup instead of
  being retried after a wait.
- Each start first cleans up after runs that ended in any session. A worktree locked by a killed
  `git worktree add` is removed with `--force` twice, and a directory that Git lists as prunable is
  deleted.

## Isolation

- Run files are kept under `~/.claude/tmp/confer/<run>/`, outside the checkout, and never
  versioned. A folder under review that contains that directory is refused.
- Where the OS does not enforce read-only, Codex runs in a detached worktree, so the checkout is
  never changed by a stray write. For a very large monorepo, the worktree can be turned off with
  the `worktree` setting. Codex's `--worktree` is not used: on 0.167, `git status --short` inside
  it showed none of a scratch repo's uncommitted or untracked changes, and the worktree was left on
  disk after exit.
- Two runs given the same `--findings` path can both write it, since the path is checked and then
  written, and `$.fs` has no exclusive create. A process per write would close the race, but
  PowerShell took 400 to 476 ms of the 1.5 s `session.end` chain, which would put each unattended
  Windows run's state save at risk.

## Codex constraints

- On Windows, Codex 0.167 refuses every command in its `read-only` sandbox, reads included. This
  was checked again on 0.167.1, with and without the `windows_sandbox_service` feature, which is
  under development there. Codex runs there with `--approve-for-me`, under which writes are possible: a file was created through `apply_patch` in
  a probe. `codex exec resume` has no `--approve-for-me` on 0.167, so a Codex session is never
  resumed. A PR, a branch of another remote or one that tracks a pull request, and a commit that no
  branch of `origin` or of the clone contains are reviewed there only after the user agrees in a
  question from `review_start`, which is not a tool input that the session could set for itself. A
  PR fetched into a local branch with no upstream is still taken for local work.
- On a Responses provider other than OpenAI, `--output-schema` with streaming and tools lost the
  function-call event, and the verdict arrived as plain text. Confer doesn't pass
  `--output-schema`, and validates Codex's output.
