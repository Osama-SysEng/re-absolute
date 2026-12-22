# RE — هندسة عكسية بأدلة (مهارة مستقلة)

## 0. ما هذه المهارة

- المصدر: `morluto/rea` — MIT، مستودع `github.com/morluto/rea`، والمهارة الرسمية `reverse-engineer-anything` v64 في `rea-references/SKILL.md`.
- REA ليس “أداة فك” واحدة بل دورة: **وجّه ← افحص/استعرض ← سجّل أدلة ← ابنِ/قارن ← تحقّق ← أغلق/صدّر**.
- الهدف: فهم كيف يعمل برنامج/موقع/لعبة/ملف، وإظهار الدليل، وبناء نسخة أو تعديلاً مُختبراً على ادعاءات محدودة — لا انطباعات ولا “نجاح عام” بلا دليل.
- المهارة مستقلة عن Craft Anything؛ الدمج الكامل في `re-absolute.md` (RE المطلقة).

## 1. متى تستخدم

- يُطلب فهم/تحليل/تفكيك/مقارنة نسخة، أو “كيف يعمل هذا الميزة/الكود/الثنائي/الملف”.
- يُطلب إعادة بناء جزء أو تطبيق كامل، ويحتاج سلم أدلة/قائمة توقعات/تحقق.
- توجد عينة/ملف/هدف محدد بامعترف أو مسار/إصدار، والملكية/التصريح واضحان.
- تريد تحليلاً statically فقط أو runtime اختياريًا، مع حدود صريحة.

لا تستخدمها لتجاوز DRM/anti-cheat/دخول، أو للوصول إلى بيانات/أنظمة لا تملكها/لا مصرّح لك، أو لنسخ أصول/أسماء/شعارات مملوكة.

## 2. الفلسفة والحدود الجوهرية

- **الأدلة أولاً**: كل نتيجة ذات `evidence_id` و`parent_evidence_id` و`authority` و`confidence` و`coverage` و`limitations`.
- **ثلاث حالات فقط**: `observed` (مرصود)، `inferred` (مستنتج)، `unknown` (غير معروف). `unknown` يُسجّل سؤاله/جهته، لا يُخفى.
- **الملخص أولاً**: اقرا الملخص/العرض ثم الصفحات/الأجزاء المطلوبة فقط عبر `inspect_analysis_view`/paging. لا تُعِد إنتاجاً بلا سبب.
- **الصفحة غير المكتملة لا تثبت الغياب**؛ غياب الدليل قد يكون حدود أداة/وصول.
- **Static ≠ runtime**: التحليل الثابت لا ينفّذ الكود؛ الـruntime قد يكتب/يتصل/يغيّر حالة. الربط بينهما فرضية سببية، لا دليل.
- **Pass محدود**: النجاح على ادعاءات معلنة وسلطة مقارنة معلنة، لا تكافؤ كامل. `INSUFFICIENT`/`NOT_DETERMINED` نتيجة صحيحة.
- **قانوني/أخلاقي**: ادرس ما تملكه/مصرّح لك به/سطحه العام. لا DRM/anti-cheat/تجاوز دخول. لا شعارات/صور/نصوص/أسماء مملوكة دون إذن. الأسرار في env/secret store، لا في المخرجات/الحزم/اللقطات.

## 3. توجيه الهدف (اختر المسار قبل الأداة)

| الهدف | المسار/الأدوات | ما يجب تأكيده |
|---|---|---|
| JavaScript/Electron ثابت | `rea analyze-javascript-application <path> --json`، `js_app_map`/graph | Node/engine إصدار، source maps، asar/package.json، حدود التنفيذ |
| native PE/ELF/Mach-O | `rea analyze <path> --snapshot ... --target-format ...` + مزوّد/أدوات (Ghidra/IDA/Hopper/Rizin/GDB...) | صيغة/معمارية/entry/snapshot، إتاحة المزوّد |
| .NET | metadata/IL + structure بدون تنفيذ | إصدار/الـruntime، هل يحتاج decompiler |
| Java/JAR | Java tools/decompiler (Vineflower...) | إصدار Java/JAR، فئات/موارد |
| Android static | APK/AAB inventory + DEX/manifest/resources | JADX/Apktool/JEB إن متاح، splits/signing |
| Apple/iOS/macOS | Mach-O/plist/bundles + runtime إن macOS | إصدار/منصة، أدوات/شهادة |
| firmware/حزمة | format/archive/pak/IoStore/extract | صيغة/ضغط/تشفير (لا تجاوز حماية) |
| console/برنامج | static + runtime runs (stdout/exit) | مدخلات/حالات، بيئة تشغيل |
| data/SQLite/pcap/WASM | db/sqlite/pcap/wasm compare | صورة/نسخة/حدود القراءة |
| website/JS-heavy | REA graph + CRAFT capture/build/check | نطاق/صلاحية، Clean/Deep |

