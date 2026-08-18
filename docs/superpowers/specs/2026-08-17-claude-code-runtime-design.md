# Claude Code Runtime Support

## Goal

Let a Happy Machine agent profile select `claude-code` as its runtime, so its tasks launch the Claude Code CLI (`claude`) instead of Codex, authenticated through the user's local subscription login rather than an API key. Reuse the existing Orca terminal-control adapter unchanged except for the launched command; this is not a new executor.

## Scope

Per-agent-profile runtime selection, matching the direction already stated in `README.md`'s "Current integrations and direction" section. `executor.type` stays `orca`-only; only the *runtime launched inside the Orca terminal* becomes selectable.

## Config schema

`happy-machine.yaml` agent profiles gain an optional `runtime` field:

```yaml
agents:
  writer:
    instructions: agents/writer.md
    model: model-id
    runtime: claude-code   # optional; "codex" | "claude-code"; default: codex
```

- Omitting `runtime` preserves current behavior exactly (`codex`).
- `runtime` has no per-state or per-task override in this iteration — it is fixed per agent profile, like `instructions`.

## Contract changes

- `AgentDefinition` (`src/ports/project-definitions.ts`) gains `runtime: "codex" | "claude-code"`.
- `TaskLaunch` (`src/ports/task-executor.ts`) gains `runtime: "codex" | "claude-code"`, populated in `execute-workflow.ts` from `work.agent.runtime` alongside the existing `model: work.agent.model` assignment.

## Orca adapter changes

`orca-task-executor.ts` currently launches the constant terminal command `"codex"`. Replace it with a lookup from `launch.runtime` to a binary name:

- `codex` → `process.env.CODEX_CLI_COMMAND || "codex"`
- `claude-code` → `process.env.CLAUDE_CODE_CLI_COMMAND || "claude"`

This mirrors the existing `ORCA_CLI_COMMAND` override pattern and keeps the fake-CLI test convention usable for both runtimes. No other part of the adapter changes: terminal create/send/show/read/close, the 8s startup delay, recovery, cancellation, reconciliation, and transcript draining are runtime-agnostic already.

As with Codex today, `TaskLaunch.model` is still not passed as a CLI flag for `claude-code`; the user's local `claude` configuration controls model, permissions, and sandbox behavior. This keeps both runtimes symmetric and preserves the existing non-goal documented for the Orca adapter.

## Authentication

Claude Code's subscription (OAuth) login is used automatically: the adapter spawns `claude` with `env: process.env` and injects no secret. As long as the user has run `claude login` locally and has not set `ANTHROPIC_API_KEY` in that environment, the subscription session is what authenticates. This requires no code — it is a documented prerequisite, consistent with the product invariant that Happy Machine never persists secret values into a run snapshot.

## Non-goal: unattended permission prompts

Claude Code will block on an interactive permission prompt on first tool use unless the user's local Claude Code configuration already permits non-interactive operation (for example, a permission mode set in `.claude/settings.json`). Happy Machine cannot answer TUI prompts. This is documented as a prerequisite, the same limitation Codex already has via its own sandbox/approval configuration. Happy Machine does not bake in a bypass flag (such as `--dangerously-skip-permissions`); that remains an explicit user choice made in their own Claude Code configuration.

## Validation

Definition validation (`docs/PRODUCT.md` §9) gains: an unknown agent `runtime` value is rejected, using the same closed-schema-key pattern already used for `instructions`/`model`.

## Documentation

- `README.md`: update "Current integrations and direction" and "Requirements" to describe `runtime: claude-code`, the `claude` CLI + subscription-login prerequisite, and `CLAUDE_CODE_CLI_COMMAND`.
- `docs/PRODUCT.md` §4.2 (Agent) and §7 (config contract/example) gain the `runtime` field; §9 gains the unknown-runtime validation rule.

## Testing

- `tests/orca-task-executor.test.ts` / `tests/fixtures/fake-orca.mjs`: assert `claude-code` resolves to `--command claude`, and that omitting `runtime` still resolves to `--command codex`.
- `tests/project-definitions.test.ts`: parsing and validation of `runtime` — valid values, default, rejection of unknown values.
- `tests/execute-workflow.test.ts`: `TaskLaunch.runtime` is threaded through correctly for a `claude-code` agent.
- `tests/readme-examples.test.ts`: update if it executes README config snippets containing agent definitions.

## Out of scope

- A direct (non-Orca) executor that spawns `claude` as a child process itself.
- Per-state or per-task runtime overrides.
- Passing `model` through to the `claude` CLI as a flag.
- Baking in any permission/sandbox bypass flag.
