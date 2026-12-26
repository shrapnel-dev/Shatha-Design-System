# Shatha Design System

مهارة توجيه فني وتصميم واجهات عربية لوكلاء الذكاء الاصطناعي. تساعد الوكيل على اتخاذ قرارات الهوية والألوان والخطوط RTL والشرائط والأقسام والحركة والمكونات قبل كتابة الكود وأثناءه وبعد فحص النتيجة، مع قواعد تمنع التدرج البنفسجي والبطاقات المتشابهة وشكل الآلة العام.

الإضافة مهارة إرشاد فقط ولا تضيف أدوات MCP أو تجمع بيانات أو تطلب مفاتيح.

## المحتوى

```text
Shatha-Design-System/
  antigem-plugins.json
  README.md
  shatha-design/
    manifest.json
    icon.svg
    skills/
      shatha_design.md
      shatha_design/
        art-direction.md
        color-systems.md
        arabic-typography.md
        layout-and-bars.md
        motion-and-interaction.md
        components-and-states.md
        stacks-php-html-frameworks.md
        reference-study.md
        visual-audit.md
        anti-slop-rules.md
        examples.md
  standalone-skill/
    shatha-design/
      SKILL.md
      references/
        art-direction.md
        color-systems.md
        arabic-typography.md
        layout-and-bars.md
        motion-and-interaction.md
        components-and-states.md
        stacks-php-html-frameworks.md
        reference-study.md
        visual-audit.md
        anti-slop-rules.md
        examples.md
```

## التثبيت في AntiGem

1. افتح AntiGem واذهب إلى **Settings → Custom AntiGem Plugins → Repositories**.
2. أضف المستودع: `shrapnel-dev/Shatha-Design-System` أو رابط المستودع إذا كان الحقل يطلب URL.
3. انتظر تحميل الفهرس `antigem-plugins.json`.
4. اختر **Shatha Design System** بالمعرف `shatha-design` واضغط **تثبيت**.
5. وافق على الإضافة الجديدة إذا طلب AntiGem ذلك، ثم افتح محادثة جديدة أو أعد تحميل قائمة المهارات.

عند وجود إصدار أحدث، ارفع `version` في `shatha-design/manifest.json` وفي `antigem-plugins.json` معًا.

## الاستدعاء بـ `/plu:` في OpenCode داخل AntiGem

الاستدعاء المباشر لمهارة الإضافة:

```text
/plu:shatha-design:shatha_design صمّم لي موقعًا عربيًا داكنًا لهوية هادئة.
```

أو اكتب:

```text
/plu:shatha-design
```

لفتح قائمة مهارات الإضافة ثم اختيار `shatha_design`.

يمكنك أيضًا كتابة طلب تصميم مباشرة بعد استدعاء المهارة، مثل:

```text
/plu:shatha-design:shatha_design ابنِ صفحة هبوط عربية RTL بهوية كحلية وذهبي محدود، ثم راجع الجوال.
```

## استعمالها كمهارة SKILL.md مستقلة

انسخ مجلد `standalone-skill/shatha-design` إلى مكان المهارات في الوكيل الذي يدعم ملف `SKILL.md` مع مجلد `references`، أو أضف محتواه إلى نظام المهارات في الوكيل. ملف `SKILL.md` يحتوي بيانات وصفية في البداية باسم المهارة ووصف يشرح متى تستعملها، وروابط نسبية إلى ملفات `references`.

## طريقة عمل المهارة

1. فهم الغرض والجمهور والمزاج والقيود.
2. كتابة أطروحة تصميم قصيرة قبل الكود.
3. اختيار اتجاه بصري واحد متماسك.
4. بناء ألوان ومتغيرات وخطوط ومسافات ونظام مكونات.
5. التنفيذ مع احترام المكدس والبيانات الحقيقية.
6. نقد بصري على الجوال وسطح المكتب وRTL والحالات، إصلاح أخطر العيوب وإعادة الفحص.

## الحدود بصدق

- هذه مهارة إرشاد وتنفيذ، وليست ضمانًا لجودة بصرية تلقائية.
- مراجعة الشكل الحقيقي تحتاج متصفحًا أو قدرة على رؤية لقطات؛ إن لم تكن متاحة يجب على الوكيل أن يصرح بذلك.
- لا تنشئ بيانات تجارية حقيقية مثل أسعار أو عملاء أو شهادات إذا لم يقدمها المشروع.
- لا تنسخ كودًا أو نصوصًا أو شعارات أو صورًا أو هوية موقع مرجعي.
- لا تضف اعتماديات أو تكسر وظائف المشروع لمجرد التصميم.
- لم أجرّب التثبيت داخل تطبيقات AntiGem أو OpenCode من هذه البيئة؛ تم التحقق من تنسيق الملفات والروابط محليًا فقط. خطوات التثبيت أعلاه تتبع واجهة AntiGem الموثقة، وقد تختلف تسمياتها قليلًا حسب الإصدار.

## الترخيص والأصل

المحتوى والأيقونة في هذا المستودع أصلان لهذه المهارة. أي خطوط أو مكتبات أو أيقونات خارجية يذكرها الدليل تبقى خاضعة لرخصها ولا تضمّن هنا.
