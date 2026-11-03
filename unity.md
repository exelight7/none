# Unity — دليل التعريب الكامل (أسرع طريق بأعلى جودة)

> **l10n-std: 1.0** — المسارات هنا بمعيار تنظيم المشروع (`references/project-layout.md`، skill game-arabization-workspace): `01_original/<ver>/<Game>_Data` المصدر، `03_translation/tables` الجداول، `06_build` الوسيط، `07_patch` الباتش. `l10n_ws.py init --engine unity` يكتب خط البناء في القسم 7 جاهزاً في `project.json`.

## الفهرس
0. أسرع طريق حسب الحالة (ابدأ هنا)
1. التعرف: النسخة، Mono/IL2CPP، TMP قديم أو حديث
2. الاستطلاع الآلي (`unity_text.py scan`) وكيف تقرأ التقرير
3. وين النص؟ — كل نظام بالتفصيل (I2، Unity Localization، TextAsset، ScriptableObject، المشاهد، أطر الحوار، الكود)
4. الاستخراج والحقن (`unity_text.py export/import`)
5. العرض: قرار التشكيل، RTL، المحاذاة، الالتفاف، الكتابة المتتابعة
6. الخطوط: TMP (الأطلس)، Legacy Font، TMP Settings والـfallback
7. خط البناء الكامل (سكربت واحد)
8. التحزيم: الضغط، Addressables وCRC، StreamingAssets، `.resS`
9. البدائل عندما يُسد الطريق (BepInEx/XUnity)
10. التحديثات وذاكرة الترجمة
11. جدول المشاكل والحلول
12. أوامر مرجعية سريعة

---

## 0) أسرع طريق حسب الحالة
| الحالة (من `scan`) | الطريق | الوقت المعتاد |
|---|---|---|
| **I2 Localization موجود** | صدّر `mTerms` ← ضع العربي في عمود اللغة اللي تستبدلها وغيّر رمزها إلى `ar` ← المُصلح المدمج في I2 يشكّل ويقلب (نص **منطقي**) ← اختبر T01/T06/T07 | الأسرع |
| **Unity Localization (StringTables)** | جدول الإنجليزي `m_TableData[].m_Localized` ← عربي ← العرض حسب المكوّن (غالباً TMP ← تشكيل مسبق) | سريع |
| **JSON/CSV في TextAsset** | `export --dump-dir` ← حوّل الملف لجدول بأداة حسب صيغته ← ترجمة ← أعد الملف بنفس البنية ← `import --dump-dir` | سريع |
| **نصوص داخل ScriptableObjects/MonoBehaviours** | `export` (فلترة `--script-re`/`--field-re`) ← CSV ← `import` | متوسط |
| **نص ثابت في المشاهد (`m_text` في مكونات TMP)** | `export --field-re "m_text$"` على ملفات المشاهد (`level*`/`sharedassets*`) | متوسط |
| **الخط: مربعات مع TMP** | `fonts-export` (خط اللعبة اللاتيني) ← `font_merge.py` ← `font_add_presforms.py` (إذا الخط المدموج ناقص أشكال) ← `tmp_sdf_atlas.py build/preview/apply` | ساعة إلى ساعتين |
| **الخط: مربعات مع UI Text القديم** | `font-swap` بخط مدموج فيه presentation forms | دقائق |

**قاعدة السرعة:** اكتشف النظام (scan) قبل أي استخراج. نصف الوقت الضائع في مشاريع Unity يجي من استخراج كل شيء ثم اكتشاف أن النص الفعلي في I2 أو جدول واحد.

## 1) التعرف
- **نسخة Unity:** خصائص `UnityPlayer.dll`، أو `unity_text.py scan` (UnityPy يقرأها من الملفات). الواجهات والصيغ تتغير بين 5.x / 2017–2019 / 2020–2022 / Unity 6.
- **Mono:** `<Game>_Data/Managed/Assembly-CSharp.dll`. الـMonoBehaviours مقروءة غالباً (type trees).
- **IL2CPP:** `GameAssembly.dll` + `<Game>_Data/il2cpp_data/Metadata/global-metadata.dat`. ملفات `.assets` المبنية مع اللعبة **بدون** type trees غالباً ← مرر `--game-root <مجلد اللعبة>` لكل أوامر `unity_text.py` (UnityPy يولّد التخطيط من الكود؛ يحتاج `pip install TypeTreeGeneratorAPI`). إذا global-metadata.dat مشوّه/مشفّر ← حماية ← سقف تقني.
- **TMP حديث أو قديم:** `scan` يطبع schema لكل Font Asset: `modern` (`m_GlyphTable`/`m_CharacterTable`، TMP 1.4+) أو `legacy` (`m_glyphInfoList`، TMP < 1.4). أدوات الأطلس تكتب الحديث فقط.

