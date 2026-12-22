# RE المطلقة — فهم/بناء/تحقق بلا قيود اصطناعية

> إدمج `rea.md` (هندسة REA) + `craft-anything.md` (Craft Anything) في مهارة واحدة. هذه الملفة هي المرجع الواحد للعمل القادم.

## 0. الغرض والمدى

- **REA** يفهم/يقارن/تفكك/يُوثّق بأدلة، وينشئ قائمة توقعات/تحقق differential على ادعاءات معلنة.
- **Craft Anything** يدرس/يبني/يفحص/يحسّن نسخة جديدة في stack محدد، بجولات فحص ومقارنات مُقاسة.
- **RE المطلقة** تدمج الاثنين: REA للفهم/الأدلة/القائمة/التحقق، وCRAFT للبناء/الفحص/التحسين، مع حزمة أدلة وقائمة واحدة/مبني على crosswalk.

**“بلا قيود اصطناعية”** يعني: لا تضييق على المنصات/الصيغ/اللغات/الـstacks، ولا على العمق الثابت/التشغيلي، ولا على Clean/Deep، ولا على فهم/بناء/تحسين. إن كانت الأداة/المزوّد/البيئة غير متاحة، سجّل الفجوة بدل إيقاف النطاق أو اختراع نتيجة.

**القيود الوحيدة غير القابلة للحذف** هي شروط الجوء/القانون/الأمن: الهدف ملكك/مصرّح لك/سطح عام، لا DRM/anti-cheat/تجاوز دخول، لا نسخ أصول/أسماء/شعارات مملوكة، والأسرار/البيئة الحقيقية لا تُنشَر/تُشارك. هذه ليست تقييداً على قدرة المهارة، بل شرط لأن يكون العمل مشروعاً/آمناً. حذفها يجعل الناتج غير مشروع أو غير آمن، لا أوسع.

## 1. كيف تختار المسار

- **فهم/مقارنة/تفكيك فقط** → REA (`rea.md`): graph/evidence/obligations/oracle/AgentEnv.
- **إعادة بناء موقع/تطبيق/لعبة** → CRAFT (`craft-anything.md`): study/build/check/refine.
- **فهم deep + بناء/تحسين** → RE المطلقة: REA study/evidence/ledger + CRAFT build/check.
- **لا هدف/لا بناء** → وضّح السؤال/النطاق/الترخيص/الـstack/معيار الجاهزية/الميزانية، ولا تخترع نتيجة.
- قبل البدء: الهدف/النسخة/hash، الملكية/التصريح، Clean/Deep، نوع الهدف، الـstack، معيار الجاهزية، الميزانية، ما يُقبل كدليل.

## 2. النموذجان وكيف يدمجان

| | REA | Craft Anything |
|---|---|---|
| الغرض | فهم/مقارنة/إعادة بناء مُختبرة على ادعاءات معلنة | بناء نسخة + فحص/تحسين حتى معيار |
| المدخل | ملف/بنية/تطبيق/هدف/مسار/إصدار | URL/مسار/طلب + stack/ميزانية/عرضات |
| الوضع | Clean/Deep حسب القدرة/الترخيص؛ runtime اختياري | Clean افتراضي؛ Deep صريح/ترخيص |
| الأدلة | evidence_id/parent/authority/confidence/coverage/limitations | capture/README + checks/ledger/claims + صور |
| البناء | لا يولّد مشروعاً تنفيذياً | وكيل في `app/` بذاكرة/أدوات |
| التحقق | obligations/coverage + differential oracle (للادعاءات المعلنة) | build/tests + visual/app/game/console + ledger/coverage + claim check |
| العزل | AgentEnv/capture/cleanup | project folder/spending ledger/approvals |

- **REA يُغذّي CRAFT** عبر spec/constraints/ledger/evidence، لا بكود منسوخ.
- **CRAFT يُغذّي REA** عبر results/checks/claims للـoracle/المقارنة، لا بتخمين.
- **كاتب واحد**: CRAFT يملك `app/` أثناء الجولة؛ REA read-only أو workspace منفصل. لا يكتب كلٌّ منهما في `app/` بنفس الوقت.
- **حزمة أدلة واحدة** + **قائمة/توقعات واحدة** (أو قائمتان + crosswalk) + **تقرير واحد** يفصل المستويات.

