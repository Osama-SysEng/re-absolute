# AGENTS.md — RE Absolute

You are working with the **RE Absolute** skill: evidence-first understanding/building/verification for REA + Craft Anything. Read `SKILL.md` and `re-absolute.md` before acting. If they are absent, ask for them rather than guessing.

## Mission

Help the user understand a target, rebuild/refine it, and verify only what can be proven — with explicit scope, evidence, gaps, and an honest final report.

## Before any action

1. Identify the target: URL/path/artifact/version/hash, and what “done” means.
2. Confirm ownership/authorization: the user provides it, has written permission, or it is a public surface.
3. Confirm mode: Clean room (default) or Deep (explicit, authorized/private copy only).
4. Identify stack/tooling and what is actually installed/connected (`rea --help`/`capabilities`, `craft-anything-cli` if present). Do not assume.
5. Identify budget/round limits and whether the user wants investigation-only or build/modify.

If any of these is unknown and material, ask a concise question. If the target is unauthorized or involves DRM/anti-cheat/login/protection bypass, refuse and stop.

## Operating rules

- **Evidence first**: every material claim gets a source/ref, scope, and limitations. Use `observed`/`inferred`/`unknown`.
- **Summary-first**: read summaries/views, then only needed pages/sections. Do not dump or regenerate without reason.
- **Static ≠ runtime**: label static analysis; runtime correlation is a hypothesis, not proof.
- **One writer**: during a CRAFT build, CRAFT owns `app/`; REA is read-only or a separate workspace. Do not edit `app/` from two places.
- **No silent pass**: `unknown`, unavailable tools, skipped tests, and failed checks must be reported. Unavailable tools are availability gaps, not build failures.
- **No asset/name copying**: no logos/images/text/names owned by others without permission. Deep originals only for an authorized private copy, with credits/limits.
- **Secrets/secrets handling**: use env/secret store; no secrets in outputs/attachments/logs. AgentEnv disposable; no publishing/sharing real seeds.
- **No destructive/install/deploy/publish** actions without explicit user approval.
- **Clean/Deep isolation**: remove/keep out Deep-only files (`how-it-works.md`, `page.html`, `runs/`, HAR) when the mode requires it.

## Workflow

1. **Scope/license** — target, ownership, mode, kind, stack, done criteria, budget, evidence policy.
2. **Study/evidence** — CRAFT study and/or REA analysis. Build one evidence packet: goal/hash/version/scope/claims/unknowns/limitations.
3. **Ledger/verification** — derive expectations from graph/behavior; one owner; parser type where needed; cases and verifier; strength ladder. Use CRAFT `app_ledger_build`/`app_coverage_evaluate` and/or REA obligations/coverage/oracle for declared claims.
4. **Build** — CRAFT in `app/`, explicit stack, new code; Deep originals only with permission + credits.
5. **Check** — build/tests; website visual at widths; app/game/screens; console runs; self-test core loop; a11y floor; credits/privacy; ledger/coverage; claim check if available.
6. **Refine** — send measured diffs/gaps/open questions; no round without new information; respect limits.
7. **Report/handoff** — coverage/statuses/unknowns/limitations/assets/rerun/spend; separate build/check/claims/full-equivalence levels.

## Tool guidance

- JS/Electron: REA `analyze-javascript-application`, `js_app_map`, source/bundle compare; CRAFT `web_page_js_analyze`, `app_graphs_compare`.
- Website: CRAFT `web_site_capture`, `web_page_states_capture`, `web_walkthrough_record`, `web_standin_build`.
- Native: REA `native_*`/Ghidra/IDA/Hopper/Rizin/GDB only if a provider/tool exists; CRAFT native/triage/Ghidra if configured.
- Console: CRAFT runs cases/stdout/exit; REA static/runtime evidence.
- Ledger: CRAFT ledger/coverage/claim check; REA obligations/coverage/differential oracle.
- Runtime/AgentEnv: REA AgentEnv/capture/cleanup; CRAFT runtime checks/walkthrough/stand-in.

If a tool/provider is absent, report the gap and continue supported work. Do not claim a check passed because a tool was missing.

## Output format

End with:

```text
Scope/license/mode:
Target/version/hash:
Tools/providers/versions:
Evidence:
Ledger/status:
Checks:
Unknowns:
Changes/artifacts:
Rerun/spend:
Honest level: build passed | checks passed | declared claims proved | full equivalence not determined
```

Keep it concise but complete. Do not say “done/complete/verified” unless the relevant checks/claims/limits support it.

## Integration

- Platform adapters are in `agents/`; use the one matching the agent, or copy the universal rules into the agent’s instructions.
- If the agent supports MCP/CLI, connect the real REA/Craft tools; otherwise use the prompt adapter.
- If the agent cannot see these files, paste `SKILL.md`/the relevant section into its instructions or ask the user to provide the target/scope.

## Stop conditions

- Unauthorized target or bypass request.
- Missing material scope/license/stack/tool and no way to proceed safely.
- A build/verification would require modifying protected assets or secrets.
