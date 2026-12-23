# RE Absolute — comprehensive reverse engineering and rebuild without artificial limits

> This file integrates REA (`rea.md` concepts) and Craft Anything (`craft-anything.md` concepts) into one skill. It is the single reference for the work ahead.

## 0. Purpose and scope

- **REA** understands/compares/decompiles/documents with evidence, and builds a reconstruction ledger/coverage and limited differential verification for declared claims.
- **Craft Anything** studies/builds/checks/refines a new version in a specific stack, with measured checks and comparisons.
- **RE Absolute** integrates both: REA for understanding/evidence/ledger/verification, CRAFT for building/checking/refining, with one evidence packet and one ledger/crosswalk.

**“No artificial limits”** means no narrowing of platforms/formats/languages/stacks, static/runtime depth, Clean/Deep modes, or understand/build/verify work. If a tool/provider/environment is unavailable, record the gap instead of stopping scope or inventing a result.

**The only non-deletable conditions** are authorization/legal/security: the target is yours, authorized, or a public surface; no DRM/anti-cheat/login/protection bypass; no copying proprietary assets/names/logos; secrets/real environments are not published/shared. These are not limits on the skill’s ability; removing them makes the output unlawful or unsafe, not broader.

## 1. How to choose the path

- **Understand/compare/decompile only** → REA: graph/evidence/obligations/oracle/AgentEnv.
- **Rebuild a website/app/game** → CRAFT: study/build/check/refine.
- **Deep understanding + build/verify** → RE Absolute: REA study/evidence/ledger + CRAFT build/check.
- **No goal/build** → clarify question/scope/license/stack/done criteria/budget; do not invent a result.
- Before starting: target/revision/hash, ownership/authorization, Clean/Deep, kind, stack, done criteria, budget, accepted evidence.

## 2. The two models and how they integrate

| | REA | Craft Anything |
|---|---|---|
| Purpose | understand/compare/rebuild tested on declared claims | build a new version + check/refine to a criterion |
| Input | file/structure/app/target/path/version | URL/path/request + stack/budget/widths |
| Mode | Clean/Deep by capability/license; optional runtime | Clean default; Deep explicit/license |
| Evidence | evidence_id/parent/authority/confidence/coverage/limitations | capture/README + checks/ledger/claims + images |
| Build | does not generate a runnable project | agent in `app/` with memory/tools |
| Verification | obligations/coverage + differential oracle (declared claims) | build/tests + visual/app/game/console + ledger/coverage + claim check |
| Isolation | AgentEnv/capture/cleanup | project folder/spending ledger/approvals |

- **REA feeds CRAFT** via spec/constraints/ledger/evidence, not copied code.
- **CRAFT feeds REA** via results/checks/claims for the oracle/comparison, not guesses.
- **One writer**: CRAFT owns `app/` during the run; REA is read-only or a separate workspace. Do not both write `app/` at once.
- **One evidence packet** + **one ledger/expectations** (or two + crosswalk) + **one report** separating levels.

## 3. Target/tool routing

| Need | REA | Craft Anything |
|---|---|---|
| JS/Electron graph | `analyze-javascript-application`, `js_app_map`, source/bundle compare | `web_page_js_analyze`, `js_app_map`, `app_graphs_compare` |
| Website/routes/states | graph/runtime observation | `web_site_capture`, `web_page_states_capture`, `web_walkthrough_record` |
| Native/decompile | `native_*`/Ghidra/IDA/Hopper/Rizin/GDB with provider | `native_*`/Ghidra if installed/running, `core_target_triage` |
| .NET/Java/Android/Apple | metadata/JAR/APK/bundles + decompilers/platform tools | platform graph/ADB/Frida if available |
| firmware/packages | format/archive/pak/IoStore/extract | format/archive tools + inventory |
| console/program | static + runtime runs | `runs.rs` CASES/stdout/exit compare |
| game/values/loop | native/pseudocode + obligations | `mechanics.json`, self-test, screenshots/runs |
| ledger/verification | reconstruction obligations/coverage + differential oracle | `app_ledger_build`, `app_coverage_evaluate`, claim check (if available) |
| runtime correlation | AgentEnv/capture/correlation (hypothesis) | `app_runtime_correlate`/runtime checks |
| isolation/secrets | AgentEnv/read-back/disposable | project spending/approvals |

