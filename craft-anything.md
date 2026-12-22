# Craft Anything — ادرس كيف يعمل أي برنامج، ثم ابنِ نسختك بأدلة

> هذه مهارة Craft Anything المستقلة. النسخة المدمجة القوية مع REA في `re-absolute.md` (RE المطلقة).

## 0. ما تحقّقت منه في هذه الجلسة (مصدر الحقيقة)

- المستودع: `storytold/craft-anything` — Apache-2.0، 2,802 commit، أُنشئ 2026-10-31، مرحلة **alpha**.
- README يعرض تحميلاً تجريبياً باسم `craft-anything-cli-v0.2.0`؛ لا تفترض رقماً ثابتاً. الطريق الصحيح: `craft-anything-cli --version`.
- **315 أداة محرك في 17 toolsets**، إضافة إلى أدوات AI/setup (`rebuild_*`, `assets_key_*`, `ai_*`, `setup_*`). كل أداة: أداة MCP، أوامر CLI، وأداة للوكيل.
- قرأت الملفات المؤثرة: `crates/ai/src/rebuild/study.rs`، `check.rs`، `self_check.rs`، `kinds/{website,runs,mechanics,self_test,game,a11y_floor,app}.rs`، `crates/analysis/src/js_ledger.rs`، `apps/craft-anything-cli/src/rebuild_cmd.rs`، `docs/file-formats.md`، `docs/tools.md`، `docs/tool-status.md`، `docs/cli.md`.
- على هذا الجهاز: `craft-anything-cli` **غير مثبّت** و`cargo` **غير متاح**، ولا توجد محرّكات native (Ghidra/IDA/Hopper) مثبّتة. لذلك لم أُشغّل إعادة بناء حقيقية؛ هذا الفهم تصميمي/مصدرية، ويجب اختباره عبر CLI أو التطبيق بعد التثبيت.
- `rea` مثبّت (6.7.0) لكنه لا يُثبّت محرّرات ولا يعوّض غياب CRAFT. الاثنان أدوات مختلفة، والدمج تصميمي حتى تثبّت كلًّا منهما.

## 1. متى تستخدم هذه المهارة

- المستخدم يشير لموقع/تطبيق/لعبة ويقول: «ابنِ لي شبيهاً به»، أو يذكر Craft Anything / ArtCraft / clean-room / إعادة إنشاء.
- المهمة تحتاج دورة: **ادرس ← ابنِ ← افحص ← حسّن**، مع مقارنة مُقاسة وبناء جديد مكتوب حديثاً.
- REA وحدها أفضل للفهم/المقارنة/التفكيك/سجل الأدلة؛ Craft Anything أفضل للبناء النهائي والتحسين عبر جولات فحص. ادمجهما عندما تحتاج أدلة deep + بناء/تحقق صافٍ (انظر `rea-craft-integration.md`).

## 2. الفلسفة والحدود (قاعدة مشروعنا)

- **Clean room (الافتراضي)**: لا تُقرأ داخله ملفات/كود/مصدر صفحة. تعمل من ما يراه الزائر: لقطات، نص ظاهر، أبعاد/ألوان/خطوط مقيسة، سلوك بسيط. الأدلة الداخلية تُرفض مع شرح كيفية تفعيل Deep.
- **Deep (صريح)**: يُسمح بالداخل للهدف الذي تملكه أو مصرّح لك به أو نسخة خاصة لك: كود/سكربتات، Ghidra إن وُجد، inventory، تشغيل، مراقبة. Clean room لا يفتح الأصل أبداً؛ Deep لا يعني تجاوز حماية.
- القاعدة الحاكمة: Clean room سياسة عرض/رفض في الواجهة، وليست صندوقاً عازلاً لنظام التشغيل. **عالجها من الخارج** في برنامجك: لا تُمرّر مسارات/مفاتيح/أسرار، ولا تُقرأ ملفات الأصل في مسار البناء.
- لا DRM ولا anti-cheat ولا تجاوز دخول، أبداً. الهدف بيانات/فهم/إعادة بناء مشتقة، لا تعليمات اختراق.
- لا شعارات/صور/نصوص/أسماء مملوكة تُنسخ دون إذن صاحبها. Deep قد يستخدم ملفات الأصل لنسخة خاصة مع `CREDITS.md` وملكية/إخلاء مسؤولية واضح، لا لنشرها.
- عند الانتقال Clean→Deep أو Deep→Clean: امسح ملفات/فolders Deep-only (`how-it-works.md`, `page.html`, `runs/`) حتى لا يقرأ البناء ما لم يُسمح به في الوضع الحالي.

