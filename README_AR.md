# SolHelper / SolitaireBot 0.8.11 — حزمة مصدر قابلة للرفع إلى GitHub

هذه الحزمة هي **مرشح تعديلات Smali** على تطبيق SolitaireBot الأصلي، وليست مشروع Android Studio كاملًا، ولا تحتوي على APK الأصلي أو مفاتيح توقيع. أزلنا ملف APK والنسخة المستعادة الكاملة من Smali من حزمة المشاركة لتجنب نشر ملف تطبيق طرف ثالث أو شيفرته المستعادة دون التأكد من حقوق إعادة التوزيع.

## ما الموجود؟

- `patches/`: أجسام الدوال المعدلة وخطة دمجها.
- `scripts/apply_source_patch.py`: يدمج الدوال في شجرة Smali الناتجة من Apktool.
- `scripts/build.sh`: يبني مرشحًا محليًا بعد توفير APK الأصلي المطابق وأدوات Android.
- `tests/`: اختبارات هندسة القص والتكامل النصي.
- `docs/reference-screenshots/`: لقطات الشاشة الخمس التي أرسلها المستخدم كمرجع بصري. هي أمثلة مرجعية وليست مجموعة بيانات موسومة أو إثباتًا لدقة التعرف.
- `.github/workflows/tests.yml`: يشغّل اختبارات Python تلقائيًا على GitHub Actions.

## ما الذي تغير في مرشح 0.8.11؟

- `CardVision`: يسمح بمحاولة قراءة الشريط المكشوف ابتداءً من 18% وفق المسار المعدل، مع معالجة الإزاحة ورفض الشرائط القصيرة جدًا.
- `GlyphTemplates`: يمرر ارتفاع الجزء المكشوف إلى مسار التعرف الجديد.
- `BundledCardRecognizer`: يحاول قراءة الرقم والرمز من الزاوية العليا ضمن حدود الجزء المكشوف، ويرفض النتيجة الملتبسة.
- `RoundDiagnostics`: يحتفظ بآخر تقرير جولة متعدد الأحداث في ذاكرة العملية قبل مسح بيانات الجولة.

لم تتغير قواعد اللعبة أو مولد الحركات أو منفذ الحركات، ولم تتم إضافة صلاحيات تحكم جديدة.

## نتائج الاختبارات الحالية

تم تشغيل الاختبارات المحلية الموجودة في الحزمة: **8 اختبارات ناجحة**. هذه اختبارات Python هندسية/نصية فقط؛ لا تنفذ Bytecode على Android ولا تثبت دقة قراءة البطاقات. لقطات الشاشة المرفقة لم تتحول بعد إلى مجموعة بيانات موسومة، ولم يتم بناء APK أو اجتياز اختبار محاكي في هذه الحزمة.

## متطلبات البناء المحلي

- JDK 17
- Apktool 2.11.1
- Android SDK Build-tools 35.0.0
- APK أصلي تملك حق استخدامه وتعديله، ويطابق البصمة التالية تمامًا:

```text
25ed5171cf42ed277ba766291f93d484bcf0c01cbab7f225021f1700a1dbcfb2  original.apk
```

ضع الملف باسم `input/original.apk` (لن يرفعه Git بسبب `.gitignore`). ثم شغّل:

```bash
bash scripts/build.sh /path/to/apktool_2.11.1.jar
```

يتحقق السكربت من SHA-256 قبل فك التطبيق ودمج التعديلات. إذا لم تتطابق البصمة فسيتوقف البناء عمدًا. لا تغيّر ملف البصمة لمجرد تجاوز الفحص؛ استخدم إصدار المصدر المطابق أو راجع التعديلات مع الإصدار الصحيح أولًا.

الناتج المتوقع عند اكتمال البناء هو:

```text
out/SolitaireBot_0.8.11_Integrated_Candidate.apk
```

يوقّع السكربت المرشح بمفتاح اختبار محلي، وليس بمفتاح المطور الأصلي؛ لذلك لا يمكن استخدامه كتحديث فوق التطبيق الأصلي المثبت. اختبره على محاكي أو جهاز اختبار منفصل فقط.

