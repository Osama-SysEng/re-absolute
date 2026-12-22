# Agents — integration adapters

RE Absolute is skill-first: the universal contract is `SKILL.md` + `AGENTS.md` + `re-absolute.md`. These adapters adapt that contract to common desktop/agent file conventions. File names/paths vary by agent version; check your agent’s current docs.

| Agent/integration | Use this | Notes |
|---|---|---|
| Claude Code | `claude-code/CLAUDE.md` | Put it as `CLAUDE.md` in the project, or reference the repo file. |
| Cursor | `cursor/re-absolute.mdc` | Copy into `.cursor/rules/` (or use the agent’s rules import). |
| OpenAI Codex | `codex/AGENTS.md` | Put it as `AGENTS.md` at the workspace/repo root. |
| GitHub Copilot | `copilot/copilot-instructions.md` | Put it as `.github/copilot-instructions.md`. |
| OpenCode | `opencode/AGENTS.md` | Put it as `AGENTS.md` at the workspace root. |
| Gemini CLI/other rule-based agents | `generic-prompt.md` or copy the universal rules | Some use `GEMINI.md`/custom instructions. |
| Any chat/agent without files | `generic-prompt.md` | Self-contained copy/paste prompt. |
| MCP/CLI-capable agent | Connect real REA/Craft tools if supported | The skill is the policy; tools provide evidence/checks. |

## Universal contract

Read `../../SKILL.md` and `../../re-absolute.md`. Core rules:

- Ownership/authorization before analysis/runtime/build; Clean default, Deep explicit/authorized.
- No DRM/anti-cheat/login/protection bypass; no proprietary asset/name copying.
- Evidence-first: `observed`/`inferred`/`unknown`; no silent pass; unavailable tool ≠ build failure; skipped ≠ pass; visual similarity ≠ mechanics/claims.
- One writer for `app/` during a build; secrets in env/secret store; disposable AgentEnv; no real seed publishing.
- Report scope, evidence, ledger/status, checks, unknowns, changes, rerun/spend, and an honest level.

## Installation patterns

1. **Project-local**: copy the adapter into the project’s agent config path; keep `SKILL.md`/`re-absolute.md` reachable (or paste the contract).
2. **Global/user-level**: put the adapter in the agent’s global instructions, and point to the repo for full detail.
3. **Skill installer**: if the agent supports skills, install `SKILL.md` as a skill named `re-absolute`; keep `re-absolute.md` as the full reference.
4. **MCP/CLI**: connect actual tools when available; use the skill for policy/workflow, not as a substitute for tools.

## Verification

After installing, ask the agent to:

1. State that it read `SKILL.md`/`AGENTS.md`.
2. Restate the non-negotiables and output contract.
3. Run a tiny investigation-only task (no build) and report evidence/unknowns.
4. Only then attempt a build, with explicit scope/budget and one writer.