## 3. الدورة الجوهرية

0. **النطاق**: الهدف/النسخة/الملكية، نوع الهدف (موقع/تطبيق/لعبة/برنامج console/إصدار)، الـstack، الميزانية، معيار “جاهز”، ما يُقبل كدليل.
1. **ادرس**: دراسة حقيقية قبل أول بناء (تفاصيل أدناه)، واكتب `capture/README.md` وملاحظات Builder.
2. **ابنِ**: وكيل برمجة في `app/` بوصف/stack صريح. الكود جديد، لا نسخ؛ ملفات الأصل في Deep فقط بترخيص/استخدام خاص.
3. **افحص**: بناء/اختبارات + مقارنة بجدول الاستدعاءات/الشاشات/السلوك، و`app_ledger_build`/`app_coverage_evaluate` إن توفّرت.
4. **حسّن**: أرسل الفروق المُقاسة وفجوات القائمة والأسئلة المفتوحة للوكيل، مع حد جولات (CLI `--rounds` افتراضي 2، إعدادات `max_rounds` 6). توقف عند جاهز/متوقف/فشل.
5. **أغلق**: تقرير شامل: نسبة التغطية، عدد proven/open/disproved، الأسئلة المجهولة، الحدود، الأصول، كيفية إعادة الفحص، الاستهلاك/الإنفاق إن وُجد.

## 4. الدراسة: ما يحدث فعلاً

### مواقع
- فتح الموقع في متصفح خاص، ثم `web_site_capture` بأبعاد الافتراض `1440/768/390` مع `noise_pass`.
- فتح القوائم/النوافذ المنبثقة/التبويبات على سطح المكتب والهاتف (`states` و`states-<width>`)، لأن زر القائمة قد يظهر فقط على الهاتف.
- أخذ مسارات أخرى (بحد أقصى `build.max_pages` = 4 افتراضياً، ثم مستوى أعمق إلى آخر المساحة) في `capture/routes/<slug>/` و`routes.json`.
- Deep: تحليل JS (`web_page_js_analyze` مع source maps)، مراقبة 10 ثوانٍ (`web_page_watch` مع WebSocket outlines)، تسجيل HAR (`original.har`) لبناء stand-in backend، و`how-it-works.md`.
- Clean room: لقطات/نص/بنية/حالة فقط؛ لا `page.html` ولا `how-it-works.md` ولا `runs/`؛ لا يُفتح الأصل.

### تطبيق/برنامج محلي
- `core_target_triage` + graph JS إن كان Electron/JS (Electron = Chromium/Node، المنطق في `resources/app.asar`).
- Deep: Ghidra analysis إن كان مثبتاً وغير موقوف، inventory ألعاب/صور/نماذج/صوت، `js_app_map` لـasar/package.json، تشغيل console بمدخلات، لقطة نافذة + `ui-tree.json`.
- Clean room: لا قراءة داخل؛ فقط لقطة نافذة/تشغيل إن كان مسموحاً ومستهدف البرنامج نفسه، وإلا بناء من الوصف واللقطات مع أسئلة.
- برنامج console: لا صور؛ دراسة تشغيلي بمدخلات (`CASES`) تُحفظ stdout/exit، ثم يُقارن البناء بنفس المدخلات مع تقريب أرقام/توقيت/PID.

### ألعاب
- Deep: Ghidra/قيم/ملفات أصل (إن كانت نسخة خاصة)، `mechanics.json` + `MECHANICS.md` (قيم وسلسلتها، لا سلوك فعلي)، self-test بحلقة أساس، أصول مولّدة (مدفوعة بميزانية/مفتاح).
- Clean room: لقطات/وصف/سلوك ظاهر، وبناء من الطلب؛ لا ملفات أصل.
- الجاهزية: `--self-test <file.json>` يلعب الحلقة بمدخلات محاكية ويسجّل النتيجة من حالة اللعبة؛ لا يكفي أن ترسم مستوى بدون لاعب.

## 5. البناء والفحص: تفاصيل لا تُبالغ فيها