## رفع المشروع إلى GitHub من الهاتف

1. فك ضغط ملف المشروع الذي تم تنزيله.
2. أنشئ مستودعًا جديدًا على GitHub.
3. ارفع محتويات المجلد المستخرج، وليس ملف ZIP نفسه فقط.
4. تأكد من ظهور `README_AR.md` و`patches/` و`scripts/` و`tests/` و`.github/` في جذر المستودع.
5. افتح تبويب **Actions** وانتظر نجاح **SolHelper source checks**.

يمكن أيضًا الرفع باستخدام Git من الكمبيوتر أو Termux بعد إنشاء المستودع:

```bash
git init
git add .
git commit -m "Prepare SolHelper 0.8.11 source candidate"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

استبدل `USERNAME/REPOSITORY` بعنوان مستودعك. لا ترفع `original.apk` أو مفاتيح التوقيع أو بيانات الحسابات. يفضّل جعل المستودع **Private** إذا لم تكن متأكدًا من حقوق نشر التعديلات أو الصور.

## حدود النسخة الحالية والخطوة التالية

هذه الحزمة تهيئ تعديلات التعرف الموجودة للاختبار والتعاون عبر GitHub. لا تحتوي حتى الآن على تطبيق مستقل لقراءة لقطة شاشة كاملة وتحويلها إلى حالة Klondike منظمة، ولا على مشروع Kotlin/Gradle أصلي قابل للفتح مباشرة في Android Studio. المرحلة التالية هي بناء أداة اختبار للرؤية على الصور الخمس، مع وضع تسميات صحيحة للبطاقات ومواقعها ثم قياس دقة القراءة قبل تفعيل أي تنفيذ تلقائي.

## نموذج الرؤية التجريبي للصور

ثبت الاعتماديات: `python -m pip install -r requirements-vision.txt` ثم شغّل:

```bash
python vision/board_detector.py docs/reference-screenshots/screen-01.jpg --output out-board.json
```

هذا النموذج الأولي يكتشف مناطق وجوه البطاقات الفاتحة ويجمع المناطق المتداخلة تقريبياً في رزم، ويصدر الإحداثيات بالبكسل وبقيم نسبية. **لا يتعرف بعد على الرتبة أو النوع (♠ ♥ ♦ ♣)** ولا يحصي الأوراق المخفية بشكل موثوق. لا تستخدم ناتجه لتنفيذ حركات تلقائية؛ يلزم إنشاء مجموعة بيانات موسومة يدوياً وقياس الدقة أولاً.

لتشغيل الاختبارات:

```bash
python -m pip install -r requirements-vision.txt
python -m unittest discover -s tests -v
```

## Card recognition prototype / نموذج التعرف على البطاقات

Run:
```bash
python -m pip install -r requirements-vision.txt
python vision/card_recognizer.py docs/reference-screenshots/screen-01.jpg --output out/cards.json
python -m unittest discover -s tests -v
```

This stage reads candidate card regions and attempts rank OCR if Tesseract is installed.
Suit output is deliberately limited to red/black family; exact heart/diamond/spade/club
classification is not implemented. All candidates are marked `needs_review`. Do not
connect this prototype to automatic tapping until it passes a manually labelled test set.
On Ubuntu, install the OCR engine with `sudo apt-get install tesseract-ocr`.

## Klondike Game State Engine

The new `solver/game_state.py` module validates a structured Klondike state and
generates conservative legal moves (tableau sequences, foundation moves, waste moves,
stock draw and waste recycle). Tableau columns are ordered bottom-to-top. Hidden cards
must be represented explicitly with `face_up: false`. It does not infer unknown cards,
search for a winning solution, or control the Android screen.

Example:
```bash
python solver/game_state.py docs/sample-state.json
python -m unittest discover -s tests -v
```

Important: this is a rule/state layer, not yet an autonomous solver. The screenshot
recognizer must first produce a manually verified state JSON. Stock draw order should
be calibrated against the target game's exact draw/recycle behavior.