## 2) الاستطلاع الآلي
```bash
python unity_text.py scan "<مجلد اللعبة>" --report 08_qa/audit/scan.md [--game-root "<مجلد اللعبة>"]
```
(scan يقرأ فقط، فتقدر تشغله على مجلد اللعبة قبل الـsnapshot عشان تعرف وش الملفات اللي تستاهل تنسخها لـ`01_original`.)
التقرير يجاوب على:
- **أنظمة التوطين:** I2 / Unity Localization (أسماء الجداول).
- **TMP Font Assets:** الاسم، الملف، schema، عدد المحارف، **عدد العربية فيها**، مقاس الأطلس، وضع التعبئة (0 Static / 1 Dynamic).
- **Legacy Fonts:** وهل فيها بيانات TTF مضمنة (قابلة لـ`font-swap`).
- **عدد مكونات النص `m_text`** (TMP/UI في المشاهد والبريفابات).
- **السكربتات المرتبة حسب عدد النصوص الشبيهة بالكلام:** أعلاها غالباً قاعدة بيانات الحوار/العناصر.
- **أكبر TextAssets** مع أول سطر من كل واحد (JSON؟ CSV؟ صيغة خاصة؟).
سجّل النتيجة في STATUS.md (أين النص، أي نظام، أي خط)، ثم `l10n_ws.py snapshot --from "<اللعبة>" --version <ver> "<X>_Data/<ملفات النص والخط>"` — والـ`vars` في `project.json`: `data`، `font_asset`، `font_file`، `pt_size`، `padding` من نفس التقرير.

## 3) وين النص؟
### I2 Localization
- أصل `I2Languages` (LanguageSourceAsset) أو مكوّن LanguageSource في مشهد. البنية: `mSource.mTerms[]` لكل مصطلح `Term` (المفتاح، لا يُترجم) و`Languages[]` (عمود لكل لغة بنفس ترتيب `mLanguages[]`) و`Flags[]`؛ و`mSource.mLanguages[]` فيها `Name` و`Code`.
- **المُصلح العربي المدمج:** I2 يطبّق تشكيل وقلب تلقائياً على اللغات RTL (رموز مثل `ar`). لذلك:
  - **الطريق أ (الأسرع):** استبدل عمود لغة لا تحتاجها (أو الإنجليزية) بالعربي **المنطقي**، وغيّر `Code` لها إلى `ar` و`Name` إلى "العربية". اختبر T01 وT06 (الأرقام) وT07 (الوسوم) وT11 (الالتفاف).
  - **الطريق ب:** إضافة لغة جديدة = إضافة عنصر في `mLanguages` + عنصر في `Languages` و`Flags` لكل مصطلح (بنفس الفهرس). ينجح فقط إذا قائمة اللغات في اللعبة تُبنى من I2 ديناميكياً.
  - إذا المُصلح ما اشتغل (نسخة قديمة/معطّل): ارجع للتشكيل المسبق كبقية TMP.
- `unity_text.py export --script-re "LanguageSource|I2" --field-re "Languages\[\d+\]$"` يطلع الأعمدة مع المعرفات؛ رقم العمود في المسار (`Languages[2]`) يحدد اللغة.