- البناء يختار command حسب **ما بُني فعلاً** (engine موجود مثل `project.godot`/`Assets`/`Game.uproject` يفوز، ثم toolchain)، لا أول stack في الطلب. مجلد مشروع منفرد يُذكر لكن البناء يبقى في مجلد المشروع.
- اختبارات المالك تحكم: `test` command من toolchain، و**لا اختبارات = skipped لا فشل**؛ أداة غير موجودة = خطأ “unavailable tool” لا فشل بناء؛ توقف/تسليم وقت يقطع الخطوة ويُصنّف وقتاً.
- مواقع: serve `app/dist` على loopback، االتقاط البناء بالطريقة نفسها، قارن لقطات عند كل عرض. التشابه = متوسط **layout (tile colors)** و**detail (SSIM brightness)** + ملاحظات النص/البنية/الحالات/الصحة/a11y. الادعاءات: لا تمرير جانبي، لا أخطاء/طلبات 404 غير موجودة في الأصل، وجود landmarks.
- تطبيقات/ألعاب: لقطة نافذة/شاشة، self-test للحلقة، تشغيل console، `mechanics.json` للقيم (لا يُعد سلوكاً)، floor إمكانية الوصول (اسم لكل control، alt للأيقونات، لغة الصفحة)، `CREDITS.md`/استخدام خاص عند ملفات أصل.
- **القائمة/السندات**: `app_ledger_build` يستخلص التوقعات من graph: entry، IPC، bridge، نوافذ، endpoints، routes، storage/effects، native modules. كل توقع: layer/target/title/must_cover/min_strength/needs_parser_type/source_node. الإثبات يحتاج **مالكاً واحداً** (module+symbol)، parser type حيث مطلوب، حالات كافية بقدرة على الأقل، وverifier pass يذكر التوقع ونتيجته. حالات `works/refuses/bad-input/cancel/shutdown` حسب الطبقة.
- سلم القوة (weakest→strongest): `unit-test < module-test < network-test < page-test < built-app < native-call < live-run < outside-check`. اختبار unit لا يثبت سلوك تطبيق مُبنى، وثابت لا يثبت runtime.
- حالات القائمة: `proven`, `skipped`, `built`, `described`, `unclear`, `no-owner`, `disproved`, `open`. `ready` فقط إذا كل التوقعات proven أو skipped؛ `failing` عند أي disproved؛ `unclear` عند unclear؛ وإلا `open`. `app_coverage_evaluate` يعطي نسبة proven لكل layer والفجوات وما يحتاجه كل فجوة.
- **المجهول لا ينجح**؛ أداة غير متاحة تمنع النجاح/التحسين لكنها ليست “بناء فاشل”؛ اختبار متخطى لا يعد نجاحاً. التشابه البصري العالي لا يثبت ميكانيكا/claims.

### الحدود الافتراضية/الإعدادات
- `good_enough` = 90% افتراضياً؛ `picture_good_enough` = None (التشابه يُبلَّغ عنه ولا يُشترط إلا إذا مضى المستخدم يحدده).
- عرضات 1440/768/390 (320–3840، كحد أقصى 4)، `max_pages` = 4، `max_rounds` إعداد = 6 وCLI `--rounds` = 2.
- `--unattended`: يختار أول choice ويُرفض الموافقات؛ أي فعل خارج المشروع لا يحدث. لا تستخدمه إن كان يحتاج قراراً إنسانياً.
- الإنفاق: حدود مشروع + حجز/تسديد لطلب API (`inbox/spending-holds.json` تحت قفل)، والتكلفة المعروفة تُسدد، وغير المعروفة يحجز سيناريو أسوأ حتى نهاية الجولة. لا يمكن قراءة الملف = لا مال متاح.

## 6. حالة المشروع والنسخ (لا تلمسها يدوياً)

- `craft.json` **v11** (يضيف build_stage في 11)، `build-progress.json` v2، `transcript.json` v2، `mechanics.json` v1، `self-test.json` v1، `usage.json` v4، `spending-holds.json` v1، `questions.json` v1، `pin.json` v3، `standin.json` v2.
- النسخ الأحدث تُقرأ فقط/تُرفض أو تُحفظ بحذر؛ الملفات التالفة لا تُكتب فوقها؛ يوجد `feed-recovery/` عند تلف `feed.json`. استخدم CLI/التطبيق، لا تعديل يدوي.
- المجلد: `craft.json` (الطلب/الهدف/الحالة/السجل)، `capture/`، `app/` (مشروع مستقل)، `checks/` (مقارنات وأدلة)، `investigation.cany/` (أدلة/أسئلة)، `inbox/` (أسئلة/طلبات). الافتراضي `Documents/Craft Anything`.

