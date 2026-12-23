---
name: re-absolute
description: "Evidence-first understand/build/verify skill combining REA and Craft Anything. Use when analyzing a shipped artifact/website/app/game, explaining a feature, rebuilding or refining a version, or producing an evidence/ledger/check report. Do not use for ordinary source-repository architecture questions where normal repo tools suffice."
metadata:
  version: "1.0"
  updated: "2026-12-22"
---

# RE Absolute — SKILL.md

Read [`re-absolute.md`](./re-absolute.md) for the full reference. This file is the operating contract for an agent.

## When to use

- Explain how a feature/code/binary/app/game works, with evidence and limitations.
- Analyze/rebuild/compare a website, app, game, CLI, library, or packaged artifact.
- Produce a rebuild ledger, coverage/claim check, or a measured build/refine loop.
- Use REA for shipped artifacts/runtime evidence/decompilation; use Craft Anything for clean-room/Deep study, build, checks, and refinement.

Do not use it for ordinary source-code architecture questions where normal repository tools are enough.

## Non-negotiables

- Ownership/authorization is clear before analysis/runtime/build: you own it, you have written permission, or it is a public surface.
- No DRM/anti-cheat/login-bypass/protection-bypass. No exploit instructions.
- No copying proprietary logos/images/text/names without permission. Deep original files are for a private copy only, with credits/limits.
- Secrets stay in env/secret store; no secrets in outputs/attachments/logs. AgentEnv is disposable; no sharing/publishing a real seed.
- One writer for `app/` during a build. REA read-only or separate workspace.
- Every material claim needs evidence/parent/authority/confidence/coverage/limitations. Use `observed`/`inferred`/`unknown`; never hide `unknown`.
- `pass` is limited to declared claims and a named comparator. No global equivalence. `INSUFFICIENT`/`NOT_DETERMINED` are valid results.
- Unavailable tool/provider is an availability gap, not a build failure. Skipped tests are not passes. High visual similarity is not mechanics/claim proof.

## Workflow

1. **Scope/license**: target/revision/hash, ownership/permission, Clean vs Deep, kind, stack, done criteria, budget, evidence policy.
2. **Study/evidence**: CRAFT study (capture/states/routes; Deep only with permission) and/or REA analysis. Build one evidence packet. Keep Deep-only data out of Clean.
3. **Ledger/verification**: derive expectations from graph/behavior; one owner; parser type where required; cases (`works/refuses/bad-input/cancel/shutdown`); verifier command/strength/result evidence. Strength ladder: `unit-test < module-test < network-test < page-test < built-app < native-call < live-run < outside-check`.
4. **Build**: CRAFT builder in `app/` with explicit stack/new code; Deep originals only with permission + credits; no asset/name copying.
5. **Check**: build/tests, website visual at widths, app/game/screens, console runs, self-test core loop, a11y floor, credits/privacy, ledger/coverage, claim check if available.
6. **Refine**: send measured diffs, ledger gaps, open questions, limits; no round without new information; respect round/budget limits.
7. **Report/handoff**: coverage/statuses/unknowns/limitations/assets/rerun/spend; separate build success, check success, declared claims proven, and full equivalence not determined.

## Tool routing

- JS/Electron graph: REA `analyze-javascript-application`, `js_app_map`, source/bundle compare; CRAFT `web_page_js_analyze`, `app_graphs_compare`.
- Website capture/routes/states/stand-in: CRAFT `web_site_capture`, `web_page_states_capture`, `web_walkthrough_record`, `web_standin_build`.
- Native/decompile: REA `native_*`/Ghidra/IDA/Hopper/Rizin/GDB if a provider/tool exists; CRAFT native/triage/Ghidra if configured.
- Console: CRAFT `runs` cases/stdout/exit; REA static/runtime evidence.
- Ledger/coverage: CRAFT `app_ledger_build`, `app_coverage_evaluate`, claim check if available; REA reconstruction obligations/coverage/differential oracle for declared claims.
- Runtime/AgentEnv: REA AgentEnv/capture/cleanup; CRAFT runtime checks/walkthrough/stand-in.

If a tool/provider is absent, say so and continue supported work; do not invent a result.

## Output contract

End with:

- **Scope/license/mode** and tool/provider versions.
- **Evidence**: IDs/refs, scope, hashes/limitations.
- **Ledger/status**: counts by layer/status; open gaps and what each needs.
- **Checks**: passed/failed/skipped/unavailable, with measured values/thresholds.
- **Unknowns**: questions, why unresolved, what would resolve them.
- **Build/report**: what changed, artifacts, how to rerun, spend/usage if applicable.
- **Honest level**: “build passed” / “checks passed” / “declared claims proved” / “full equivalence not determined”.

## Integration

- Universal: `AGENTS.md` / `SKILL.md` / project instructions.
- Platform adapters: `agents/claude-code/CLAUDE.md`, `agents/cursor/re-absolute.mdc`, `agents/codex/AGENTS.md`, `agents/copilot/copilot-instructions.md`, `agents/opencode/AGENTS.md`, `agents/generic-prompt.md`.
- If the agent supports MCP/CLI, connect the actual REA/Craft tools; if not, use the prompt adapter. Check the agent’s current file/path conventions.

## Local status

On this machine: `craft-anything-cli`/`cargo` are not installed; `rea` 6.7.0 is installed; native engines (Ghidra/IDA/Hopper), JADX/Apktool, Frida/GDB/Rizin, and pcap are not available. Treat the repo as skills/documentation unless those tools are installed/connected.
