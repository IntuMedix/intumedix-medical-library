# 🩺 IntuMedix Offline Medical Library & Dictionary (`v1.0.0`)

المكتبة الطبية الكاملة والقاموس الطبي والعام الأوفلاين لإضافة أنكي **`IntuScope & IntuPDF` (`intumedix_medhover`)**.

---

## ⬇️ التحميل السريع بضغطة زر | Direct 1-Click Downloads

| الحزمة | المحتوى | الحجم المضغوط (التحميل) | الحجم بعد التجهيز | رابط التحميل المباشر من GitHub |
|---|---|---|---|---|
| **📚 الموسوعة الطبية الكاملة** | **`63,349` مفهوم طبي** + **`511` دواءً** + **`296` صورة تشخيصية** (`12` حزمة شاملة لـ Wikipedia Medicine/Pharmacology, OpenFDA, MedlinePlus NIH, Guidelines, Radiology/Open-i Atlases) | `207.5 MB` | `564.7 MB` DB + `72 MB` Media | [`intumedix_full_concepts.zip`](https://github.com/IntuMedix/intumedix-medical-library/releases/latest/download/intumedix_full_concepts.zip) |
| **📖 القاموس الطبي والعام الكامل** | **`149,777` مدخل** (`63,365` مصطلح طبي + `86,412` كلمة عامة من ArabEyes + `293,119` فهرس عكسي عربي↔إنجليزي + ترجمة Wikidata متعددة اللغات) | `29.1 MB` | `76.2 MB` | [`medical_dictionary_full.db.gz`](https://github.com/IntuMedix/intumedix-medical-library/releases/latest/download/medical_dictionary_full.db.gz) |
| **🧾 ملف التحقق والمعلومات** | SHA-256 checksums, sizes & release metadata | `< 2 KB` | — | [`library_manifest.json`](https://github.com/IntuMedix/intumedix-medical-library/releases/latest/download/library_manifest.json) |

---

## 🚀 طريقة الاستخدام داخل Anki (بدون أي تعقيد — Windows & macOS)

1. ثبّت إضافة **`IntuScope & IntuPDF` (`v3.8.0+`)** في Anki.
2. افتح من القائمة: **`Tools → IntuScope & IntuPDF → 🚀 معالج التجهيز السريع بضغطة زر`**.
3. اضغط بضغطة زر واحدة على ما يناسبك:
   - **⚡ تثبيت وتجهيز الكل** (لتحميل الأساسيات + الموسوعة الكبرى 63k + القاموس الكامل 80MB + محرك الترجمة AI).
   - أو **⬇️ تحميل المفاهيم الكاملة (63k)** وحدها.
   - أو **⬇️ تحميل القاموس الكامل (80.6 MB)** وحده.

---

## 🔄 التحديثات التلقائية الذكية (Delta Updates — `v3.8.0+`)

- عند رفع أي حزم طبية جديدة (`.imkpkg.zip`) أو تحديث القاموس أو ملفات إضافية لاحقاً إلى هذا المستودع، **يُنبّه Anki الطلاب تلقائياً** بظهور رسالة توضح الملفات الجديدة وحجمها فقط!
- بالضغط على **"⚡ تحديث الملفات الجديدة فقط الآن"** (أو من **`Tools → IntuScope & IntuPDF → 🔔 فحص تحديثات المكتبة الطبية`**)، تُحمَّل وتُثبَّت **الملفات المحدّثة أو الجديدة فقط** مع التحقق عبر `SHA-256` ودون الحاجة إطلاقاً لإعادة تحميل المكتبة الكامل (`207.5 MB`).
- يمكن للمؤلف نشر التحديثات إما عبر سطر الأوامر (`publish_library_update.py`) أو برفع ملفات `.imkpkg.zip` مباشرة داخل مجلد [`updates/`](./updates/README.md) أو عبر **GitHub Releases**.

---

## 🔒 Checksums (SHA-256)

- `intumedix_full_concepts.zip`: `0d212581519e77d2ac1c8986fb7b8d4b215a0871269459e0da8d9bff2670f00c`
- `medical_dictionary_full.db.gz`: `599c83e965d972a1e040e29753550875de6ae6919f144a5548ba07decee83b6e`
- `medical_dictionary.db` (uncompressed): `18832966ee668f89caacef51860f73884b7ac99da4644df7c81ddaa5935650a2`

---

## 📜 المصادر والتراخيص المفتوحة | Sources & Open Licenses

راجع ملف [`ATTRIBUTION.md`](./ATTRIBUTION.md) للاطلاع على التراخيص الكاملة لكل مصدر طبي (`CC BY-SA 4.0`, `CC0 1.0`, `Public Domain`, `CC BY 4.0`, `ArabEyes Open-Source Dictionary`).