### Unity Localization (com.unity.localization)
- حزم Addressables في `StreamingAssets/aa/<Platform>/` بأسماء فيها `localization-string-tables-<lang>`. الجدول: `m_TableData[]` بعناصر `m_Id` (رقم المفتاح) و`m_Localized` (النص)؛ المفاتيح النصية في SharedTableData (`m_Entries[]`: `m_Id`/`m_Key`). أصل `Locale` لكل لغة (`m_Identifier.m_Code`).
- **الأسرع:** استبدل `m_Localized` في جدول الإنجليزي (`--field-re "m_Localized$"`).
- **Smart Strings** (`{0}`، `{count:plural:...|...}`): المتغيرات محمية، لكن النص **داخل** أقواس الجمع/الاختيار يحتاج ترجمة يدوية حذرة؛ والتشكيل المسبق لا يدخل داخل الأقواس — اكتب هذه الصفوف بصيغة لا تحتاج تصريفاً ("العدد: {0}").
- إذا عدلت حزمة Addressables ورفضتها اللعبة: CRC في الكتالوج (القسم 8).

### TextAsset (JSON / CSV / XML / صيغة خاصة)
- `export --dump-dir dump` يكتب كل TextAsset كملف + بصمة sha256. عدّل الملفات نفسها (أداة حسب الصيغة: JSON ← حوّله لـCSV بمفاتيحه ثم أعده)، و`import --dump-dir dump` يحقن **فقط** الملفات اللي تغيرت بصمتها.
- حافظ على الترميز والـBOM ونهايات الأسطر كما هي (الأداة تتعامل مع البايتات).
- ملفات `.bytes` ثنائية: probe أولاً (`probe_file.py`) — قد تكون مضغوطة/مشفرة أو MessagePack/protobuf.

### ScriptableObjects وMonoBehaviours (قواعد بيانات العناصر والحوار والمهام)
- `export --script-re "Item|Quest|Dialog|Skill" --field-re "name|desc|text|title|line"` — ابدأ بأعلى السكربتات في تقرير scan.
- الحقول المستبعدة افتراضياً: `m_Name`، المسارات، المعرفات، الأيقونات، الأصوات، الرموز `Code`... (`--skip-field-re` لتغييرها، `--keep-ids` لإبقاء النصوص الشبيهة بالمعرفات).
- **تحقق قبل الترجمة:** حقل يُستخدم كمفتاح منطقي في الكود (اسم عنصر يُقارن نصياً) — ترجمته تكسر اللعبة. علامة الخطر: نفس النص موجود كمفتاح في جدول آخر. اختبر بحقن نص مميز في حقل واحد أولاً.

### نص ثابت في المشاهد والبريفابات
- مكونات TMP (`m_text`) وUI Text (`m_Text`) داخل `level*` و`sharedassets*.assets` والحزم. `export --field-re "m_[tT]ext$"`.
- نفس النص قد يتكرر في عشرات المكونات ← `tm_fill.py` يملأ المكرر من ترجمة واحدة.

### أطر الحوار
| الإطار | أين النص | ملاحظة |
|---|---|---|
| Ink | TextAsset بصيغة JSON مترجمة | النص يبدأ بـ`^` داخل المصفوفات ("^Hello")؛ ترجم ما بعد `^` فقط |
| Yarn Spinner | جدول أسطر (CSV/strings) أو داخل مشروع مترجم | حافظ على `#line:` المعرفات |
| Dialogue System for Unity | أصل DialogueDatabase: `conversations[].dialogueEntries[].fields[]` بعناصر `title`/`value` | ترجم `value` حيث `title` = "Dialogue Text" / "Menu Text" (وما يقابلها) فقط |
| Naninovel | سكربتات `.nani` داخل TextAssets ونصوص مُدارة | أوامر `@` لا تُترجم |
| Fungus | أوامر Say/Menu داخل المشاهد | حقول `storyText` وما شابه |

### داخل الكود (آخر حل)
- Mono: dnSpyEx يعدل السلاسل في Assembly-CSharp.dll ويحفظ.
- IL2CPP: السلاسل الحرفية في global-metadata.dat — تعديلها ممكن بأدوات متخصصة لكنه خطِر (أطوال وجداول). تجنّبه إلا لعبارات قليلة لا بديل لها.