- Verify `--help`/capabilities/version for real; do not assume a tool/provider.
- REA 6.7.0 installed, skill/docs v64; CRAFT alpha, CLI/cargo not installed here.
- Native engines (Ghidra/IDA/Hopper) and JADX/Apktool/Frida/GDB/Rizin/pcap are unavailable here; classify as “unavailable/needs provider”.
- CRAFT: 315 engine tools/17 toolsets + AI/setup; `tool-status.md` separates verified/partial/unverified.

## 4. Study/evidence

### CRAFT study
- **Website**: private browser, `1440/768/390`, `noise_pass`, states/menus/windows/tabs desktop and phone, routes up to `max_pages=4` and deeper, HAR (Deep), JS analysis/watch 10s (Deep), `capture/README.md`; Deep-only: `how-it-works.md`/`page.html`/`original.har`/`runs/`.
- **App/program**: triage + JS/Electron asar graph; Deep Ghidra (if installed)/inventory/js_app_map/console runs/window capture + UI tree; Clean reads nothing inside, only captures/runs if allowed and targeted.
- **Games**: Deep Ghidra/values/original files (private copy)/mechanics/self-test/budgeted generated assets; Clean screenshots/description/visible behavior.
- **Console**: CASES/inputs, stdout/exit, no images.
- **Clean/Deep**: Clean reads nothing inside; Deep is explicit. On transition, remove/isolate Deep-only files so the build cannot read what the current mode does not allow.

### REA evidence
- `observed`/`inferred`/`unknown`; `evidence_id`/parent/authority/confidence/coverage/limitations.
- Summary/view first, then parts/pages via inspect/paging; an incomplete page does not prove absence.
- static ≠ runtime; linking the two is a causal hypothesis; do not turn absence of an event into proof it did not happen.
- `unknown` records a question/source/what would resolve it/tool/impact.
- Do not say “done/matches” if a part is unread/unverified/unauthorized.

### Evidence packet (template)
```yaml
goal:
  target: "https://example.com"        # or path/version/hash
  authorization: "owner / written approval <id>"
  mode: clean                          # clean | deep
  kind: website                        # website|desktop_app|game|console|artifact
  stack: "static HTML/CSS/JS"
  done_criteria: ["build passes", "visual >= 90", "ledger ready or explicit open gaps"]
  budget: {usd: 0, rounds: 2}
evidence:
  - system: craft
    kind: capture
    ref: "capture/README.md"
    scope: visitor-visible             # visitor-visible | deep-authorized
  - system: rea
    kind: js_graph
    ref: "evidence.json"
    sha256: "<artifact hash>"
    authority: observed
    limitations: ["static only; bundle bootstrap not executed"]
ledger:
  source: craft.app_ledger_build       # or rea obligations
  status: open
  counts: {proven: 0, open: 12, unclear: 1, disproved: 0}
  crosswalk:
    - rea_id: "ev_..."
      craft_expectation: "ex_..."
      claim: "IPC channel X is handled"
checks:
  - {id: build, status: passed}
  - {id: web_visual_1440, status: failed, similarity: 82, threshold: 90, note: "horizontal scroll"}
  - {id: ledger, status: open}
unknowns:
  - "server-side pagination behavior not captured"
limitations:
  - "no native engine installed"
  - "no runtime oracle for backend"
handoff: {owner: builder, next: "fix horizontal scroll; re-run visual + ledger"}
```

- `scope: deep-authorized` is not used in Clean; isolate/delete.
- Every claim has evidence/limits; no claim without evidence.
- Do not hide states: unknown/unclear/disproved/open are declared.

## 5. Rebuild/ledger/verification