## 3. توجيه الهدف/الأدوات

| الحاجة | REA | Craft Anything |
|---|---|---|
| JS/Electron graph | `analyze-javascript-application`، `js_app_map`، source/bundle compare | `web_page_js_analyze`، `js_app_map`، `app_graphs_compare` |
| موقع/مسارات/حالات | graph/runtime observation | `web_site_capture`، `web_page_states_capture`، `web_walkthrough_record` |
| native/تفكيك | `native_*`/Ghidra/IDA/Hopper/Rizin/GDB إن مزوّد | `native_*`/Ghidra إن مثبت/مشغّل، `core_target_triage` |
| .NET/Java/Android/Apple | metadata/JAR/APK/bundles + decompilers/platform tools | platform graph/ADB/Frida إن متاح |
| firmware/حزم | format/archive/pak/IoStore/extract | format/archive tools + inventory |
| console/برنامج | static + runtime runs | `runs.rs` CASES/مقارنة stdout/exit |
| لعبة/قيم/حلقة | native/pseudocode + obligations | `mechanics.json`، self-test، screenshots/runs |
| قائمة/تحقق | reconstruction obligations/coverage + differential oracle | `app_ledger_build`، `app_coverage_evaluate`، claim check (إن توفّر) |
| runtime correlation | AgentEnv/capture/correlation (فرضية) | `app_runtime_correlate`/runtime checks |
| عزل/أسرار | AgentEnv/read-back/disposable | project spending/approvals |

- تحقّق من `--help`/capabilities/version فعلياً؛ لا تفترض أداة/مزوّد.
- REA 6.7.0 مثبت، مهارة/docs v64؛ CRAFT alpha وCLI/cargo غير مثبتين هنا.
- المحركات native (Ghidra/IDA/Hopper) وJADX/Apktool/Frida/GDB/Rizin/pcap غير متاحة هنا؛ تُصنّف “غير متاح/يحتاج مزوّد”.
- CRAFT: 315 أداة محرك/17 toolsets + AI/setup؛ `tool-status.md` يفصل verified/partial/unverified.

## 4. الدراسة/الأدلة

### CRAFT study
- **موقع**: متصفح خاص، `1440/768/390`، `noise_pass`، states/قوائم/نوافذ/تبويبات سطح المكتب والهاتف، مسارات حتى `max_pages=4` وأعمق، HAR (Deep)، JS analysis/watch 10s (Deep)، `capture/README.md`، Deep-only: `how-it-works.md`/`page.html`/`original.har`/`runs/`.
- **تطبيق/برنامج**: triage + graph JS/Electron asar؛ Deep Ghidra (إن مثبت)/inventory/js_app_map/console runs/لقطة نافذة+UI tree؛ Clean لا يقرأ داخل، ويصوّر/يشغّل فقط إن مسموح ومستهدف البرنامج.
- **ألعاب**: Deep Ghidra/قيم/ملفات أصل (نسخة خاصة)/mechanics/self-test/أصول مولّدة بميزانية؛ Clean لقطات/وصف/سلوك ظاهر.
- **console**: CASES/inputs، stdout/exit، لا صور.
- **Clean/Deep**: Clean لا يقرأ داخله؛ Deep صريح. عند الانتقال امسح/عزل Deep-only حتى لا يقرأ البناء ما لا يُسمح به.

### REA evidence
- `observed`/`inferred`/`unknown`؛ `evidence_id`/parent/authority/confidence/coverage/limitations.
- الملخص/العرض أولًا، ثم الأجزاء/الصفحات عبر inspect/paging؛ الصفحة غير المكتملة لا تثبت الغياب.
- static ≠ runtime؛ ربط الاثنين فرضية سببية؛ لا تحول عدم حدوث حدث إلى دليل على عدم حدوثه.
- `unknown` يُسجّل سؤال/جهة/ما يحسمه/الأداة/أثره.
- لا “تم/مطابق” إذا كان جزء غير مقروء/غير مختبر/غير مصرّح.