## 4) الاستخراج والحقن
```bash
python unity_text.py export 01_original/<ver>/<X>_Data -o 03_translation/incoming/<ver>/strings.csv \
       --dump-dir 02_extracted/<ver>/dump --game-root "<X>" --script-re "..." --field-re "..."
# انسخ/املأ إلى 03_translation/tables/strings.csv (tm_fill) ← ترجمة عمود target (منطقي) ← l10n_audit.py
python ar_shape.py --mode visual --csv 03_translation/tables/strings.csv --column target -o 06_build/text/build.csv   # فقط إذا المحرك لا يشكّل
python unity_text.py import 01_original/<ver>/<X>_Data 06_build/text/build.csv --dump-dir 02_extracted/<ver>/dump -o 07_patch/<X>_Data --game-root "<X>"
```
- المعرف `ملف|CAB|PathID|مسار الحقل` ثابت بين التشغيلات لنفس نسخة اللعبة.
- `import` يكتب نسخاً معدلة في `07_patch/<X>_Data` بنفس المسارات النسبية وبنفس الضغط (`--packer original`)، ثم يعيد قراءتها ويتحقق من كل قيمة (`verify mismatches: 0` شرط).
- المصدر دائماً `01_original` (مو مجلد اللعبة الحي): لو ركّبت باتش قديم، البناء من اللعبة يعطيك باتش فوق باتش. `--game-root` يبقى مجلد اللعبة (للكود والـmetadata فقط، الباتش ما يغيرها).
- **روندتريب أولاً:** `import` بملف CSV فيه صف واحد مترجم ← شغّل اللعبة ← إذا سليمة، كمّل.
- **للتشكيل المسبق:** الجدول يبقى منطقي، والتحويل في ملف منفصل قبل الحقن (القاعدة الذهبية 2).

## 5) العرض
### القرار حسب المكوّن
| المكوّن | يشكّل؟ | RTL؟ | القرار |
|---|---|---|---|
| TextMeshPro (UGUI و3D) | لا | `m_isRightToLeft` يعكس ترتيب المحارف فقط | (أ) RTL مطفأ + `ar_shape.py` visual (الافتراضي)، أو (ب) RTL مفعّل + `--mode forms` بعد الاختبار |
| UI Text / TextMesh القديم | لا | لا | visual |
| UI Toolkit + Advanced Text Generator (Unity 6) | نعم | نعم | منطقي + خط Dynamic فيه عربي |
| I2 مع لغة RTL | المُصلح المدمج | نعم | منطقي |
### (أ) أم (ب) مع TMP؟
`m_isRightToLeft` في TMP يعكس ترتيب المحارف ولا يشكّل؛ سلوكه مع الالتفاف والوسوم والأرقام يختلف بين نسخ TMP، فالحكم بالاختبار لا بالافتراض:
| | (أ) visual، RTL مطفأ | (ب) forms، RTL مفعّل |
|---|---|---|
| تعديل المكونات | لا شيء | `bulk-set --field m_isRightToLeft --value true` |
| الأرقام والإنجليزي داخل العربي | صحيحة (bidi في `ar_shape.py`) | **تنعكس غالباً** (الانعكاس يشمل كل المحارف) — T06 يحسم |
| الالتفاف التلقائي | يقلب ترتيب الأسطر ← لف بنفسك (`--wrap-px`) وأطفئ الالتفاف | اختبر T11 |
| الكتابة المتتابعة | تبدأ من آخر الجملة | اختبر |
| الوسوم | محمية ومعاد تزويجها | اختبر T07 |
**القاعدة:** (أ) هو الافتراضي المضمون. جرّب (ب) على مكوّن الحوار فقط إذا (أ) أفسد الالتفاف أو الكتابة المتتابعة، واعتمده فقط إذا T06 وT07 وT11 كلها سليمة. ممكن الدمج: (ب) لمكونات الحوار (`bulk-set --script-re` أو ملف محدد) و(أ) للباقي.
### المحاذاة
- TMP الحديث: `m_HorizontalAlignment` (1 يسار، 2 وسط، 4 يمين، 8 ضبط، 16 Flush، 32 Geometry). القديم/المركّب: `m_textAlignment` = أفقي | عمودي (Top 256، Middle 512، Bottom 1024، Baseline 2048...) مثل TopLeft = 257.
- `bulk-set --field m_HorizontalAlignment --value 4 --if-equals 1 --write -o 06_build/stage/bulk` (يسار ← يمين)، و`bulk-set --field m_textAlignment --align-right --write -o 06_build/stage/bulk` (يحافظ على الجزء العمودي: 257 ← 260، 513 ← 516).
- **أي ملف تعدله:** إذا الحقن عدّله (موجود في `07_patch/<X>_Data`) شغّل bulk-set عليه هناك، وإلا على نسخته في `01_original`؛ الناتج في `06_build/stage/bulk` ثم انسخه فوق `07_patch/<X>_Data` (أو خطوة pipeline بـ`@seed` + `@copy` مثل خطوات الأطلس). كذا ما يمسح تعديل تعديلاً ثانياً على نفس الملف.
- لا تقلب الوسط (2/514) ولا العناوين المقصودة يساراً لأسباب تصميمية — راجع لقطة.
### الالتفاف والطول
- عرض المكوّن من `m_RectTransform`/التخطيط غير متاح دائماً ساكناً ← قِسه من لقطة (أطول سطر إنجليزي) وحوّله لبكسلات بمقاس الخط.
- `l10n_audit.py --font <الخط المدموج> --size <مقاس المكوّن> --max-px <العرض>` قبل الحقن.
- TMP Auto Size (`m_enableAutoSizing`) يصغّر النص الطويل تلقائياً — مفيد للعربي الأطول، تحقق من الحد الأدنى `m_fontSizeMin`.
### فراغات بين الحروف المتصلة
`m_characterSpacing` و`m_wordSpacing` في المكوّن، و`m_AtlasPadding` قليل في الأطلس، وتقريب المقاس. `bulk-set --field m_characterSpacing --value 0`.

