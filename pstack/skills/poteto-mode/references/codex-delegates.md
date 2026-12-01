# Codex role values in Claude Code

A role value in `~/.claude/rules/pstack-models.md` may name a Codex model:
`codex:<model-id> <effort>`, such as `codex:gpt-6.2-sol high`. The effort is
the last token, as for Claude values. In Claude Code the `Agent` tool cannot
run a Codex model, so a seat with a `codex:` value runs as a background
`codex exec` process (the Codex CLI) started with the `Bash` tool. Read this
file once per session, before the first spawn of a `codex:` seat. The skills'
steps, briefs, roles, fan-out counts and verdicts do not change. Only the
mechanics do.

In Codex (you have `spawn_agent`), drop the `codex:` prefix and pass the rest
as `spawn_agent`'s `model` and `reasoning_effort`. Ignore the rest of this file.

## Before the first Codex seat

1. Run `command -v codex && codex --version`. If it fails, the CLI is not
   installed. Run every `codex:` seat on the calling skill's default for that
   role, and say so once.
2. Make a run directory outside the repo, such as
   `<scratchpad>/codex/<skill>-<timestamp>/` (use the session scratchpad when
   one exists, else `mktemp -d`). Every brief, report and log of this run goes
   there, at absolute paths.
3. If the first seat fails with an unknown model or an unsupported reasoning
   effort, run that seat again on the role's default and say so. If only the
   effort is rejected, retry once with the nearest lower effort
   (`xhigh`, `high`, `medium`, `low`) and say so.

## The command

For a seat titled `<title>` (for example `worker-1`), write the brief to
`<run>/<title>.brief.md`, then start it with `Bash` and
`run_in_background: true`:

```sh
codex exec \
  -m <model-id> -c model_reasoning_effort='"<effort>"' \
  -s <sandbox> -C <workdir> [--add-dir <git-common-dir>] \
  --skip-git-repo-check \
  -o <run>/<title>.report.md \
  - < <run>/<title>.brief.md > <run>/<title>.log 2>&1
```

`codex exec` is non-interactive: it never asks for approval and exits when
the child finishes. Do not pass `--dangerously-bypass-approvals-and-sandbox`;
use the sandbox modes below.

## Spawning

| Skill says | For a `codex:` seat |
| --- | --- |
| an `Agent` call, a spawn, a subagent | one `codex exec` as above, the brief in `<title>.brief.md`. The child sees no parent history, as with `Agent` |
| `model` and `effort` | `-m` is the id after `codex:`. `model_reasoning_effort` is the effort. The poteto-mode Subagents rules for raising or lowering effort apply unchanged |
| `subagent_type: "pstack:poteto-agent"` or `"pstack:comment-sicko"` | start the brief file with the full text of `../../../agents/<name>.md` (resolved against this file's directory) without its frontmatter, then a line `---`, then the brief |
| `subagent_type: "general-purpose"` | nothing to add |
| `subagent_type: "Explore"`, research, review or judge seats | `-s read-only -C <repo>`. The brief already says "do not edit files". Check `git status` afterward as the skill says |
| a seat that edits files, `isolation: "worktree"` | create the worktree yourself first: `git worktree add <run>/<title>.wt -b <skill>/<title> HEAD`. Then `-s workspace-write -C <run>/<title>.wt --add-dir "$(git rev-parse --path-format=absolute --git-common-dir)"` so the child can commit (a worktree's index and refs live in the main repo's `.git`). The checkout starts at `HEAD` without uncommitted edits. When a skill copies uncommitted changes into each worktree, write `git diff HEAD` to `<run>/uncommitted.patch` and start the brief with "first run `git apply <path>`". Remove the worktree with `git worktree remove` once its branch is merged or discarded |
| an edit seat that must share the current checkout | `-s workspace-write -C <repo>`, only when the skill says to omit isolation |
| a brief that needs the network (installs, fetches) | add `-c sandbox_workspace_write.network_access=true`. Leave it off otherwise |
| background by default | `Bash` with `run_in_background: true`. Start all of a step's seats, Claude `Agent` calls and Codex processes, in one message before you wait on any. You are notified when each process exits. Do not poll with `sleep`, Monitor or by reading the log |
| an output path in the brief | give an absolute path. A worktree child writes inside its own checkout, so tell it to report the absolute path of every file it wrote |
| resume or follow up a subagent | a new `codex exec` with a consolidated brief, per poteto-mode's fresh-subagents rule |
| a stop or hold order | `TaskStop` on that background `Bash` task |

## MCP-dependent briefs

A Codex child loads the MCP servers in `~/.codex/config.toml`, not this
session's. When a brief depends on an MCP server (a `why` investigator that
owns one, a `reflect` reviewer that looks up tickets or traces), add to the
brief: "If you cannot call `<server>`'s tools, stop and reply
`MCP unavailable: <server>`." On that reply, run the seat again on the role's
default and say so.

## Families and judges

For the **arena** skill's family rules, a `codex:` entry's family is its model
id. Two different Codex ids keep a panel diverse. In Claude Code the parent is
a Claude model, so a `codex:` entry is never from the parent's family and can
always judge.

## Reports

A child's final reply is in `<run>/<title>.report.md`. A non-zero exit or a
missing or empty report is a dropout: read the tail of `<title>.log` for the
cause, then follow the skill's dropout rule. You own a report as you own an
`Agent` report: review the diff or the files it names, and write your own
summary.