### حزمة الأدلة (مخطط)
```yaml
goal:
  target: "https://example.com"        # أو مسار/إصدار/hash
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
  source: craft.app_ledger_build       # أو rea obligations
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

- `scope: deep-authorized` لا يُستخدم في Clean؛ عزل/احذف.
- كل claim له دليل/حدود؛ لا claim بلا دليل.
- الحالات لا تُخفى: unknown/unclear/disproved/open معلنة.

## 5. إعادة البناء/القائمة/التحقق

- **القائمة من graph**: entry، IPC/bridge، نوافذ، endpoints، routes، storage/effects، native modules، قيم/حلقة.
- الحقول: `layer/target/title/must_cover/min_strength/needs_parser_type/source_node` + `owner` (module+symbol واحد) + `cases` + `verifier` (command/strength/status/result evidence).
- **السلم**: `unit-test < module-test < network-test < page-test < built-app < native-call < live-run < outside-check`.
- **الحالات**: `proven` (مالك واحد+parser حيث مطلوب+حالات كافية بقدرة كافية+verifier pass يذكر التوقع/نتيجته)، `skipped`، `built/described` وصف فقط، `unclear`، `no-owner`، `disproved`، `open`.
- `ready` فقط إذا كل التوقعات `proven/skipped`؛ `failing` عند `disproved`؛ `unclear` عند `unclear`؛ وإلا `open`.
- `app_coverage_evaluate`: نسبة proven لكل layer + فجوات + ما يحتاجه كل فجوة.
- **REA obligations/coverage**: نفس المنطق؛ differential oracle على corpus/معيار محكم، seal-before-reveal، zero tolerance على ادعاءات معلنة. يغطي ادعاءات محدودة، لا تكافؤ كامل. بدون oracle: `NOT_DETERMINED`.
- **crosswalk**: اربط CRAFT ledger وREА obligations بالclaim/subject/hash، لا بمعرّف متقابل. تضارب/فرق نطاق → `unclear` حتى يُحل.
- **لغة التقرير**: “البناء نجح” ≠ “الفحص النافذ نجح” ≠ “الادعاءات المعلنة proved” ≠ “تكافؤ كامل/مكتمل”.
- ممنوع: unit→runtime، static→runtime، visual similarity→mechanics/claims، high similarity→full equivalence، “pass” عام، “CRAFT verified”→“REA proved”.

## 6. البناء/الفحص/التحسين

- **البناء**: وكيل في `app/` بذاكرة/أدوات، stack صريح، كود جديد لا نسخ. ملفات أصل Deep فقط بترخيص/استخدام خاص + `CREDITS.md`/حدود. لا شعارات/صور/نصوص/أسماء مملوكة. الأصول المولّدة بميزانية/مفتاح. كاتب واحد.
- **Build/tests**: command حسب ما بُني فعلاً (engine موجود يفوز ثم toolchain)، لا أول stack؛ لا project مجلد منفرد يُبنى خارجه. لا اختبارات = `skipped` لا فشل؛ أداة غائبة = availability error لا فشل بناء؛ توقف/وقت يقطع/يصنّف.
- **موقع**: serve `app/dist` loopback، capture بنفس الطريقة، قارن layout (tile colors) + detail (SSIM brightness) + نص/بنية/حالات/صحة/a11y. ادعاءات: لا تمرير جانبي، لا أخطاء/404 غير موجودة في الأصل، landmarks. المجهول يمنع النجاح.
- **تطبيق/لعبة**: لقطة/UI tree، self-test حلقة أساس، console runs، `mechanics.json` قيم لا سلوك فعلي، a11y floor (أسماء/alt/لغة)، credits/استخدام خاص.
- **الإعدادات**: `good_enough=90`؛ `picture_good_enough=None` (يُبلَّغ ولا يُشترط)؛ عرضات 1440/768/390 (320–3840، ≤4)؛ `max_pages=4`؛ `max_rounds` إعداد 6 وCLI 2.
- **التحسين**: أرسل فروق مُقاسة + فجوات قائمة + أسئلة مفتوحة + حدود؛ لا جولة بلا جديد؛ توقف ready/paused/failed؛ راقب إنفاق/استخدام.
- **`--unattended`**: أول choice + رفض الموافقات، لا فعل خارج المشروع؛ لا تستخدمه لقرار إنساني/مالي حرج.
- **CLI**: كل أداة subcommand؛ exit `0/1/2/128+signal`؛ JSON/`--compact`/`jsonl`؛ strict options؛ لا env تدميري/سرّي يُطبع.
- **AgentEnv/runtime**: بيئة مستهلكة/مزرّأة، أسرار env/secret store، قراءة مرتين قبل الكتابة وback بعدها، coverage/export/تنظيف؛ GDB/Rizin/Frida قد detach/يتوقف غير محسوم؛ المتصفح/Electron passive وlimitations؛ CRAFT runtime checks/walkthrough/stand-in.
- **الملفات/النسخ**: `craft.json v11`، `build-progress v2`، `transcript v2`، `mechanics v1`، `self-test v1`، `usage v4`، `spending-holds v1`، `questions v1`، `pins v3`، `standin v2`. الأحدث تُقرأ فقط/تُرفض أو تُحفظ بحذر؛ التالف لا يُكتب فوقه؛ استخدم CLI/التطبيق، لا تعديل يدوي.

## 7. سير عمل

### A. فهم فقط (REA)
1. نطاق/ترخيص/هدف/إصدار/hash.
2. تحليل/تدقيق/استعراض حسب النوع.
3. أدلة/unknowns/limitations.
4. تقرير: ما مرّ/ما مستنتج/ما مجهول/ما فشل/ما غير متاح + خطوات تالية.

### B. إعادة بناء موقع (Clean افتراضي)
1. نطاق/stack/عرضات/معيار/جولات/ميزانية.
2. CRAFT study: capture/states/routes/README (بدون Deep-only).
3. REA اختياري: JS graph/evidence للـstatic/JS.
4. ledger/obligations من graph البناء/الأصل حسب المسار.
5. build في `app/` + checks build/tests/visual/ledger/coverage.
6. أرسل فروق/فجوات/أسئلة؛ أعد الفحص (حد جولات).
7. أغلق: coverage/statuses/unknowns/limitations/أصول/إعادة تشغيل/إنفاق.

### C. إعادة بناء تطبيق/لعبة (Deep صريح للنسخة الخاصة)
1. نطاق/ملك/تصريح/نسخة خاصة/stack/حلقة/ميزانية.
2. CRAFT Deep study: Ghidra (إن مثبت)/inventory/mechanics/JS map/console/window؛ احفظ `capture/README.md`.
3. REA: native/pseudocode/obligations + oracle محدود إن متاح.
4. build في `app/` بملفات أصل خاصة مع `CREDITS.md`/استخدام خاص.
5. checks: build + self-test + mechanics/runs/screenshots + ledger/coverage.
6. refine: فروق/فجوات/أسئلة؛ أعد.
7. أغلق: coverage + unknowns + credits + حدود + إعادة فحص.

### D. console/برنامج
- static + runtime runs بمدخلات معروفة؛ قارن exit/stdout مع معالجة أرقام/توقيت/PID؛ سجّل البيئة/الإصدار؛ ما لم يُختبر unknown.

### E. Android/Apple/firmware/native
- استخدم platform/format tools إن متاحة؛ REA native/artifact مع مزوّد. بدون أداة/مزوّد: فجوة صريحة، لا “تم”. لا تجاوز حماية/توقيع/حوكمة.

## 8. الحالة على هذا الجهاز

- `craft-anything-cli`/`cargo` غير مثبتين؛ `rea` 6.7.0 مثبت؛ Node 24.18؛ Windows x64. Ghidra/IDA/Hopper/JADX/Apktool/Frida/GDB/Rizin/pcap غير متاحة.
- `rea doctor` unhealthy بسبب محرّرات/تسجيل. CRAFT alpha؛ 315 أداة مع verified/partial/unverified (مثلاً web runtime في CLI يحتاج جلسة واحدة، لا C# decompiler، أدوات device/Frida/runtime غير مختبرة).
- يعمل/مُثبت: REA JS ثابت + ZIP inventory + .NET metadata + SQLite snapshot (حسب الإصدار)؛ CRAFT فهم مصدرية فقط.
- لم يُشغّل rebuild حقيقي (CLI/cargo غير متاح). أي “تم/مكتمل” بدون checks/ledger/claim/limits غير مقبول.

## 9. قواعد عمل/قانونية (غير قابلة للحذف)

- الهدف ملكك/مصرّح لك/سطح عام؛ واضح قبل التحليل/التشغيل/البناء.
- لا DRM/anti-cheat/تجاوز دخول/تجاوز حماية/تعديل سلوك وقائي.
- لا شعارات/صور/نصوص/أسماء/أصول مملوكة تُنسخ دون إذن؛ Deep الأصلي لنسخة خاصة مع credits وحدود.
- الأسرار في env/secret store، لا في المخرجات/الحزم/اللقطات؛ read-back بعد الكتابة؛ AgentEnv مستهلكة؛ لا نشر/مشاركة بذرة/بيئة حقيقية.
- كاتب واحد؛ لا تُعدّل `app/` من جهتين؛ لا تُثبّت/حدّث أدوات/محرّرات/نشر/إنتاج بدون موافقة صريحة.
- لا “pass” عام؛ اذكر النطاق/السلطة/الحدود/المجهول. `INSUFFICIENT`/`NOT_DETERMINED` صحيحة.
- الملفات التالفة/الأحدث تُحفظ/تُرفض بحذر، لا تُكتب فوقها.

## 10. قائمة تحقق

قبل:
- [ ] الهدف/النسخة/hash/الملكية/التصريح، Clean/Deep، النوع، الـstack، معيار الجاهزية، الميزانية.
- [ ] لا DRM/anti-cheat/دخول، والأصول مملوكة/مصرّح بها.
- [ ] إصدار/أدوات/مزوّدون فعلية، لا من الذاكرة.

أثناء:
- [ ] حزمة أدلة واحدة/scope صحيح/hash/version/limitations.
- [ ] ledger/obligations بـowner/parser/cases/verifier وstrength مناسب.
- [ ] checks: build/tests + visual/app/game/console + ledger/coverage + claim check إن متاح.
- [ ] unknown/غائب/متخطى مصنّف، لا يُحوَّل إلى نجاح.
- [ ] تحسين بفروق مُقاسة، بلا جولة بلا جديد؛ كاتب واحد.
- [ ] جلسات/أدوات أُغلقت/تصدّرت/تنظّفت؛ لا أسرار/بيانات هوية.

بعد:
- [ ] تقرير يفصل: build passed / checks passed / claims proved / full equivalence not determined.
- [ ] coverage/statuses/فجوات/unknowns/limitations/أصول/إعادة تشغيل/إنفاق.
- [ ] لا “مكتمل/REA verified/CRAFT done” بلا أدلة وحدود.

## 11. المراجع

- `rea.md` + `rea-references/SKILL.md` + `references/*.md` + docs REA (targets/CLI/evidence/MCP/recovery/coverage/obligations/differential/AgentEnv/runtime).
- `craft-anything.md` + مستودع `storytold/craft-anything`: `docs/tools.md`، `docs/tool-status.md`، `docs/file-formats.md`، `docs/cli.md`، `crates/ai/src/rebuild/*`، `crates/analysis/src/js_ledger.rs`.
- ملفات المهارة: `reverse-engineer-anything.md` (نسخة قديمة/مستقلة)، `craft-anything.md`، `rea.md`.