## 6) الخطوط
### المسار المقترح (جودة عالية بدون محرر Unity)
1. **من يستخدم أي خط؟** scan يسرد Font Assets؛ المكونات تشير لها بـ`m_fontAsset`. غالباً خط أو ثلاثة يغطون اللعبة.
2. **خط اللعبة اللاتيني:** `unity_text.py fonts-export 01_original/<ver>/<X>_Data -o 02_extracted/<ver>/fonts` يطلع ملفات TTF المضمنة (مصدر أطلس TMP غالباً بينها). إذا ما فيه: اختر لاتيني قريب الشكل (مرخص، في `04_fonts/src` مع ترخيصه).
3. **دمج العربي:** `font_merge.py 02_extracted/<ver>/fonts/Main.ttf 04_fonts/src/NotoSansArabic-Regular.ttf -o 04_fonts/build/merged.ttf --auto-scale --fit-metrics` ثم `font_add_presforms.py 04_fonts/build/merged.ttf 04_fonts/build/merged_pf.ttf` (للنص المشكّل مسبقاً) ثم `font_check.py 04_fonts/build/merged_pf.ttf --text 03_translation/tables/strings.csv --column target`.
4. **الأطلس:** طابق إعدادات الأطلس الأصلي (scan: المقاس؛ والـpadding من الأصل):
   ```bash
   python tmp_sdf_atlas.py build --font 04_fonts/build/merged_pf.ttf --text 03_translation/tables/strings.csv --column target --mode visual \
          --size <m_PointSize الأصلي> --padding <m_AtlasPadding الأصلي> --out 04_fonts/build/ar_sdf
   python tmp_sdf_atlas.py preview --atlas 04_fonts/build/ar_sdf --text "جملة طويلة من اللعبة 123" -o 08_qa/render_tests/atlas_preview.png   # افتح الصورة
   python tmp_sdf_atlas.py apply --unity-file 07_patch/<X>_Data/<الملف> --font-asset "<الاسم>" --atlas 04_fonts/build/ar_sdf -o 06_build/stage/atlas [--keep-line-height]   # dry run
   python tmp_sdf_atlas.py apply ... --write      # ثم انسخ 06_build/stage/atlas/<الملف> إلى 07_patch/<X>_Data/<الملف>
   ```
   - إذا ملف الخط ما عدّله الحقن (ما هو في `07_patch`)، ابدأ من نسخته في `01_original` (خطوة `atlas_seed` في القسم 7 تسويها تلقائياً). لا تقرأ وتكتب نفس الملف بنفس الأمر.
   - `--mode` في build لازم يطابق ما ستحقنه (visual/forms) لأن الأشكال المطلوبة تُحسب منه.
   - الأطلس يحتوي فقط المحارف المستخدمة في نصك + ASCII: إذا أضفت نصوصاً لاحقاً أعد البناء.
   - `--keep-line-height` يحافظ على تباعد الأسطر الأصلي (تخطيط النوافذ) — جرّبه إذا النصوص تخرج عمودياً.
   - تم اختباره: النص المرسوم من الأطلس المولّد مطابق للتشكيل الحقيقي (المقاييس والـbaseline). `apply` يكتب حقول TMP الحديثة باسمائها في الأصل نفسه — تحقق بلقطة.
