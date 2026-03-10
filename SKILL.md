---
name: coder-swarm
description: Orchestrate Codex, Claude Code, or Gemini coding agents in isolated git worktrees with tmux tracking, PR/CI monitoring, and cleanup. Use when spawning parallel coding tasks, steering long-running coding sessions, or checking status of agent-run branches.
---

# Coding Swarm Orchestrator

Use this skill to run coding agents safely with worktree isolation.

## Commands

- Spawn task:
  - `scripts/swarm-spawn.sh --task "..." --repo /abs/path --agent codex|claude|gemini [--host auto|local|mac-mini|beelink2] [--watchers '[{"type":"session","sessionKey":"..."}]'] [--target-upstream]`
- Check tasks:
  - `scripts/swarm-check.sh [--verbose] [--notify]`
- Cleanup:
  - `scripts/swarm-cleanup.sh <task-id> [--force]`

## Guardrails

- `--repo` is required (no implicit default repo).
- Work always runs in a new git worktree + branch.
- No destructive git operations by default.
- **PR targeting defaults to origin (fork), not upstream.** Pass `--target-upstream` or set `SWARM_PR_TARGET=upstream` only to explicitly target upstream. If upstream remote is `openclaw/openclaw` and `--target-upstream` is not set, spawn will hard-error to prevent accidental upstream PRs.
- If PR is not possible, task is marked complete with a reason.

## Watcher Notifications

Tasks support an optional `watchers` list. Watchers are notified when a PR is created and when the task completes (done/failed/cleaned).

**Watcher schema:**
```json
[{"type": "session", "sessionKey": "agent:gilfoyle:discord:channel:1234"}]
```

**Set watchers on spawn:**
```bash
scripts/swarm-spawn.sh --task "..." --repo /abs/path \
  --watchers '[{"type":"session","sessionKey":"agent:gilfoyle:discord:channel:1476975040150114366"}]'
```

**Events fired (idempotent):**
- `prCreated` — fired once when task.pr is first set
- `completed` — fired once on done/failed/cleaned

Notification state is tracked in the registry as `notified.prCreated` and `notified.completed` to prevent duplicate pings.

**Via gateway swarm.spawn method:** pass `watchers` array in the payload.

## Operational Notes

- Task registry: `~/.openclaw/agent-tasks.json`
- Use `tmux` to steer running sessions.
- Keep merge as human-in-the-loop unless user explicitly asks for auto-merge workflows.
- **Long prompts are safe:** The task prompt is written to `.agent-task.md` in the worktree; the agent gets a short "Read .agent-task.md" prompt via tmux. This avoids tmux send-keys buffer truncation.
- Multiline `--task` arguments are supported. For very long specs, `--task-file /path/to/spec.md` also works.
- **PRs always target fork (origin) by default.** See Guardrails above.