- لا تفترض وجود أداة/مزوّد. تحقّق من `rea capabilities`/`--help`/إصدار فعلياً.
- `rea` 6.7.0 مثبت هنا، والمهارة/docs v64؛ قد يفتقد حلاً/أمراً يصفه v64. استخدم الفعلية.
- المحركات native (Ghidra/IDA/Hopper) وJADX/Apktool/Frida/GDB/Rizin/pcap غير مثبتة هنا؛ تُصنّف “غير متاح/يحتاج مزوّد”، لا “تم”.

## 4. الأدلة والعرض

- لكل خطوة: ما فعلته، ما رآه، ما استنتجته، ما بقي مجهولاً، وما حدود الأداة/الوصول.
- `authority`: هل الدليل من تحليل ثابت/تشغيل/مستند/ادعاء؟ `confidence` لا تغني عن `coverage`.
- اربط الأدلة بسلسلة `parent_evidence_id` حتى يمكن تتبّع الاستنتاج.
- الصفحات/الأجزاء: استخدم العرض/الفهرس أولًا، ثم الجزء المطلوب؛ سجّل ما لم تُقرأ.
- عند `unknown`: سجّل السؤال/الجهة/ما سيحسمه/الأداة المطلوبة، وأثره على الاستنتاج.
- لا تكتب “تم” أو “مطابق” إذا كان الجزء غير مقروء/غير مختبر/غير مصرّح.

## 5. إعادة البناء/القائمة/التحقق

- **التزامات/obligations**: استخلاص ما يجب أن يفعله البناء/النسخة من graph/سلوك: entry، IPC/bridge، نوافذ، endpoints، routes، storage/effects، native modules، قيم/حلقة.
- كل توقع: `layer/target/title/must_cover/min_strength/needs_parser_type/source_node`، مع `owner` (module+symbol واحد)، `cases` (works/refuses/bad-input/cancel/shutdown)، و`verifier` (command/strength/status/result evidence).
- **سلم القوة**: `unit-test < module-test < network-test < page-test < built-app < native-call < live-run < outside-check`.
- **الحالات**: `proven` إذا مالك واحد+parser حيث مطلوب+حالات كافية بقدرة كافية+verifier pass يذكر التوقع ونتيجته؛ `skipped` قرار مقصود؛ `built/described` وصف فقط؛ `unclear` عند جاهزية/دليل ناقص؛ `no-owner`؛ `disproved` عند تعارض/فشل؛ `open` عام.
- `ready` فقط إذا كل التوقعات `proven/skipped`؛ `failing` عند `disproved`؛ `unclear` عند `unclear`؛ وإلا `open`.
- **التحقق**: oracle differential على corpus/معيار محكم، seal-before-reveal، zero tolerance على الادعاءات المعلنة. يغطي ادعاءات محدودة، لا تكافؤ كامل. بدون oracle: `NOT_DETERMINED`.
- **لا** تعتبر unit test دليلاً runtime، ولا static graph دليلاً سلوك تشغيلي، ولا تشابه بصري/مخرجات دليلاً على كل المدخلات.
- عند إعادة بناء: احتفظ بـledger/crosswalk بين الأدلة/التوقعات/النتائج؛ لا تدمج معرّفات نظامين بحسب الشكل.

## 6. AgentEnv/runtime/عزل

- AgentEnv لرصد/تشغيل برنامج في بيئة مستهلكة/مزرّأة، مع أسرار من env/secret store، قراءة مرتين قبل الكتابة وقراءة back بعدها، `environment-coverage`، تصدير حزمة/سجل، وتنظيف.
- كل جلسة لها إيقاف/تنظيف؛ GDB/Rizin/Frida قد detach/يتوقف بحالة غير مؤكدة — سجّل الحالة ولا تفترض إغلاق الهدف.
- المتصفح/Electron: passive لا يدّعي نقر/تقييم/IPC؛ `capture_browser_scenario` ينفّذ إجراءاتك المعلنة. النافذة المكبوتة/المغطّاة قد تُخفّف الطوابع/rAF؛ أوقف التفسير الزمني وأعد الالتقاط.
- ربط static/runtime = فرضية سببية؛ لا تحول عدم وجود حدث إلى دليل على عدم حدوثه.
- لا تنشر/تشارك بذرة/بيئة حقيقية؛ لا تترك جلسة/ملفات مؤقتة/أسرار.

## 7. CLI/أدوات/إصدارات

```sh
rea --help
rea capabilities
rea doctor
rea analyze-javascript-application <path> --json
rea analyze <path> --snapshot <s> --target-format <dos-com|raw-binary> --architecture ... --entry-point ... --provider ... --integrity-policy <fail|record-and-continue> --source-path ...
npx rea-agents@latest setup        # يُسجّل MCP/تعليمات فقط، لا يثبّت محرّرات
```