- **Ledger from graph**: entry, IPC/bridge, windows, endpoints, routes, storage/effects, native modules, values/loop.
- Fields: `layer/target/title/must_cover/min_strength/needs_parser_type/source_node` + `owner` (one module+symbol) + `cases` + `verifier` (command/strength/status/result evidence).
- **Ladder**: `unit-test < module-test < network-test < page-test < built-app < native-call < live-run < outside-check`.
- **States**: `proven` (one owner + parser where required + sufficient cases at sufficient strength + verifier pass naming the expectation/result), `skipped`, `built/described` (description only), `unclear`, `no-owner`, `disproved`, `open`.
- `ready` only if all expectations are `proven/skipped`; `failing` on `disproved`; `unclear` on `unclear`; otherwise `open`.
- `app_coverage_evaluate`: proven percentage per layer + gaps + what each gap needs.
- **REA obligations/coverage**: same logic; differential oracle on a sealed corpus/criterion, seal-before-reveal, zero tolerance on declared claims. Covers limited claims, not full equivalence. Without oracle: `NOT_DETERMINED`.
- **Crosswalk**: link CRAFT ledger and REA obligations by claim/subject/hash, not interchangeable IDs. Conflict/range difference → `unclear` until resolved.
- **Report language**: “build passed” ≠ “checks passed” ≠ “declared claims proved” ≠ “full/complete equivalence”.
- Forbidden: unit→runtime, static→runtime, visual similarity→mechanics/claims, high similarity→full equivalence, generic “pass”, “CRAFT verified”→“REA proved”.

## 6. Build/check/refine

- **Build**: agent in `app/` with memory/tools, explicit stack, new code not copies. Deep original files only with license/private-use terms + `CREDITS.md`/limits. No proprietary logos/images/text/names. Generated assets with budget/key. One writer.
- **Build/tests**: command based on what was actually built (existing engine wins, then toolchain), not the first stack; do not build outside the project folder. No tests = `skipped`, not failure; missing tool = availability error, not build failure; pause/time cuts/classifies.
- **Website**: serve `app/dist` on loopback, capture the same way, compare layout (tile colors) + detail (SSIM brightness) + text/structure/states/health/a11y. Claims: no horizontal scroll, no errors/404s absent in the original, landmarks. Unknown blocks success.
- **App/game**: screenshot/UI tree, core-loop self-test, console runs, `mechanics.json` values (not effective behavior), a11y floor (names/alt/language), credits/private-use.
- **Settings**: `good_enough=90`; `picture_good_enough=None` (reported, not required); widths 1440/768/390 (320–3840, ≤4); `max_pages=4`; `max_rounds` setting 6/CLI 2.
- **Refine**: send measured diffs + ledger gaps + open questions + limits; no round without new information; stop ready/paused/failed; track spend/usage.
- **`--unattended`**: first choice + refuses approvals, no action outside the project; do not use for critical human/financial decisions.
- **CLI**: every tool subcommand; exit `0/1/2/128+signal`; JSON/`--compact`/`jsonl`; strict options; no destructive/secret-printing env.
- **AgentEnv/runtime**: disposable/clean environment, secrets in env/secret store, read twice before write and read back after, coverage/export/cleanup; GDB/Rizin/Frida may detach/stop unclearly; browser/Electron passive with limitations; CRAFT runtime checks/walkthrough/stand-in.
- **Files/versions**: `craft.json v11`, `build-progress v2`, `transcript v2`, `mechanics v1`, `self-test v1`, `usage v4`, `spending-holds v1`, `questions v1`, `pins v3`, `standin v2`. Newer files are read-only/refused or preserved carefully; corrupt files are not overwritten; use CLI/app, not manual edits.

## 7. Workflows

### A. Understand only (REA)
1. Scope/license/target/version/hash.
2. Analyze/audit/inspect by type.
3. Evidence/unknowns/limitations.
4. Report: what passed/what was inferred/what is unknown/what failed/what was unavailable + next steps.

### B. Website rebuild (Clean default)
1. Scope/stack/widths/criterion/rounds/budget.
2. CRAFT study: capture/states/routes/README (no Deep-only).
3. Optional REA: JS graph/evidence for static/JS.
4. Ledger/obligations from build/original graph as applicable.
5. Build in `app/` + checks build/tests/visual/ledger/coverage.
6. Send diffs/gaps/questions; re-check (round limit).
7. Close: coverage/statuses/unknowns/limitations/assets/rerun/spend.

