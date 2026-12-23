# RE Absolute

**Understand anything. Rebuild what matters. Verify only what you can prove.**

RE Absolute is one integrated skill for AI agents that combines **REA** (evidence-led analysis, reconstruction obligations, coverage, and limited differential verification) with **Craft Anything** (clean-room/Deep study, build, measured checks, and refinement). It turns a goal into one practical loop:

**scope/license → study/evidence → ledger/verification → build → check → refine → report/handoff.**

> The honest answer is the product: what passed, what was inferred, what is unknown, what failed, and what was unavailable — never “done” without evidence.

## Public repository

- GitHub: https://github.com/Osama-SysEng/re-absolute (public)
- Raw skill: https://raw.githubusercontent.com/Osama-SysEng/re-absolute/main/re-absolute.md
- Repository: the integrated skill, agent adapters, and REA/Craft Anything references. It does not install or run a build engine by itself; it tells the agent what to study, build, check, and report.

> Scope note: RE Absolute is designed to be comprehensive across platforms, formats, languages, stacks, static/runtime analysis, Clean/Deep study, and understanding/building/verification. It does **not** bypass safety, legal, or access-control limits. Those are preconditions for legitimate work, not caps on the skill’s capability.

---

## What is RE Absolute?

A working skill for agents that need to analyze a program, website, app, game, or file; rebuild part or all of it; and verify the result against limited claims.

- **REA** leads: graph/evidence, `observed`/`inferred`/`unknown`, coverage limits, reconstruction obligations, differential verification for declared claims, and AgentEnv for isolated runtime/capture work.
- **Craft Anything** leads: target study (Clean room by default, Deep only with explicit authorization), a build in `app/` by a coding agent, measured checks (visual/self-test/runs/ledger), and refinement by rounds.
- **RE Absolute** integrates both: REA explains and proves limited claims; CRAFT builds, measures, and improves. Neither is assumed to cover the other.

### Why “Absolute”?

Because the technical scope is broad: many platforms/formats/languages/stacks, static and runtime analysis, Clean/Deep modes, and understand/build/verify work. “No artificial restrictions” does **not** mean no conditions: authorization/legal/security rules (you own it or have permission; no DRM/anti-cheat/login/protection bypass; no copying proprietary assets) are requirements for legitimate work, not limits on the skill’s ability.

---

## What it can do

### Understand and analyze
- Understand JS/Electron: graph, modules, IPC, endpoints, exports, source maps/bundles.
- Analyze native/PE/ELF/Mach-O, .NET, Java/JAR, Android, Apple, firmware/packages, console programs, data/SQLite, pcap, and WASM — subject to available tools/providers.
- Answer “how does this feature/code/binary work?” with evidence and limits.
- Compare versions/builds/bundles/sources; trace a feature from UI to effect.
- Optionally capture runtime in an isolated environment, with read-back/audit of writes.

### Rebuild and refine
- Website study: screenshots/states/routes/HAR/JS according to Clean/Deep.
- App/game/program study: triage, inventory, Ghidra if available, mechanics/self-test/console runs.
- Build a new project in `app/` with an explicit stack, new code, and Deep original files only with permission/private-use terms.
- Check: build/tests, website visual at widths, app/game/screens, console runs, core-loop self-test, accessibility floor, credits/private-use terms.
- Build a reconstruction ledger with owner/parser/cases/verifier and a strength ladder from `unit-test` to `outside-check`; statuses `proven/open/disproved/unclear/skipped/no-owner`.
- Refine by rounds driven by measured differences, with round/budget limits.

### Work with agents
- Load as `AGENTS.md` / `SKILL.md` / rule / prompt depending on the agent.
- Use MCP/CLI when the agent supports them; otherwise use a ready prompt.
- Produce a report that separates: build passed / checks passed / declared claims proved / full equivalence not determined.

---

## How it works: 7 gates

1. **Scope/license**: target/revision/hash, ownership/authorization, Clean/Deep, kind, stack, done criteria, budget, accepted evidence.
2. **Study/evidence**: CRAFT study + REA evidence; one evidence packet (scope/hash/version/claims/unknowns/limitations). Keep Deep-only data out of Clean.
3. **Ledger/verification**: derive expectations from graph/behavior; one owner; parser where required; sufficient cases; verifier pass. Strength ladder: `unit-test < module-test < network-test < page-test < built-app < native-call < live-run < outside-check`.
4. **Build**: CRAFT in `app/`; new code, no copying; Deep originals only with permission/private-use terms + credits; one writer.
5. **Check**: build/tests + visual/app/game/console + ledger/coverage + claim check if available. Unknown/unavailable tool/skipped test is not success; an unavailable tool is an availability gap, not a build failure.
6. **Refine**: send measured diffs/gaps/open questions; no round without new information; stop at ready/paused/failed; track spend/usage.
7. **Close**: coverage/statuses/unknowns/limitations/assets/rerun/spend. Separate success levels.

