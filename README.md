<div dir="rtl">

# ASH Premium — الإصدارات الرسمية لويندوز

<div dir="ltr" align="center">

**ASH Premium** — Closed-source Arabic-first business suite (POS · Inventory · Purchasing · Reports · AI) for Windows — built with Electron + React + TypeScript

![platform](https://img.shields.io/badge/platform-Windows%2010%2F11%2064--bit-blue) ![license](https://img.shields.io/badge/license-Closed%20Source%20EULA-red) ![version](https://img.shields.io/badge/version-0.0.06-amber) ![offline](https://img.shields.io/badge/offline-100%25%20local-brightgreen)

</div>

---

## التحميل — الإصدار 0.0.06 (2026-12-06) — ترقية بريميوم شاملة

> 0.0.06 ترقية عميقة على 0.0.05: **Argon2id** لرموز الدخول + **نظام صلاحيات صارم** يُفرض في طبقة البيانات (لا يمكن للواجهة تجاوزه) + **سوبر سيرش** (Ctrl+K) عبر كل النظام + **متغيرات المنتجات** (لون/سعة) بمخزون وسعر خاص لكل متغير + **توليد SKU والباركود تلقائياً** (EAN-13 داخلي قابل للمسح) + **إيصال حراري بريميوم** بباركود حقيقي لرقم الفاتورة + **تصدير PDF** + **إشعارات/إيصالات مرفقة** بالمنصرفات (صور/PDF حتى 5MB) + **توب بار ذكي** + **مركز إعدادات** بستة تبويبات + **30 رسالة شكر دوارة** عند إغلاق الوردية + إصلاحات دقيقة (إشعارات صامتة، فروقات وردية زائفة، عروض أسعار ميتة، سلة موقوفة تضيع، شريط جانبي غير متجاوب).

| الملف | الوصف |
|---|---|
| `ASH-Premium-Setup-0.0.06.exe` | المثبّت الرسمي (موصى به) — NSIS بالعربية/الإنجليزية |
| `ASH-Premium-0.0.06-Portable.exe` | نسخة محمولة تعمل دون تثبيت |
| `SHA256SUMS.txt` | بصمات SHA-256 للتحقق من سلامة الملفات |
| `Ash-Premium-CodeSigning.cer` | شهادة التوقيع البرمجي العامة للناشر (Ash Premium) |

> ملاحظة الترقية: تدور مفاتيح توقيع الترخيص في 0.0.06 (توثيق مزدوج — رموز 0.0.04/0.0.05 تبقى قابلة للتحقق). بعد التحديث سيعيد التطبيق التحقق تلقائياً ويتلقى رمزاً جديداً — لا حاجة لإعادة التفعيل في الظروف العادية.

---

## التحميل — الإصدار 0.0.05 (2026-12-06) — تدقيق أمني شامل + صحة مالية

> **إن كنت تستخدم 0.0.03 أو أقدم وواجهت شاشة سوداء** — هذه النسخة (مثل 0.0.04) تحتوي الإصلاح الجذري المُثبت. 0.0.05 تضيف: مرتجعات جزئية صحيحة، فصل نقدي/بطاقة/آجل في الورديات، حفظ ذرّي للبيانات مع نسخ احتياطية (DPAPI)، رموز دخول مشفّرة بلا حساب افتراضي، واختبارات آلية شاملة.

| الملف | الوصف |
|---|---|
| `ASH-Premium-Setup-0.0.05.exe` | المثبّت الرسمي (موصى به) — NSIS بالعربية/الإنجليزية + اتفاقية ترخيص واضحة |
| `ASH-Premium-0.0.05-Portable.exe` | نسخة محمولة تعمل دون تثبيت |
| `SHA256SUMS.txt` | بصمات SHA-256 للتحقق من سلامة الملفات |
| `Ash-Premium-CodeSigning.cer` | شهادة التوقيع البرمجي العامة للناشر (Ash Premium) |

> **تحقق من السلامة (اختياري):** `certutil -hashfile ASH-Premium-Setup-0.0.05.exe SHA256` ثم قارن الناتج مع `SHA256SUMS.txt`.
>
> **تحقق من التوقيع (اختياري):** حمّل `Ash-Premium-CodeSigning.cer` ثم: `signtool verify /pa /all ASH-Premium-Setup-0.0.05.exe` بعد تثبيت الشهادة في مخزن الجذر الموثوق (لأغراض التحقق اليدوي فقط — ويندوز يعرض الناشر تلقائياً في خصائص الملف ⇐ التوقيعات الرقمية).

## التثبيت

1. حمّل المثبّت وشغّله — الناشر موقّع رقمياً باسم **Ash Premium** (قد يظهر تحذير SmartScreen، اضغط «معلومات أكثر» ثم «تشغيل على أي حال»)
2. اتبع خطوات المثبّت (اختيار المجلد، اختصارات سطح المكتب وقائمة ابدأ)
3. عند أول تشغيل أدخل **البريد الإلكتروني + رقم الهاتف + كود التفعيل** المسلّمة إليك مع ترخيصك — مرة واحدة فقط
4. يعمل التطبيق بعدها **محلياً 100% دون إنترنت**، ويتصل بالخادم للتأكد من الترخيص بفترة سماحية 14 يوماً (بطريقة صارمة)

## ما الجديد في 0.0.06 (2026-12-06)؟

- **Argon2id لرموز الدخول** (WASM خالص، معايير OWASP: m=19MB · t=2 · p=1) — أقوى معيار تجزئة مفتوح، مع ترقية تلقائية لرموز PBKDF2 القديمة عند أول دخول ناجح
- **نظام صلاحيات صارم ثلاثي الطبقات** (22 صلاحية × 3 أدوار) يُفرض في طبقة البيانات نفسها — كل عملية تتحقق صلاحيتها قبل أي كتابة والواجهة لا تستطيع التجاوز؛ دور الكاشير مُتحقَّق فعلياً بالمتصفح
- **سوبر سيرش (Ctrl+K)**: بحث فوري عبر المنتجات (بمتغيراتها وباركوداتها) والعملاء والموردين والفواتير والمنصرفات والصفحات والإجراءات
- **متغيرات المنتجات** (لون/سعة/حزمة): لكل متغير SKU وباركود وسعر ومخزون خاص — ومخزون المنتج = مجموع متغيراته دائماً
- **توليد SKU والباركود تلقائياً**: ASH-XX-#### مشتق من التصنيف + EAN-13 داخلي ببادئة 200 (نطاق المتجر GS1) برقم تحقق صحيح — قابلان للتعديل بتفرد صارم
- **بيع بالباركود**: امسح الرقم في نقاط البيع ثم Enter — يُضاف للسلة مباشرة
- **إيصال حراري بريميوم**: ترويسة المتجر، بنود المتغيرات وخصوماتها، **باركود EAN-13 حقيقي قابل للمسح لرقم الفاتورة**، 30 رسالة شكر دوارة، وتقرير Z عند إغلاق الوردية
- **تصدير PDF** (نقاط البيع/المبيعات/المرتجعات/تقرير الوردية) عبر حوار حفظ أصلي
- **مرفقات المنصرفات**: صور JPG/PNG/WebP/GIF/BMP/HEIC + PDF حتى 5MB بقائمة MIME صارمة، معاينة داخلية، وتخزين خارج القاعدة المشفرة
- **توب بار ذكي** (سحب النافذة، ساعة حية، شارة الوردية بمدتها، جرس المخزون) + **مركز إعدادات بستة تبويبات** (الوضع الفاتح افتراضياً) + شريط جانبي متجاوب
- **مخزون ذكي** (ركود 30 يوماً، أسرع الأصناف، تقييم دفتري/بيعي) + **مخططات تقارير بريميوم** (كبار العملاء، توزيع المنصرفات، أكثر الفئات نشاطاً)
- حقول بريميوم للإلكترونيات: الماركة، الموديل، الضمان، الحالة (جديد/مجدَّد/مستعمل)، مع تصنيفات جاهزة
- **إصلاحات QA آلي**: إشعارات صامتة تحت StrictMode، فروقات وردية زائفة، عروض أسعار ميتة، سلال موقوفة تضيع عند التنقل، شريط جانبي غير متجاوب
- **اختبارات**: 35/35 وحدة · typecheck نظيف · 18/18 شاشة بالمتصفح · 9 قياسات شاشة (320–1440) بلا تجاوز أفقي

## ما الجديد في 0.0.05 (2026-12-06)؟

- **إصلاح جذري نهائي لـ«الشاشة السوداء + بطء التشغيل»** — السبب الحقيقي وُجد ومُثبت تجريبياً: إعداد تصلّب واحد (مصهر `GrantFileProtocolExtraPrivileges`) كان يحظر تحميل سكربتات الواجهة (module scripts) من `file://`، فلا يُنفَّذ أي JavaScript نهائياً: نافذة داكنة فارغة ثم رسالة «استغرق تحميل الواجهة وقتاً أطول من المتوقع» بعد 20 ثانية. أُصلح مع الإبقاء على كامل طبقات الحماية الأخرى (asan integrity، منع RunAsNode، إلخ)
- **بوابة جودة صارمة قبل النشر**: البناء لا يُنشر إلا إذا أثبت اختبار CI حقيقي أن الواجهة أُقلعت فعلاً على ويندوز (علامة إقلاع ملفية) — لا يكفي بقاء العملية حية كما كان سابقاً
- **تحقق كامل مُوثق**: التفعيل الحقيقي ضد الخادم الإنتاجي ينجح ويربط الجهاز، الإقلاع دون إنترنت بفترة السماحية يعمل، التوافق من 1024×700 حتى 2560×1440
- اتفاقية ترخيص عربية/إنجليزية واضحة داخل المثبّت (UTF-8 BOM)
- توقيع برمجي باسم الناشر Ash Premium + بصمات SHA-256 منشورة

## ما الجديد في 0.0.04 (2026-12-05)؟

- **إصلاح «التجميد بعد التثبيت»**: النافذة تظهر فوراً مع شاشة تحميل، وبوابة الترخيص تعمل في الخلفية
- **اتفاقية الترخيص واضحة تماماً**: نص عربي/إنجليزي احترافي أثناء التثبيت (إصلاح الرموز المشوهة)
- **إقلاع أسرع**: بصمة الجهاز تُحسب باستعلامات متوازية سريعة
- **تحقق صارم كل 14 يوماً** مع نبض دوري كل 6 ساعات وسماحية أوفلاين مضبوطة من الإدارة
- إعادة تطوير كاملة: **React + TypeScript + Tailwind** — 18 شاشة احترافية
- **حفظ فوري متين** لكل عملية بيع — لا فواتير مفقودة أبداً
- تقارير أرباح وخسائر كاملة، ورديات بفارق صندوق، جرد بفروقات، ذمم وسداد
- لوحة تحكم إدارية كاملة + موقع رسمي: https://ash-premium.vercel.app

## المتطلبات

Windows 10/11 (64-bit) · 4GB RAM · 500MB مساحة حرة

## ملاحظة قانونية

هذا المنتج **مغلق المصدر** وجميع حقوقه محفوظة © 2026 Ash Premium. التحميل والاستخدام وفق اتفاقية الترخيص المرفقة داخل المثبّت. يُمنع هندسة البرنامج عكسياً أو إعادة توزيعه أو مشاركة أكواد التفعيل.

---

### English summary

ASH Premium is a closed-source Windows desktop suite for retail businesses (POS, inventory, purchasing, reports, customers). Version 0.0.06 (2026-12-06) is a deep premium upgrade: Argon2id PIN hashing (pure WASM, OWASP parameters) with a transparent PBKDF2 upgrade-on-login path; a strict 3-layer permission system (22 permissions × 3 roles) enforced in the data layer so the UI cannot bypass it; Ctrl+K SuperSearch across the entire app; product variants (color/capacity/bundle) with own SKU/barcode/price/stock and a master-equals-sum stock invariant; auto-generated editable SKUs (ASH-XX-####) and internal EAN-13 barcodes (GS1 store prefix + check digit); barcode-first selling; a premium thermal receipt with a real scannable EAN-13 barcode of the invoice number and 30 rotating thank-you messages; native PDF export (POS / sales / returns / Z-report); expense receipt attachments (images + PDF ≤ 5MB) behind a strict MIME whitelist; a smart topbar and a six-tab settings hub with light mode as default; deep inventory intelligence and premium report charts. Dual-key Ed25519 license verification keeps 0.0.04/0.0.05 tokens valid — no re-activation required. The earlier Windows "black screen / slow startup" issue was definitively root-caused and fixed in 0.0.04+ (the disabled GrantFileProtocolExtraPrivileges fuse had blocked all module scripts on file://, so no JS ever executed), and every release since passes a hard CI gate that requires proof the renderer actually booted before publishing. Stack: Electron + React 18 + TypeScript + Tailwind CSS 4, hwid-bound Ed25519 licensing, and an admin panel + website (Next.js 16 + shadcn/ui + Neon PostgreSQL) at https://ash-premium.vercel.app. First-run activation requires email + phone + activation code issued by the publisher. All rights reserved © 2026 Ash Premium.

</div>
