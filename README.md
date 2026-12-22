# RE المطلقة — RE Absolute

**Understand anything. Rebuild what matters. Verify only what you can prove.**

RE المطلقة هي مهارة واحدة تدمج **REA** (فهم/تحليل/تفكيك بأدلة، وقائمة توقعات وتحقق) مع **Craft Anything** (دراسة/بناء/فحص/تحسين نسخة جديدة) في مسار عملي واحد: نطاق وترخيص ← دراسة وأدلة ← قائمة تحقق ← بناء ← فحص ← تحسين ← تقرير وتهاندوف.

> الإجابة الصادقة هي المنتج: “ما مرّ، ما مستنتج، ما مجهول، ما فشل، ما غير متاح” — لا “تم” بلا دليل.

---

## ما هي RE المطلقة؟

مهارة عمل للوكلاء والبيئات التي تريد تحليل برنامج أو موقع أو لعبة أو ملف، وإعادة بناء جزء أو كامل، والتحقق من النتيجة على ادعاءات محدودة.

- **REA** يقود: رسم graph، أدلة `observed/inferred/unknown`، حدود التغطية، التزامات إعادة بناء، تحقق differential على ادعاءات معلنة، وAgentEnv للرصد/العزل.
- **Craft Anything** يقود: دراسة هدف (Clean room افتراضياً/Deep صريح)، بناء في `app/` بوكيل برمجة، فحص مُقاس (visual/self-test/runs/ledger)، وتحسين بجولات.
- **RE المطلقة** تدمج الاثنين: REA يشرح ويُثبت ادعاءات محدودة، وCRAFT يبني ويقيس ويحسّن. لا يُفترض أن أحدهما غطاء للآخر.

### لماذا “المطلقة”؟

لأن النطاق التقني واسع: منصات/صيغ/لغات/stacks متعددة، تحليل ثابت وتشغيلي، Clean/Deep، وفهم/بناء/تحسين. “بلا قيود اصطناعية” لا تعني بلا شروط: شروط الجوء/القانون/الأمن (ملك أو تصريح، لا DRM/anti-cheat/تجاوز دخول، لا نسخ أصول مملوكة) هي متطلبات مشروعية/أمان، لا تقييداً على قدرة المهارة.

---

## ما يمكنها أن تفعله

### فهم وتحليل
- فهم JS/Electron (graph، modules، IPC، endpoints، exports، source maps/bundles).
- تحليل native/PE/ELF/Mach-O، .NET، Java/JAR، Android، Apple، firmware/حزم، console، data/SQLite، pcap، WASM — حسب الأدوات/المزوّدين المتاحة.
- سؤال “كيف يعمل هذا الميزة/الكود/الثنائي؟” مع أدلة وحدود.
- مقارنة نسخة/بناء/bundle/source، وتتبع ميزة من واجهة مستخدم إلى تأثير.
- رصد runtime اختياري في بيئة معزولة، مع read-back/audit للكتابات.

### إعادة بناء/تحسين
- دراسة موقع: لقطات/حالات/مسارات/HAR/JS (حسب Clean/Deep).
- دراسة تطبيق/لعبة/برنامج: triage، inventory، Ghidra إن وُجد، mechanics/self-test/console runs.
- بناء مشروع جديد في `app/` ب stack صريح، كود جديد، وملفات أصل Deep فقط بترخيص/استخدام خاص.
- فحص: build/tests، website visual عند عرضات، app/game/screens، console runs، self-test حلقة أساس، a11y floor، credits/استخدام خاص.
- قائمة توقعات (ledger) بـowner/parser/cases/verifier، وسلم قوة من unit-test إلى outside-check، وحالات `proven/open/disproved/unclear/skipped/no-owner`.
- تحسين بجولات مبنية على فروق مُقاسة، مع حد جولات وميزانية/إنفاق.

### تعمل مع الوكلاء
- تُقرأ كـ`AGENTS.md`/`SKILL.md`/rule/prompt حسب الوكيل.
- تدعم MCP/CLI إذا كان الوكيل يدعمها، وإلا prompt جاهز.
- تُنتج تقريراً يفصل: build passed / checks passed / claims proved / full equivalence not determined.

---

## كيف تعمل: 7 بوابات

