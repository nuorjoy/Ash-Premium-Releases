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

## ما الجديد في هذه البناءة (2026-12-06)؟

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

ASH Premium is a closed-source Windows desktop suite for retail businesses (POS, inventory, purchasing, reports, customers). Version 0.0.04 (rebuilt 2026-12-06) ships the definitive fix for the reported Windows "black screen / slow startup": a hardening fuse (`GrantFileProtocolExtraPrivileges`) had been blocking all Vite module scripts on `file://` pages, so no JS ever executed — an empty dark window followed by the 20-second slow-boot dialog. The fix keeps every other hardening layer (ASAR integrity, RunAsNode off, etc.) and adds a hard CI release gate that requires proof the renderer actually booted (file marker), plus a verified end-to-end flow: real activation against the production license server, fully offline operation within the 14-day grace window, and layout compatibility from 1024×700 to 2560×1440. Stack: Electron + React 18 + TypeScript + Tailwind CSS 4, strict hwid-bound Ed25519 licensing, and a brand-new admin panel + website (Next.js 16 + shadcn/ui + Neon PostgreSQL) at https://ash-premium.vercel.app. First-run activation requires email + phone + activation code issued by the publisher. All rights reserved © 2026 Ash Premium.

</div>
