# مختبر عدالة نماذج الذكاء الاصطناعي وكشف التحيّز | AI Fairness & Bias Audit Lab

**المبرمج مرتضى / Programmer Mortada**

🔗 المعاينة الحية / Live preview: https://murtaza-omr.github.io/ai-fairness-bias-audit-lab/

## الوصف (عربي)
تدقيق تحيّز حقيقي لنماذج الذكاء الاصطناعي على بياناتك أنت، محلياً بالكامل في المتصفح (لا تُرفع بياناتك لأي خادم) — مثل أدوات Fairlearn وAequitas الأمريكية، بالعربي والإنجليزي:
- لوحة تحكم بارزة بـ8 مؤشرات حية: صفوف، مجموعات، دقة، AUC، فجوة التكافؤ الديموغرافي، نسبة الأثر المتباين (قاعدة 80٪ EEOC)، فجوة تكافؤ الفرص، وخطأ المعايرة ECE.
- مقاييس عدالة رسمية: تكافؤ ديموغرافي (فرق ونسبة)، تكافؤ فرص، احتمالات متساوية، تكافؤ تنبؤي، فرق FNR والدقة — بأحكام ناجح/مراقبة/فاشل وعتبات معلنة.
- أداء كل مجموعة: معدل أساسي، معدل اختيار، TPR/FPR/FNR، Precision، دقة، F1، ECE — مع تحليل تقاطعي بمجموعة ثانية اختيارية.
- مسح عتبة يرسم الدقة مقابل فجوة التكافؤ ويقترح أفضل توازن، وفترة ثقة Bootstrap (400 إعادة معاينة ببذرة ثابتة).
- معالجة محسوبة: عتبات مساوية لكل مجموعة + أوزان إعادة ترجيح Kamiran–Calders، مع تنبيه قانوني.
- مساعد صابونة AI داخل المشروع يجيب من بياناتك الحالية، وتصدير تقرير JSON وجدول CSV.

## Description (English)
A real AI fairness audit on your own data, fully local in the browser (nothing is uploaded) — like US tools Fairlearn and Aequitas, in Arabic and English:
- Prominent dashboard with 8 live indicators: rows, groups, accuracy, AUC, demographic-parity gap, disparate-impact ratio (EEOC 80% rule), equal-opportunity gap, and ECE calibration error.
- Official fairness metrics: demographic parity (difference & ratio), equal opportunity, equalized odds, predictive parity, FNR and accuracy differences — with pass/monitor/fail verdicts and declared bands.
- Per-group performance: base rate, selection rate, TPR/FPR/FNR, precision, accuracy, F1, ECE — plus optional intersectional analysis with a second group.
- Threshold sweep plotting accuracy vs parity gap with a best-balance suggestion, and a seeded bootstrap confidence interval (400 resamples).
- Computed mitigation: per-group equalizing thresholds + Kamiran–Calders reweighing weights, with a legal caution.
- Built-in Sabouna AI assistant answering from your current data, plus JSON report and CSV table export.

## طريقة الاستخدام / How to use
1. افتح رابط المعاينة — تُحمَّل عيّنة اصطناعية موسومة للتجربة. / Open the preview — a labeled synthetic sample loads for trying.
2. الصق أو ارفع CSV بياناتك: نتيجة حقيقية + درجة نموذج (0–1) + مجموعة حساسة. / Paste or upload your CSV: true outcome + model score (0–1) + sensitive group.
3. اختر الأعمدة من القوائم وحرّك عتبة القرار؛ راقب لوحة التحكم والرسوم. / Pick the columns and move the decision threshold; watch the dashboard and charts.
4. راجع جدول مقاييس العدالة وأداء كل مجموعة، وجرّب قسم المعالجة. / Review the fairness table and per-group performance, then try the mitigation section.
5. صدّر تقرير JSON أو جدول CSV. / Export the JSON report or CSV table.

## التواصل / Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+1 763 342 2732](tel:+17633422732) · [+44 7576 061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