5. **إذا الأطلس خارج الملف** (في حزمة أخرى): `apply` يقول ذلك؛ استبدل Texture2D هناك (UnityPy `set_image` بصيغة Alpha8) أو انقل الأطلس عبر UABEA.
### Legacy Font (UI Text)
`unity_text.py font-swap 01_original/<ver>/<X>_Data/<الملف> --font-name "<الاسم>" --ttf 04_fonts/build/merged_pf.ttf -o 07_patch/<X>_Data` — Unity يرسم من TTF وقت التشغيل (Dynamic). Font بدون بيانات = خط نظام أو نقطي: لا يُبدّل بهذه الطريقة.
### TMP Settings والـfallback العام (حيلة)
- أصل `TMP Settings` (في resources) فيه `m_defaultFontAsset` و`m_fallbackFontAssets`. إذا عندك Font Asset قليل الاستخدام، املأه بالعربي (`apply`) وضعه في قائمة الـfallback العامة ← كل نصوص TMP تحصل العربي بدون تعديل كل خط.
- المخاطرة: اختلاف المقاس/الـbaseline بين الخط الأساسي والعربي (TMP يقيس الـfallback بنسبة المقاسات) — اضبط `--size` ليتطابق. التقطيع بين الخطوط لا يحدث لأن الكلمة العربية كلها من نفس الأطلس.
- تعديل قائمة PPtr يتطلب PathID الأصل البديل (scan + UABEA/UnityPy).
### خطوط النظام
بعض الألعاب تستخدم `Font.CreateDynamicFontFromOSFont` (خطوط ويندوز) — العربي موجود في خطوط النظام لكن بدون تشكيل ← نص visual.

## 7) خط البناء الكامل (داخل المشروع المنظم)
```bash
# مرة لكل مشروع
python <skill>/scripts/l10n_ws.py init X_AR --game "X" --engine unity --game-version 1.0.3 --game-dir "<X>" --vendor --git
cd X_AR
python tools/l10n_ws.py snapshot --from "<X>" --version 1.0.3 "X_Data/resources.assets" "X_Data/sharedassets*.assets" "X_Data/StreamingAssets/**"
# عبّي project.json: vars (data, latin_font, arabic_font, font_asset, font_file, pt_size, padding)، tables، render.mode (بعد المرحلة C)
python tools/l10n_ws.py build --only scan --only export --only fonts_export     # مرة لكل إصدار لعبة
cp 03_translation/incoming/1.0.3/strings.csv 03_translation/tables/strings.csv   # أول مرة؛ بعدها tm_fill (القسم 10) — وسجّله في project.json → tables
# كل دورة (ترجمة دفعة ← بناء ← لقطة)
python tools/l10n_ws.py build            # audit (بوابة) ← shape ← inject ← font_merge ← presforms ← font_check ← atlas ← atlas_seed ← atlas_apply ← atlas_place
python tools/l10n_ws.py status --write
```
الخطوات اللي يكتبها `init --engine unity` في `project.json → pipeline` (تقدر تعدلها/تضيف عليها):