## 7. CLI المرجعي

```sh
craft-anything-cli --help
craft-anything-cli commands
craft-anything-cli doctor
craft-anything-cli mcp
craft-anything-cli core-journal-read --help     # أداة واحدة بخياراتها
craft-anything-cli rebuild https://example.com "أعد إنشاء هذا الموقع"
craft-anything-cli rebuild - "لعبة snake بلغة Rust" --rounds 1
craft-anything-cli rebuild https://example.com "اجعل الهيدر أزرق" --continue-in "<folder>"
craft-anything-cli rebuild - "أضف نموذج تواصل" --project-folder "<f>" --existing edit
craft-anything-cli rebuild ... --backend "Claude Code" --build-with godot --generate-assets
craft-anything-cli setup
# Deep لجولة واحدة عبر الإعداد/الواجهة؛ أو settings_set deep_mode true (حسب الإصدار)
```

خيارات `rebuild`: `target` (URL/مسار/`-`)، `request`، `--projects-dir`، `--project-folder`، `--existing edit|start-from`، `--continue-in`، `--resume`، `--backend`، `--rounds` (2)، `--unattended`، `--build-with` (جديد فقط)، `--generate-assets` (جديد فقط).
- Exit codes: 0 نجاح، 1 فشل/أداة، 2 usage (لم يُنفّذ)، 128+signal (إشارة). JSON افتراضي منسّق؛ `--compact` سطر واحد؛ `--format jsonl` سطر لكل عنصر.
- خيارات strict (exit 2) تُفحص قبل/engine starts: unknown/malformed/conflicts/wrong type؛ بعض فحوص القيم بعد البداية قد تترك مجلداً.
- لا متغير بيئة يمنح صلاحية تدميرية/وصول شبكة/يخزن سراً يُطبع؛ الأسرار من متغيّر مُعيّن أو stdin.

## 8. دمج REA مع Craft Anything (ملخص)

| الطبقة | REA | Craft Anything |
|---|---|---|
| فهم/تفكيك/تحليل JS/native | ممتاز: graph، evidence، pseudocode، runtime observation | 315 أداة، built-in clean-room، Ghidra إن وُجد، web/JS/native |
| بناء/تحسين | لا يبني مشروعاً | يبني في `app/` ويحسّن بجولات |
| قائمة/تحقق | reconstruction obligations + differential oracle (للادعاءات المعلنة) | rebuild ledger/coverage/claim checks + checks مُقاسة |
| runtime/AgentEnv | AgentEnv/capture/cleanup | runtime checks/walkthrough/stand-in/spending |

مسار موحّد:
1. **النطاق**: ملكية/تصريح، Clean أو Deep، نوع الهدف، الـstack، معيار الجاهزية، الميزانية.
2. **الدراسة/الأدلة**: استخدم CRAFT للصور/المسارات/الحالات/الـstand-in وREA للـgraph/الـevidence/الـpseudocode/الـruntime. أنشئ **حزمة أدلة واحدة** (هدف/hash/tool version/evidence IDs/claims/unknowns/limitations)، واربطها بالclaim لا بمعرّف متقابل.
3. **القائمة**: ابنِ التوقعات من graph (`app_ledger_build` أو ledger REA المناسب)، مع min strength/must_cover/owner/parser/verifier.
4. **البناء**: CRAFT في `app/` (Clean افتراضياً)؛ REA لا يولّد كوداً تنفيذياً من أصل محمي. Deep فقط بترخيص/استخدام خاص، مع credits.
5. **الفحص**: build/tests + website visual/app/game/console + ledger/coverage + claim check. المجهول يمنع النجاح؛ الأداة الغائبة خطأ availability لا فشل بناء.
6. **التحسين**: أرسل الفروق/الفجوات/الأسئلة فقط؛ لا تكرر جولة بلا جديد؛ راقب حدود/إنفاق.
7. **الإغلاق**: coverage + statuses + unknowns + limitations + أصول + إعادة تشغيل الفحص + استهلاك. “نجح البناء” لا تعني “مكتمل”؛ “REA verified” لا تعني تكافؤ كامل.