- كل أداة/command لها `--help`؛ استخدمه بدل الذاكرة.
- `rea analyze-javascript-application` يعمل بدون MCP/محرّرات native في مسار JS الثابت.
- `rea doctor` قد يُظهر unhealthy بسبب محرّرات/تسجيل/إصدار؛ صحّح حسب الملاك (plugin vs setup) وأعد الاتصال، ولا تفترض أن unhealthy = فشل تحليل ثابت.
- `setup`/MCP لا يثبّت أدوات خارجية؛ التثبيت يحتاج قرار/موافقة.
- الإصدارات: Node مطلوب (22.23.4+/24.22.1+/26.12.1+ حسب docs)، `rea` 6.7.0 مثبت هنا، مهارة v64؛ انحراف إصدار طبيعي.

## 8. سير عمل

### JS/Electron ثابت
1. حدد المسار/الإصدار/hash، والملكية/التصريح، وما تريد فهمه/بناءه.
2. شغّل التحليل JS، اقرأ الملخص/الرسم/العقد/الـunknowns.
3. افحص الأجزاء المطلوبة (functions/modules/IPC/endpoints/strings) دون إعادة إنتاج كامل.
4. سجّل observed/inferred/unknown وlimitations (static/bootstrapping).
5. إذا إعادة بناء: ابنِ ledger/obligations، اختر oracle/claims، ثم تحقق؛ أغلق بالتغطية/الفجوات.

### native
1. صيغة/معمارية/entry/snapshot، وتوفّر المزوّد/الأدوات.
2. `rea analyze`/listing/strings/xrefs/pseudocode حسب ما متاح.
3. افصل “ما قرأه المحرك” عن “ما نفّذه/عندجهاز مختلف”.
4. بدون مزوّد: صِق الغياب/الحدود، ولا تعلن فك/تفكيك.
5. إذا إعادة بناء: ledger + tests/oracle محدود؛ اذكر ما لم يُقاس.

### website/runtime
- REA للـJS/graph/evidence؛ Craft Anything للـcapture/build/check (درس `craft-anything.md`).
- Runtime اختياري عبر AgentEnv/CRAFT؛ لا تشغّل هدفًا غير مصرّح.
- اربط static/runtime كفرضيات، ولا تعتبر capture مكملاً لكل السلوك.

### console/برنامج
- static + runtime runs بمدخلات معروفة؛ قارن exit/stdout مع معالجة أرقام/توقيت/PID.
- سجّل المدخلات/البيئة/الإصدار؛ ما لم يُختبر يبقى unknown.

## 9. حدود هذا الجهاز (حقيقية)

- `rea` 6.7.0 مثبت؛ Node 24.18؛ Windows x64. `rea doctor` unhealthy بسبب محرّرات/تسجيل.
- يعمل: JS/Electron ثابت، جرد/هاش ZIP والآثار البنيوية، .NET metadata بدون تنفيذ، SQLite snapshot، أدوات built-in حسب الإصدار.
- غير متاح: فك native (Ghidra/IDA/Hopper)، Android/JADX، firmware extraction، Frida/GDB/Rizin، pcap/signal، ومقارنات runtime تحتاج بيئة/أدوات.
- لا تثبّت/حدّث محرّرات/أدوات دون موافقة صريحة؛ `rea setup` لا يفعل ذلك نيابة عنك.
- الاختبار العملي: JS demo أنتج graph 10 عقد/12 حافة، semantic 32/14، 10 unknowns، 4 findings، 0 parse failures، graph coverage complete وsemantic partial؛ ZIP inventory 4 عقد. هذه أمثلة، لا ضمان لكل هدف.

## 10. قائمة تحقق

قبل:
- [ ] الهدف/النسخة/hash/الملكية/التصريح، وما هو المطلوب (فهم/بناء/مقارنة).
- [ ] لا DRM/anti-cheat/دخول، والأصول مملوكة/مصرّح بها.
- [ ] إصدار `rea`/المزوّد/الأدوات فعلية، لا من الذاكرة.

أثناء:
- [ ] لكل نتيجة evidence/parent/authority/confidence/coverage/limitations.
- [ ] observed/inferred/unknown مع سؤال/جهة لأجل غير معلوم.
- [ ] static/runtime منفصلان، والربط فرضية لا سببية.
- [ ] ledger/obligations بـowner/parser/cases/verifier، وحدّ strength مناسب.
- [ ] oracle/claims معلنة؛ `INSUFFICIENT`/`NOT_DETERMINED` مسموح.
- [ ] جلسات/أدوات مفتوحة أُغلقت/تصدّر/تنظيف؛ لا أسرار/بيانات هوية.

بعد:
- [ ] تقرير يفصل “ما مرّ/ما بقي unknown/ما فشل/ما غير متاح”.
- [ ] فجوات/حدود/خطوات تالية/إعادة تشغيل واضحة.
- [ ] لا “مكتمل/REA verified” بلا checks/claims/limits.

## 11. المراجع

- `rea-references/SKILL.md` + `references/*.md` (الثمانية).
- docs: supported targets، CLI/Evidence، MCP contracts، installation/recovery، reconstruction coverage/obligations، differential verification، AgentEnv، runtime observation.
- `reverse-engineer-anything.md` (نسخة مهارة)، و`re-absolute.md` (الدمج مع Craft Anything).
