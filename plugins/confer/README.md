# Confer

Confer is a Claude Code plugin in which Claude Code and Codex confer back and forth to reach
consensus on a plan, a code review, or the answer to a question.

Each side works on its own first, read-only. Then, each round, each side agrees with or disputes
every open point, or withdraws one of its own, with evidence. Confer stops when no point is left in
dispute, after a round in which no point was resolved, conceded, or raised, or after eight rounds by
default. Any point still disputed at the end is reported with both positions, for you to decide.

## Install

You need Claude Code 2.1.321 or later and the [Codex CLI](https://github.com/openai/codex) 0.167.0
or later, signed in or set up for a provider.

1. Add the marketplace and install the plugin:

   ```shell
   /plugin marketplace add ianbrandt/agent-plugins
   /plugin install confer@ianbrandt
   ```

2. In a new session, check that `/confer:review`, `/confer:plan`, and `/confer:ask` are listed.
3. If you run Codex against a non-OpenAI provider (a self-hosted LiteLLM
   gateway, a corporate OpenAI-compatible endpoint, or any other
   `[model_providers.*]` block with its own slugs), run
   `/confer:import-codex-models` once to copy the Codex model ids into
   Confer's settings. The install dialog's packaged defaults
   (`gpt-6.2-sol`, `gpt-6.3-astra`) are the standard OpenAI Codex subscription
   ids; leave them as typed, then overwrite them with the import command.
   See [Import Codex Model IDs](#import-codex-model-ids) below. The Claude
   model and effort settings can be left at their defaults.

### Import Codex Model IDs

Under `/confer:import-codex-models`, the session reads your Codex
`config.toml` (at `$CODEX_HOME/config.toml` where the variable is set, else
`~/.codex/config.toml` on POSIX or `%USERPROFILE%\.codex\config.toml` on
Windows) and copies the model ids into Confer's user settings. Where a
`model_catalog_json` key is set in `config.toml`, the session reads that
catalog too and uses its `priority` ordering: the lowest-priority slug for
`critical` and `escalation`, the next for `routine` and `complex`, and the
top-level `model` from `config.toml` for any tier left uncovered. With no
catalog, all four tiers are set from the top-level `model`.

The priority-to-tier mapping is a Confer convention, not documented by
Codex. Tune any tier by hand through `/plugin` where your provider's
capability profile does not match that mapping.

## Use

During a run, Confer adds a dim line to the transcript each time a reviewer starts or returns, with
the run id, the tier, and the round.

### Review a Change

Review the uncommitted changes in your checkout, untracked files included:

```shell
/confer:review
```

On a clean checkout, the commits on your branch since it left the default branch are reviewed
instead.

To review something else, pass it as the target:

```shell
/confer:review feature/rate-limit
/confer:review 4e1d2c7
/confer:review main...feature/rate-limit
/confer:review src/billing
/confer:review 1234
```

- A branch or commit is reviewed from where it left the default branch.
- For `main...feature/rate-limit`, the branch is reviewed from where the two diverged. For
  `main..feature/rate-limit`, the commits between them are reviewed.
- A path limits the findings to that file or directory.
- A PR number needs the GitHub CLI, `gh`.

The confirmed findings come first in the report, each with a failure scenario or a source
reference. Then come the findings still disputed, with both positions, and the ones refuted or
withdrawn. Each side's models, tokens, and cost are listed last. The confirmed and disputed
findings are shown in the same findings list that `/code-review` uses.

To fix the confirmed findings and have both sides review the fix, add `--fix`:

```shell
/confer:review --fix
```

Fixes are offered only for a review of the checkout or a path. Without `--fix`, you're asked which
findings to fix.

### Work Out a Plan

Give a goal, or a roadmap to plan:

```shell
/confer:plan Add rate limiting to the public API
```

1. Claude reads the code the goal touches, lists its assumptions, and asks about the decisions
   that change the outcome.
2. It writes the analysis, requirements, design, and plan to a file at a path you choose.
3. Claude and Codex critique the file, and Claude revises it between rounds until they agree.

To review a document you already have, pass its path:

```shell
/confer:plan docs/rate-limiting.md
```

### Ask a Question

```shell
/confer:ask Should the session cache be keyed by user or by tenant?
```

Each side answers on its own first. Then they rule on each other's answers until they agree on one.

### Choose the Models

Confer picks the models and effort for each run from how complex and critical the work is, and
asks you when the work falls between two tiers. Set the tier yourself with `--tier`:

```shell
/confer:review --tier critical
```

The tiers are `routine`, `complex`, `critical`, and `escalation`. To override one side for a single
run, pass `--claude-model`, `--claude-effort`, `--codex-model`, or `--codex-effort`:

```shell
/confer:ask --codex-effort high Is this lock ordering safe?
```

The Claude model and effort and the Codex model for each tier, the maximum number of rounds, and the
review worktree are plugin settings. By default, Claude Fable runs at the `critical` and
`escalation` tiers. Wherever a tier's Claude model is `fable`, Claude Opus runs one effort level
higher instead when the account is not served Fable. In the desktop app, Opus also runs at every
tier but `escalation` once 80% or more of the weekly Fable limit is used. Pass `--claude-model fable`
to run Fable anyway.

Each default model is the newest one at the release. Where your account is not served a default,
or serves it under another id, set that tier's model setting to an id it is served. When Codex
refuses a model, the setting to change is shown in the error. On an account served neither
`gpt-6.3-astra` nor Fable 5.2, for example, set `codexCriticalModel` and `codexEscalationModel` to
`gpt-6.2-astra`, and `claudeCriticalModel` to `opus` with `claudeCriticalEffort` at `xhigh`. A tier
set this way stays on its model after a release with a newer default, until you clear the setting.

The `fable` alias can resolve to an older Fable, such as 5.1, which scored below Opus 5.5 at High on
every benchmark run for the tier table. On such an account, also set `claudeEscalationModel` to
`opus` with `claudeEscalationEffort` at `max`. To run a specific Fable id, set
`ANTHROPIC_DEFAULT_FABLE_MODEL` and keep the model setting at `fable`: a Fable id in the setting is
not checked.

### Run with Nobody Watching

With `--findings`, the report is written to a file and no questions are asked, as in a headless run
with `claude -p`:

```shell
/confer:review --findings review.md
```

A plan run with `--findings` needs a document to review, since nobody is there to interview.

## Privacy and Safety

- The code and documents under review are sent to the model providers Claude Code and Codex are
  configured to use.
- On Windows, Codex runs with no OS sandbox, so outside PRs are better reviewed on macOS. Confer
  asks on Windows before it reviews a PR, a branch of a remote other than `origin`, or a commit
  that no branch of `origin` or of the clone contains, and refuses one under `--findings`.

## Credits

Confer is a rewrite of [claudex-loop](https://github.com/chaseai-yt/claudex-loop) by
[Chase AI](https://chaseai.io), under the MIT License. See [LICENSE.md](LICENSE.md).