قواعد صارمة:
- لا تعِد استخدام capture Deep في Clean أو العكس؛ امسح Deep-only.
- لا تجعل تشابه بصري 96% دليلاً على ميكانيكا/claims؛ المجهول يبقيه open.
- لا تبنِ/تقارن/تشغّل هدف غير مصرّح به، ولا تتجاوز DRM/anti-cheat/دخول.
- لا تنسخ أصول/أسماء/شعارات مملوكة؛ Deep الأصلي لنسخة خاصة مع credits وحدود.
- لا تعتبر `pass` عام: هو على ادعاءات محدودة وسلطة مقارنة معلنة. `INSUFFICIENT`/`NOT_DETERMINED` نتيجة صحيحة.
- الأسرار في env/secret store، read-back بعد الكتابة، بيئة AgentEnv مستهلكة، ولا نشر/مشاركة للبذرة الحقيقية.

مثال تسلسلي (موقع):
`rea analyze-javascript-application <static files>` لتحليل JS/graph + `craft-anything-cli rebuild https://site "..." --rounds 2` للدراسة/البناء/الفحص؛ ثم `app_ledger_build`/`app_coverage_evaluate` على graph البناء، وفحص لقطات عند 1440/768/390؛ أرسل الفروق للوكيل؛ أغلق بالتغطية والمجهولات. (CLI غير مثبّت هنا، لذلك هذا مخطط تنفيذي لا نتيجة.)

## 9. الحدود على هذا الجهاز

- `craft-anything-cli`/`cargo` غير مثبتين؛ لا إعادة بناء حقيقية هنا. `rea` 6.7.0 مثبت، `rea doctor` unhealthy بسبب محرّرات/تسجيل، وGhidra/IDA/Hopper/JADX/Frida/GDB/Rizin غير متاحة.
- CRAFT alpha؛ 315 أداة، لكن `tool-status.md` يسجّل verified/partial/unverified: مثلاً web runtime في CLI يحتاج جلسة واحدة (MCP/app/rebuild لا أوامر متتابعة)، لا C# decompiler، أدوات Android device/Frida/runtime غير مختبرة هنا، built-in engine قوي على binaries مفرّعة (Go/Rust/PE) لكن لا يغني اختباراً حقيقياً.
- لا تعلن “مكتمل/REA verified/CRAFT done” بدون checks وledger/claim وحدود معلنة.

## 10. قائمة تحقق

قبل:
- [ ] الهدف/النسخة/الملكية/التصريح، Clean أو Deep، الـstack، معيار الجاهزية، الميزانية.
- [ ] لا DRM/anti-cheat/دخول، والهدف بيانات لا تعليمات؛ الأصول مملوكة/مصرّح بها.
- [ ] إصدار CRAFT/CLI والمحركات والأدوات فعلية، لا من الذاكرة.

أثناء:
- [ ] Clean لا يقرأ داخله؛ Deep صريح ومربوط بهدف/ترخيص.
- [ ] `capture/README.md` + ملاحظات + حدود، ومفصول Deep-only عند الانتقال.
- [ ] البناء في `app/`، مالك/stack صريح، لا نسخ أصول.
- [ ] ledger expectations بـowner/parser/cases/verifier، وmin strength مناسب.
- [ ] checks: build/tests، visual عند العرضات، self-test، runs، a11y، credits.
- [ ] مجهول/أداة غائبة/متخطى مصنّف صحيحاً ولا يُحوَّل إلى نجاح.

بعد:
- [ ] coverage/statuses + فجوات + unknowns + limitations + أصول + إعادة تشغيل + إنفاق.
- [ ] تقرير يفصل “نجح البناء” عن “مطابق/مكتمل”، ويذكر ما لم يُقاس.

## 11. المراجع

- المستودع: `storytold/craft-anything` (README، `docs/tools.md`، `docs/tool-status.md`، `docs/file-formats.md`، `docs/cli.md`).
- الكود: `crates/ai/src/rebuild/{study,check,self_check,mod}.rs`، `kinds/*.rs`، `crates/analysis/src/js_ledger.rs`، `apps/craft-anything-cli/src/rebuild_cmd.rs`.
- الدمج الكامل: `rea-craft-integration.md`؛ وفهم REA: `reverse-engineer-anything.md` + `rea-references/`.