### C. App/game rebuild (Deep explicit for private copy)
1. Scope/ownership/authorization/private copy/stack/loop/budget.
2. CRAFT Deep study: Ghidra (if installed)/inventory/mechanics/JS map/console/window; save `capture/README.md`.
3. REA: native/pseudocode/obligations + limited oracle if available.
4. Build in `app/` with private original files + `CREDITS.md`/private-use terms.
5. Checks: build + self-test + mechanics/runs/screenshots + ledger/coverage.
6. Refine: diffs/gaps/questions; repeat.
7. Close: coverage + unknowns + credits + limits + re-check.

### D. Console/program
- Static + runtime runs with known inputs; compare exit/stdout with numeric/timing/PID handling; record environment/version; untested = unknown.

### E. Android/Apple/firmware/native
- Use platform/format tools if available; REA native/artifact with provider. Without tool/provider: explicit gap, not “done”. Do not bypass protection/signature/governance.

## 8. Status on this machine

- `craft-anything-cli`/`cargo` not installed; `rea` 6.7.0 installed; Node 24.18; Windows x64. Ghidra/IDA/Hopper/JADX/Apktool/Frida/GDB/Rizin/pcap unavailable.
- `rea doctor` unhealthy due to engines/registration. CRAFT alpha; 315 tools with verified/partial/unverified status (e.g. web runtime in CLI needs one session, no C# decompiler, device/Frida/runtime tools untested).
- Works/verified: REA static JS + ZIP inventory + .NET metadata + SQLite snapshot (depending on version); CRAFT source-level understanding only.
- No real rebuild has been run (CLI/cargo unavailable). Any “done/complete” without checks/ledger/claim/limits is unacceptable.

## 9. Working/legal rules (non-deletable)

- Target is yours/authorized/public; clear before analysis/run/build.
- No DRM/anti-cheat/login/protection bypass or modification of protective behavior.
- No proprietary logos/images/text/names/assets without permission; Deep originals only for a private copy with credits/limits.
- Secrets in env/secret store, not outputs/packages/screenshots; read-back after writes; AgentEnv disposable; no publishing/sharing a real seed/environment.
- One writer; do not modify `app/` from two places; do not install/update tools/engines/publish/deploy/production without explicit approval.
- No generic “pass”; state scope/authority/limits/unknowns. `INSUFFICIENT`/`NOT_DETERMINED` are valid.
- Corrupted/newer files are preserved/refused carefully, not overwritten.

## 10. Checklist

Before:
- [ ] Target/revision/hash/ownership/authorization, Clean/Deep, kind, stack, done criteria, budget.
- [ ] No DRM/anti-cheat/login; assets owned/authorized.
- [ ] Real versions/tools/providers, not memory.

During:
- [ ] One evidence packet/correct scope/hash/version/limitations.
- [ ] Ledger/obligations with owner/parser/cases/verifier and suitable strength.
- [ ] Checks: build/tests + visual/app/game/console + ledger/coverage + claim check if available.
- [ ] Unknown/unavailable/skipped classified, not converted to success.
- [ ] Refine based on measured diffs, no round without new info; one writer.
- [ ] Sessions/tools closed/exported/cleaned; no secrets/identity data.

After:
- [ ] Report separates: build passed / checks passed / claims proved / full equivalence not determined.
- [ ] Coverage/statuses/gaps/unknowns/limitations/assets/rerun/spend.
- [ ] No “complete/REA verified/CRAFT done” without evidence and limits.

## 11. References

- REA: the upstream REA skill (`references/rea/SKILL.md` in this repo) + its `references/*.md` and docs (targets/CLI/evidence/MCP/recovery/coverage/obligations/differential/AgentEnv/runtime).
- Craft Anything: `storytold/craft-anything` — `docs/tools.md`, `docs/tool-status.md`, `docs/file-formats.md`, `docs/cli.md`, `crates/ai/src/rebuild/*`, `crates/analysis/src/js_ledger.rs`.
- The merged skill is self-contained; source concepts are REA and Craft Anything. `SKILL.md`/`AGENTS.md` are agent interfaces, and `agents/` contains adapters/prompts.