| الخطوة | الأمر (مختصر) | ملاحظة |
|---|---|---|
| scan* | `unity_text.py scan 01_original/{ver}/{data} --report 08_qa/audit/scan.md` | مرة لكل إصدار |
| export* | `unity_text.py export 01_original/{ver}/{data} -o 03_translation/incoming/{ver}/strings.csv --dump-dir 02_extracted/{ver}/dump` | ثم tm_fill إلى `tables/` |
| fonts_export* | `unity_text.py fonts-export ... -o 02_extracted/{ver}/fonts` | مصدر لاتيني الدمج |
| audit | `l10n_audit.py {table} --glossary 03_translation/glossary.csv --report 08_qa/audit/audit.md` | أي ERROR يوقف البناء |
| shape / pass_logical | `ar_shape.py --mode {mode} --csv {table} --column target -o 06_build/text/build.csv` / نسخ منطقي | حسب `render.mode` (TMP: visual؛ I2 بـ`ar`: logical) |
| inject | `unity_text.py import 01_original/{ver}/{data} 06_build/text/build.csv ... -o 07_patch/{data}` | verify mismatches: 0 |
| font_merge → presforms → font_check | `04_fonts/build/merged.ttf` ← `merged_pf.ttf` ← 0 ناقص | |
| atlas | `tmp_sdf_atlas.py build --font 04_fonts/build/merged_pf.ttf --text {table} --mode {mode} --size {pt_size} --padding {padding} --out 04_fonts/build/ar_sdf` | |
| atlas_seed → atlas_apply → atlas_place | ملف الخط من `07_patch` (أو الأصل إذا ما انحقن) ← `06_build/stage/atlas` ← `07_patch/{data}/{font_file}` | ما يمسح تعديل النص على نفس الملف |
`*` معطلة افتراضياً (`build --only <name>`). أضف خطوة `simulate_render.py` (صورة في `08_qa/render_tests/`) أو `bulk-set` (القسم 5) إذا تحتاجها. الإطلاق: `patch_builder.py build --original <لعبة نظيفة> --modified <نسخة مركب عليها 07_patch> --out 09_release/v1.0.0/X_Arabic_v1.0.0`.

## 8) التحزيم
- **الضغط:** `--packer original` يحافظ على LZ4/LZMA. LZMA بطيء الحفظ؛ `lz4` مقبول للعبة غالباً (Unity يقرأ الاثنين) — اختبر.
- **Addressables CRC:** `StreamingAssets/aa/catalog.json` (أو `.bin`) قد يحتوي `m_Crc` لكل حزمة ← إذا الحزمة المعدلة ترفض/لا تُحمل: صفّر قيمة CRC للحزمة في الكتالوج (أو اضبط `UseCrcForCachedBundles`/`m_Crc` = 0). خذ نسخة من الكتالوج قبل التعديل.
- **`.resS`:** صور كبيرة في ملف جانبي. `set_image` ينقلها داخل الأصل (يكبر الملف، طبيعي).
- **StreamingAssets المكشوفة:** ملفات JSON/CSV/فيديو عادية — استبدال مباشر.
- **حجم الحزمة الأصلي يُذكر في مكان آخر؟** نادر؛ إذا اللعبة تتحقق من hash ملفاتها (anti-tamper) ← سقف تقني، لا تتجاوزه.

## 9) البدائل
- **BepInEx + XUnity.AutoTranslator:** ترجمة وقت التشغيل من ملفات نصية (يحل مشكلة النصوص المبعثرة والمولدة بالكود). العربي يظل يحتاج تشكيلاً: ضع الترجمات مشكّلة مسبقاً في ملفات الترجمة، وخط بديل حسب إعدادات الإضافة. يضيف كود للعبة — للفردي فقط، وما يشتغل مع كل لعبة (IL2CPP يحتاج نسخة BepInEx المناسبة).
- **إضافات Unity للعربي (RTLTMPro وأمثالها)** تحتاج مشروع Unity — خارج نطاق باتش الملفات.

## 10) التحديثات وذاكرة الترجمة
- بعد تحديث اللعبة: `snapshot --version <new> --set-current` ← انسخ `tables/` إلى `03_translation/tm/<old>/` ← `build --only export` ← `tm_fill.py 03_translation/incoming/<new>/strings.csv --tm 03_translation/tm/<old>/strings.csv -o 03_translation/tables/strings.csv [--fuzzy]` (بالمعرف إذا النص الأصلي ما تغير، ثم بالنص المطابق، والتقريبي REVIEW؛ ينقل `status`) ← ترجم الفارغ فقط ← `build`.
- PathID قد يتغير بين نسخ اللعبة ← المطابقة بالنص الأصلي تنقذك.