1. **النطاق والترخيص**: الهدف/النسخة/hash، الملكية/التصريح، Clean/Deep، النوع، الـstack، معيار الجاهزية، الميزانية، ما يُقبل كدليل.
2. **الدراسة/الأدلة**: CRAFT study + REA evidence؛ حزمة أدلة واحدة (scope/hash/version/claims/unknowns/limitations). لا تُدخل Deep-only في Clean.
3. **القائمة/التحقق**: ledger/obligations من graph/سلوك؛ owner واحد، parser حيث مطلوب، cases بقدرة كافية، verifier pass. سلم القوة: `unit-test < module-test < network-test < page-test < built-app < native-call < live-run < outside-check`.
4. **البناء**: CRAFT في `app/`؛ كود جديد، لا نسخ؛ ملفات أصل Deep فقط بترخيص/استخدام خاص + credits؛ كاتب واحد.
5. **الفحص**: build/tests + visual/app/game/console + ledger/coverage + claim check إن متاح. المجهول/الأداة الغائبة/الاختبار المتخطى لا يعد نجاحاً؛ الأداة الغائبة خطأ availability لا فشل بناء.
6. **التحسين**: أرسل فروق/فجوات/أسئلة مفتوحة؛ لا جولة بلا جديد؛ توقف ready/paused/failed؛ راقب الإنفاق.
7. **الإغلاق**: coverage/statuses/unknowns/limitations/أصول/إعادة تشغيل/إنفاق. افصل بين مستويات النجاح.

### قواعد لا تُكسر
- `observed`/`inferred`/`unknown` صريحة؛ `unknown` يُسجّل سؤاله/جهته.
- static ≠ runtime؛ ربط الاثنين فرضية سببية، لا دليل.
- `pass` على ادعاءات معلنة/سلطة مقارنة، لا تكافؤ كامل. `INSUFFICIENT`/`NOT_DETERMINED` صحيحة.
- لا DRM/anti-cheat/تجاوز دخول/تجاوز حماية.
- لا شعارات/صور/نصوص/أسماء/أصول مملوكة دون إذن.
- الأسرار في env/secret store؛ AgentEnv مستهلكة؛ لا نشر/مشاركة بذرة/بيئة حقيقية.
- كاتب واحد؛ لا تعديل `app/` من جهتين.
- لا تثبّت/حدّث/نشر/إنتاج بدون موافقة صريحة.

---

## البدء السريع

### 1) مع وكيل يستخدم ملفات مشاريع
- ضع `SKILL.md` و`AGENTS.md` (أو نسخته) في جذر المشروع/الإعدادات، وأرفق `re-absolute.md` كمرجع كامل.
- أو انسخ الملف المناسب من `agents/` إلى مسار الوكيل (انظر `agents/README.md`).
- اطلب من الوكيل: “اقرأ `SKILL.md`/`AGENTS.md` أولاً، ثم نفّذ المسار المطابق لهدفّي”.

### 2) مع أدوات REA / Craft Anything
- REA: `rea capabilities`، `rea doctor`، `rea analyze-javascript-application <path> --json`، `rea analyze ...` حسب النوع.
- Craft Anything: `craft-anything-cli commands/doctor/rebuild ...` إن كان مثبتاً.
- إذا كانت الأداة/المزوّد غير متاحة: سجّل الفجوة، واصل ما هو ممكن، ولا تُحوّل الغياب إلى “نجاح”.
- الإصدارات/المحركات تُتحقق فعلياً (`--help`/capabilities/version)؛ لا تفترض من الذاكرة.

### 3) أمثلة طلبات
- “أدرس هذا الموقع Clean room، وابنِ نسخة static CSS/JS، فحص لقطات 1440/768/390، وlist الفروق.”
- “فهم هذا الـbundle JS واكتب ledger توقعات IPC/endpoints/routes؛ لا تبني بعد.”
- “أعِد بناء هذه اللعبة Deep (نسختي الخاصة) مع mechanics/self-test، والتقط عند كل حالة.”
- “افحص هذا الثنائي native؛ إذا لم يتوفر مزوّد/أداة، قل ما هو غير متاح وما يلزم.”

---

## التكامل مع وكلاء سطح المكتب

لا يوجد ملف/اتفاق واحد لكل الوكلاء؛ استخدم **القاعدة العامة** + **المحول المناسب**. المستودع يوفّر:

| الوكيل/المنصة | أين يُضع عادة | الملف/الملاحظة |
|---|---|---|
| Claude Code | `CLAUDE.md` أو `agents/claude-code/CLAUDE.md` | اقرأ `AGENTS.md`/`SKILL.md` أولاً |
| Cursor | `.cursor/rules/*.mdc` | `agents/cursor/re-absolute.mdc` |
| OpenAI Codex | `AGENTS.md` في الجذر/المشروع | `agents/codex/AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` | `agents/copilot/copilot-instructions.md` |
| OpenCode | `AGENTS.md` | `agents/opencode/AGENTS.md` |
| Gemini CLI/آخرون | `GEMINI.md`/custom instructions | انسخ القاعدة العامة أو `agents/generic-prompt.md` |
| محادثة عامة (ChatGPT/Claude/Gemini...) | prompt جاهز | `agents/generic-prompt.md` |
| وكيل يدعم MCP/CLI | اتصال/أدوات | اربط REA/Craft Anything حسب ما يدعمه الوكيل |

- “جميع وكلاء سطح المكتب” عملياً يعني: اتفاقيات ملفs مختلفة؛ المحولات في `agents/` تعالج الأكثر شيوعاً، والقاعدة العامة في `AGENTS.md` تعمل مع أي وكيل يقرأ ملفات/project instructions.
- إذا كان الوكيل يدعم MCP/Skills، فالأفضل ربط الأدوات الفعلية (REA/Craft) بدلاً من الاعتماد على الوصف فقط.
- تحقّق من اسم/مسار الملف في إصدار الوكيل؛ قد يختلف.

---

## هيكل المستودع

```text
.
├── README.md                 # هذا الوصف/الدليل
├── SKILL.md                  # واجهة المهارة للوكلاء (frontmatter + operating contract)
├── AGENTS.md                 # قاعدة عامة للوكلاء
├── re-absolute.md            # المهارة المدمجة الكاملة
├── rea.md                    # REA مستقلة
├── craft-anything.md         # Craft Anything مستقلة
├── agents/                   # محولات للوكلاء/prompt جاهز
├── references/rea/           # مراجع REA الرسمية (SKILL.md + references)
└── .gitignore
```

---

## الحالة والحدود على هذا الجهاز

- `craft-anything-cli`/`cargo` غير مثبتين؛ `rea` 6.7.0 مثبت، Node 24.18، Windows x64. Ghidra/IDA/Hopper/JADX/Apktool/Frida/GDB/Rizin/pcap غير متاحة.
- `rea doctor` قد يُظهر unhealthy بسبب محرّرات/تسجيل. CRAFT alpha؛ 315 أداة مع verified/partial/unverified.
- المستودع يحتوي **مهارات/مستندات**، لا binary محرّك. لا يُنشئ build/تحليل تلقائي بدون تثبيت/ربط الأدوات.
- لا تعلن “مكتمل/REA verified/CRAFT done” بدون checks/ledger/claim/limits.

---

## الأمان/القانون/الإسناد

- ادرس ما تملكه/مصرّح لك به/سطحه العام. لا DRM/anti-cheat/تجاوز دخول.
- لا نسخ أصول/أسماء/شعارات مملوكة؛ Deep الأصلي لنسخة خاصة مع credits/حدود.
- الأسرار/البيئة الحقيقية: env/secret store، read-back، AgentEnv مستهلكة، لا نشر/مشاركة.
- المراجع: `morluto/rea` (MIT) و`storytold/craft-anything` (Apache-2.0)؛ المراجع محفوظة في `references/rea/` مع الإشارة إلى المصدر. اختبر التراخيص/الإسناد قبل إعادة نشر أي محتوى ثالث.
- الترخيص الخاص بهذا المستودع: يُضاف صريحاً قبل النشر العام (لم يُحدَّد بعد).

---

## الترخيص

المستودع عام، لكن الظهور العام لا يُنشئ ترخيص إعادة استخدام. لم يُختار `LICENSE` بعد؛ أضف MIT/Apache-2.0/أخرى عند قرارك. حتى ذلك، تُحترم حقوق الصاحب ولا يُفترض ترخيص عام لإعادة الاستخدام/التعديل/التوزيع.
