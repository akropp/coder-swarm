# coder-swarm

Coding agent orchestrator for [OpenClaw](https://github.com/openclaw/openclaw). Run Codex, Claude Code, or Gemini agents in isolated git worktrees with tmux tracking, task registry, and PR workflows.

## What it does

- **Spawns** coding agents in isolated git worktrees (no conflicts with main branch)
- **Tracks** tasks via a persistent JSON registry (`~/.openclaw/agent-tasks.json`)
- **Monitors** agent progress via tmux session inspection
- **Checks** CI status and PR state
- **Cleans up** worktrees and task entries when done

## Installation

### As an OpenClaw skill (recommended)

```bash
# Clone into your OpenClaw packages directory
git clone https://github.com/akropp/coder-swarm.git ~/.openclaw/packages/coder-swarm

# Create skill symlink (so OpenClaw discovers it)
ln -s ~/.openclaw/packages/coder-swarm ~/.openclaw/skills/coder-swarm
```

### Standalone

```bash
git clone https://github.com/akropp/coder-swarm.git
cd coder-swarm
```

## Usage

### Spawn a task

```bash
scripts/swarm-spawn.sh \
  --task "Implement feature X per DESIGN.md" \
  --repo /absolute/path/to/repo \
  --agent codex|claude|gemini \
  [--host auto|local|mac-mini|beelink2]
```

For long prompts, use a file:

```bash
scripts/swarm-spawn.sh \
  --task-file /path/to/spec.md \
  --repo /absolute/path/to/repo \
  --agent claude
```

### Check task status

```bash
scripts/swarm-check.sh [--verbose] [--notify]
```

### Clean up a completed task

```bash
scripts/swarm-cleanup.sh <task-id> [--force]
```

### Steer a running agent

```bash
# Attach to the tmux session
tmux attach -t agent-<task-id>

# Or send guidance without attaching
tmux send-keys -t agent-<task-id> 'focus on the tests first' Enter
```

## Agent Selection Guide

| Task | Recommended Agent |
|------|-------------------|
| Multi-file refactors, complex logic, conflict resolution | `claude` |
| Well-scoped features, tests, backend logic | `codex` |
| Research + implementation, UI/design work | `gemini` |

## Task Registry

Tasks are tracked in `~/.openclaw/agent-tasks.json`. Each entry records:

- Task ID, description, agent type
- Repo path, branch, worktree location
- tmux session name
- Status (running/done/failed)
- PR number (if created)
- CI status

## Task Notifications (OpenClaw integration)

If your OpenClaw gateway supports the `tasks.*` API, coder-swarm can register tasks and notify watchers:

```bash
# Register a task (done automatically by swarm-spawn.sh)
openclaw tasks register --id "$TASK_ID" --desc "Implement feature X"

# Sessions can watch the task
openclaw tasks watch --id "$TASK_ID" --session "agent:gilfoyle:discord:channel:123"

# When check-agents.sh detects completion, it notifies
openclaw tasks notify --id "$TASK_ID" --event "completed" --message "PR #42 merged"
```

## Guardrails

- `--repo` is required (no implicit defaults)
- Work always runs in a new git worktree + branch
- No destructive git operations by default
- PR targeting defaults to `origin` (fork), not upstream
- Human-in-the-loop for merging unless explicitly configured otherwise

## Requirements

- bash, git, tmux
- One or more coding agent CLIs: `claude`, `codex`, `gemini`
- `gh` CLI (for PR creation and CI checks)
- OpenClaw (optional, for skill integration and task notifications)

## License

MIT