## 11) جدول المشاكل
| المشكلة | السبب | الحل |
|---|---|---|
| `read_typetree` يفشل | IL2CPP بدون type trees | `--game-root` + `pip install TypeTreeGeneratorAPI` |
| اللعبة تتعطل بالملف المعدل | ضغط/نسخة UnityPy/حقل خاطئ | روندتريب بصف واحد؛ `--packer original`؛ قارن بالأصل |
| النص ما تغير | النص من مصدر آخر (I2/جدول/مشهد ثاني) أو مولّد بالكود | حقن `ZZZ_TEST` في المرشحين؛ scan |
| مربعات | الأطلس بدون الأشكال/المكوّن يستخدم Font Asset آخر/fallback | scan (عدد العربي في كل أصل)؛ أعد build بنصك الكامل |
| الحروف منفصلة رغم الأطلس | النص منطقي وTMP لا يشكّل | `ar_shape.py` |
| مقلوب مرتين | RTL مفعّل + نص visual | واحد فقط: visual مع RTL مطفأ أو forms مع RTL مفعّل |
| ترتيب الأسطر مقلوب | TMP يلف نص visual | `--wrap-px` + `bulk-set m_enableWordWrapping false`، أو جرّب الحل (ب) |
| الأرقام/الإنجليزي مقلوبة | الحل (ب) يعكس كل المحارف | الحل (أ) لهذه المكونات |
| النص أعلى/أصغر من مكانه | FaceInfo مختلف عن الأصلي | `--size` = المقاس الأصلي، `--keep-line-height` |
| حواف خشنة/سميكة | `_GradientScale` لا يطابق الـpadding | `apply` يضبطه؛ تحقق من المادة المستخدمة فعلاً |
| فراغات بين الحروف | spacing/padding | `bulk-set m_characterSpacing 0`؛ padding أكبر |
| الحزمة المعدلة لا تُحمّل (Addressables) | CRC | القسم 8 |
| I2 ما شكّل العربي | رمز اللغة ليس RTL أو نسخة بدون المُصلح | `Code = ar`؛ وإلا تشكيل مسبق |
| النصوص المتكررة بترجمات مختلفة | ترجمة يدوية متفرقة | `tm_fill.py` + `l10n_audit.py` (consistency) |
| تعديل الخط مسح ترجمة نفس الملف (أو العكس) | أداتين كتبوا نفس الملف من الأصل | سلسلة `07_patch` (`@seed` ثم stage ثم `@copy`) — القسم 7 |
| الباتش فيه تغييرات قديمة غريبة | البناء قرأ من لعبة مركب عليها باتش | المصدر `01_original` دائماً؛ `check --verify-originals` |

## 12) أوامر مرجعية
```bash
unity_text.py scan PATH [--report r.md] [--game-root ROOT]
unity_text.py export PATH -o out.csv [--dump-dir D] [--script-re R] [--field-re R] [--skip-field-re R] [--keep-ids]
unity_text.py import PATH tr.csv [--dump-dir D] -o OUT [--target-col target] [--packer original|lz4|none]
unity_text.py fonts-export PATH -o fonts/
unity_text.py font-swap FILE --font-name NAME --ttf new.ttf -o OUT
unity_text.py bulk-set PATH --field F (--value JSON [--if-equals JSON] | --align-right) [--script-re R] [--write -o OUT]
tmp_sdf_atlas.py build|preview|apply ...
font_merge.py BASE.ttf ARABIC.ttf -o merged.ttf --auto-scale --fit-metrics
tm_fill.py new.csv --tm old.csv [--fuzzy] -o filled.csv
l10n_ws.py init DIR --engine unity ... | snapshot | build [--list|--dry-run|--only S] | check | status --write | sync
```
**صدق الاختبار:** أدوات Unity مكتوبة على واجهات UnityPy 1.25 (تحققت منها بالفحص المباشر للمكتبة) ومنطقها مختبر على بيانات مصطنعة؛ ما شغّلتها على ملفات لعبة حقيقية في هذه البيئة. أول استخدام على أي لعبة: صف واحد ← لقطة.
