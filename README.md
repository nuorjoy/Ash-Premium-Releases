<div dir="rtl">

# ASH Premium — الإصدارات الرسمية لويندوز

<div dir="ltr" align="center">

**ASH Premium** — Closed-source Arabic-first business suite (POS · Inventory · Purchasing · Reports · AI) for Windows — built with Electron + React + TypeScript

![platform](https://img.shields.io/badge/platform-Windows%2010%2F11%2064--bit-blue) ![license](https://img.shields.io/badge/license-Closed%20Source%20EULA-red) ![version](https://img.shields.io/badge/version-0.0.04-amber) ![offline](https://img.shields.io/badge/offline-100%25%20local-brightgreen)

</div>

---

## التحميل — الإصدار 0.0.04

| الملف | الوصف |
|---|---|
| `ASH-Premium-Setup-0.0.04.exe` | المثبّت الرسمي (موصى به) — NSIS بالعربية/الإنجليزية + اتفاقية ترخيص واضحة |
| `ASH-Premium-0.0.04-Portable.exe` | نسخة محمولة تعمل دون تثبيت |
| `SHA256SUMS.txt` | بصمات SHA-256 للتحقق من سلامة الملفات |
| `Ash-Premium-CodeSigning.cer` | شهادة التوقيع البرمجي العامة للناشر (Ash Premium) |

> **تحقق من السلامة (اختياري):** `certutil -hashfile ASH-Premium-Setup-0.0.04.exe SHA256` ثم قارن الناتج مع `SHA256SUMS.txt`.
>
> **تحقق من التوقيع (اختياري):** حمّل `Ash-Premium-CodeSigning.cer` ثم: `signtool verify /pa /all ASH-Premium-Setup-0.0.04.exe` بعد تثبيت الشهادة في مخزن الجذر الموثوق (لأغراض التحقق اليدوي فقط — ويندوز يعرض الناشر تلقائياً في خصائص الملف ⇐ التوقيعات الرقمية).

## التثبيت

1. حمّل المثبّت وشغّله — الناشر موقّع رقمياً باسم **Ash Premium** (قد يظهر تحذير SmartScreen في أول إصدار، اضغط «معلومات أكثر» ثم «تشغيل على أي حال»)
2. اتبع خطوات المثبّت (اختيار المجلد، اختصارات سطح المكتب وقائمة ابدأ)
3. عند أول تشغيل أدخل **البريد الإلكتروني + رقم الهاتف + كود التفعيل** المسلّمة إليك مع ترخيصك — مرة واحدة فقط
4. يعمل التطبيق بعدها **محلياً 100% دون إنترنت**، ويتصل بالخادم مرة كل 14 يوماً للتأكد من الترخيص (بطريقة صارمة)

## ما الجديد في 0.0.04؟

- **إصلاح جذري لـ«التجميد بعد التثبيت»**: النافذة تظهر **فوراً** مع شاشة تحميل، وبوابة الترخيص تعمل في الخلفية — بلا انتظار على أي شيء (كان السبب: حجب إنشاء النافذة خلف فحوصات بطيئة)
- **اتفاقية الترخيص واضحة تماماً**: نص عربي/إنجليزي احترافي أثناء التثبيت (إصلاح الرموز المشوهة)
- **توقيع برمجي**: المثبّت والملف التنفيذي موقّعان باسم الناشر Ash Premium (SHA-256 + طابع زمني)
- **إقلاع أسرع**: بصمة الجهاز تُحسب باستعلامات متوازية سريعة
- **تحقق صارم كل 14 يوماً** مع نبض دوري كل 6 ساعات وسماحية أوفلاين مضبوطة من الإدارة

## ما الجديد في 1.0.0 — Professional Edition؟

- **إصلاح نهائي لمشكلة «الشاشة السوداء»** التي أبلغ عنها بعض المستخدمين على ويندوز:
  - وضع آمن ذكي: إن تعثر تسريع الرسوميات (GPU) على جهازك يتحول التطبيق تلقائياً للرسم البرمجي دون أي تدخل، مع شاشة تشخيص واضحة بدل النافذة الفارغة
  - حاجز أخطاء ومراقب إقلاع — أي مشكلة تظهر برسالة وعمل واضح
- إعادة تطوير كاملة: **React + TypeScript + Tailwind** — 18 شاشة احترافية جديدة
- **حفظ فوري متين** لكل عملية بيع — لا فواتير مفقودة أبداً
- تقارير أرباح وخسائر كاملة، ورديات بفارق صندوق، جرد بفروقات، ذمم وسداد
- لوحة تحكم إدارية جديدة كلياً للمشرفين + موقع رسمي جديد: https://ash-premium.vercel.app

## المتطلبات

Windows 10/11 (64-bit) · 4GB RAM · 500MB مساحة حرة

## ملاحظة قانونية

هذا المنتج **مغلق المصدر** وجميع حقوقه محفوظة © 2026 Ash Premium. التحميل والاستخدام وفق اتفاقية الترخيص المرفقة داخل المثبّت. يُمنع هندسة البرنامج عكسياً أو إعادة توزيعه أو مشاركة أكواد التفعيل.

---

### English summary

ASH Premium is a closed-source Windows desktop suite for retail businesses (POS, inventory, purchasing, reports, customers). Version 1.0.0 is a complete professional rewrite (Electron + React 18 + TypeScript + Tailwind CSS 4) featuring a permanent fix for the reported Windows "black screen" (GPU crash resilience with automatic safe mode, React error boundary, boot watchdog), immediate durable encrypted persistence, 18 fully rebuilt business screens, strict hwid-bound Ed25519 licensing with 14-day offline grace, and a brand-new admin panel + website (Next.js 16 + shadcn/ui + Neon PostgreSQL) at https://ash-premium.vercel.app. First-run activation requires email + phone + activation code issued by the publisher. All rights reserved © 2026 Ash Premium.

</div>