### Non-negotiable rules
- `observed`/`inferred`/`unknown` must be explicit; `unknown` records its question/source.
- Static ≠ runtime; linking them is a hypothesis, not proof.
- `pass` is limited to declared claims and a named comparator; no global equivalence. `INSUFFICIENT`/`NOT_DETERMINED` are valid.
- No DRM/anti-cheat/login/protection bypass. No exploit instructions.
- No proprietary logos/images/text/names/assets without permission. Deep originals only for an authorized private copy, with credits/limits.
- Secrets stay in env/secret store; AgentEnv disposable; no publishing/sharing a real seed.
- One writer for `app/` during a build; no edits from two places.
- No install/update/deploy/publish/production changes without explicit approval.

---

## Quick start

### 1) Terminal / CLI agents
- Clone or download this repo. Keep `SKILL.md`, `AGENTS.md`, and `re-absolute.md` with the agent’s project instructions or skill directory.
- If the agent supports a skill folder, install `SKILL.md` as a skill named `re-absolute`; keep `re-absolute.md` as the full reference.
- If it supports MCP/CLI, connect the real REA/Craft Anything tools. The skill is the policy/workflow; tools provide evidence/checks.
- Ask: “Read `SKILL.md`/`AGENTS.md` first, then execute the path matching my goal.”

### 2) Desktop coding agents
Use the adapter that matches the agent, or copy the universal rules:

| Agent | Usually put it here | File |
|---|---|---|
| Claude Code | `CLAUDE.md` or agent instructions | `agents/claude-code/CLAUDE.md` |
| Cursor | `.cursor/rules/*.mdc` | `agents/cursor/re-absolute.mdc` |
| OpenAI Codex | `AGENTS.md` at workspace/repo root | `agents/codex/AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` | `agents/copilot/copilot-instructions.md` |
| OpenCode | `AGENTS.md` at workspace root | `agents/opencode/AGENTS.md` |
| Gemini CLI/other rule-based agents | `GEMINI.md`/custom instructions | `agents/generic-prompt.md` or universal rules |
| Any chat agent with no files | copy/paste prompt | `agents/generic-prompt.md` |
| MCP/CLI-capable agent | connect real tools | use the skill for policy; tools for evidence/checks |

“All desktop agents” in practice means different file conventions: the adapters cover the common ones, and the universal `AGENTS.md` works with any agent that reads project instructions. Check the agent’s current docs for exact filenames/paths.

### 3) Example requests
- “Study this site in Clean room, build a static CSS/JS version, check screenshots at 1440/768/390, and list measured differences.”
- “Analyze this JS bundle and write a ledger of IPC/endpoint/route expectations; do not build yet.”
- “Rebuild this game in Deep mode (my private copy) with mechanics/self-test, and capture each state.”
- “Analyze this native binary; if no provider/tool is available, say exactly what is unavailable and what is needed.”

---

## Repository structure

```text
.
├── README.md                 # this guide
├── SKILL.md                  # agent-facing skill interface (frontmatter + operating contract)
├── AGENTS.md                 # universal agent rules
├── re-absolute.md            # the full integrated skill (English)
├── agents/                   # per-agent adapters + generic prompt
├── references/rea/           # official REA reference bundle (SKILL.md + references)
└── .gitignore
```

---

## Local status and limits

- `craft-anything-cli`/`cargo` are not installed here; `rea` 6.7.0 is installed, Node 24.18, Windows x64. Ghidra/IDA/Hopper/JADX/Apktool/Frida/GDB/Rizin/pcap are unavailable.
- `rea doctor` may report unhealthy due to engines/registration. CRAFT is alpha; 315 tools with verified/partial/unverified status.
- This repo contains **skills/docs**, not a binary engine. It does not run a build/analysis automatically without installed/connected tools.
- Do not claim “complete/REA verified/CRAFT done” without checks/ledger/claim/limits.

---

## Safety, law, and attribution

- Analyze what you own, are authorized to analyze, or that is a public surface. No DRM/anti-cheat/login/protection bypass.
- No copying proprietary assets/names/logos. Deep originals only for an authorized private copy, with credits/limits.
- Secrets/env: use env/secret store, read-back, disposable AgentEnv; no publishing/sharing a real seed.
- References: `morluto/rea` (MIT) and `storytold/craft-anything` (Apache-2.0); see `THIRD_PARTY_NOTICES.md`. Verify third-party licenses/attribution before redistributing.
- License for this repo: add explicitly when chosen. Public visibility does not by itself grant a reuse license.

---

## License

This repo is public, but public visibility does not create a reuse license. No `LICENSE` has been chosen yet; add MIT/Apache-2.0/another license when you decide. Until then, the owner’s rights are respected and no general reuse/modify/distribute license is implied.
