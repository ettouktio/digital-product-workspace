# مساحة العمل الرقمية · Digital Product Workspace

> **من الفكرة إلى أول بيع — في مسار واحد منظّم** · 32 فكرة منتج، أداة تقييم، 13 نموذجاً، خطة تسويق 90 يوماً، ومتابعة مبيعات.
> From idea to first sale — an all-in-one workspace for digital product creators.

[![Live](https://img.shields.io/badge/%D8%A7%D9%84%D9%85%D9%88%D9%82%D8%B9-%D9%85%D8%A8%D8%A7%D8%B4%D8%B1-4a9a8e?style=flat-square)](https://ettouktio.github.io/digital-product-workspace/)
[![CI](https://github.com/ettouktio/digital-product-workspace/actions/workflows/ci.yml/badge.svg)](https://github.com/ettouktio/digital-product-workspace/actions/workflows/ci.yml)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-ready-5dc9b8?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-4a9a8e?style=flat-square)

**[🚀 افتح مساحة العمل](https://ettouktio.github.io/digital-product-workspace/)** · **[📦 المستودع](https://github.com/ettouktio/digital-product-workspace)**

![Preview](assets/icons/og-image.png)

---

## ✨ نظرة عامة

**مساحة العمل الرقمية** أداة متكاملة لصانع المنتجات الرقمية العربي: من استكشاف الأفكار وتقييمها، إلى بناء المنتج وتسعيره وإعداد المتجر وصفحة البيع، ثم خطة تسويق مجانية 90 يوماً ومتابعة المؤشرات حتى الإطلاق.

مبنية كتطبيق صفحة واحدة (SPA) يعمل بالكامل في المتصفح، دون خادم أو تتبّع، مع حفظ محلي لبياناتك.

## 🧭 الأقسام

| القسم | ما يقدّمه |
| --- | --- |
| **لوحة البداية** | تقدّم عام، مسار من 6 مراحل، والقاعدة الذهبية |
| **بنك الأفكار** | 32 فكرة منتج رقمي مصنّفة (قوالب، كتب، دورات، موارد، أدوات، اشتراكات) مع بحث وتصفية |
| **تقييم الفكرة** | أداة تقييم من 5 معايير (25 نقطة) مع قرار فوري: ابدأ / عدّل / أجّل |
| **خطة التنفيذ** | بناء المنتج، التسعير، إعداد Payhip/Gumroad، وعناصر صفحة البيع |
| **النماذج** | 13 نموذجاً جاهزاً (وصف منتج، صفحة بيع، بريد، منشورات…) مع تعبئة الفراغات ونسخ |
| **التسويق المجاني** | خطة 90 يوماً، روتين أسبوعي، نظام محتوى «1 ← 10»، وأدوات ومؤشرات |
| **المتابعة والقياس** | تسجيل الزيارات/المشتركين/المبيعات أسبوعياً + رسم بياني + قائمة مهام |
| **الإطلاق** | قائمة إطلاق نهائية + خطة أول 60 دقيقة + ملخص المشروع |

## 🧱 التقنيات

- **HTML5 / CSS3 / JavaScript (ES2020)** — ملف واحد، بلا أطر عمل أو أدوات بناء.
- **CSS Custom Properties** + Grid/Flexbox — نظام تصميم داكن متسق ومتجاوب.
- **LocalStorage** — حفظ التقدّم والمؤشرات والملاحظات محلياً.
- **PWA** — قابل للتثبيت ويعمل دون اتصال (`manifest` + Service Worker).
- **إتاحة** — HTML دلالي، `aria-*`، وتنقّل بلوحة المفاتيح.

## 📁 هيكل المشروع

```text
digital-product-workspace/
├── index.html                # التطبيق كامل
├── 404.html                  # صفحة خطأ مخصصة
├── manifest.webmanifest      # بيانات PWA
├── sw.js                     # Service Worker (offline)
├── favicon.svg               # الأيقونة
├── assets/icons/             # أيقونات PNG + صورة OG
├── robots.txt · sitemap.xml  # تحسين محركات البحث
├── LICENSE · .gitignore      # MIT + إعدادات
└── .github/workflows/ci.yml  # التحقق التلقائي
```

## 🏁 التشغيل محلياً

```bash
git clone https://github.com/ettouktio/digital-product-workspace.git
cd digital-product-workspace
# افتح index.html مباشرة، أو:
python3 -m http.server 8080
# ثم http://localhost:8080
```

## 🔒 الخصوصية

- لا خادم، لا حسابات، لا تتبّع.
- كل البيانات في `localStorage` بمتصفحك، ويمكنك مسحها من زر **مسح كل البيانات**.

## 🤝 المساهمة

اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) و[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) قبل فتح Pull Request.

## 🛡️ الأمان

راجع [SECURITY.md](SECURITY.md) للإبلاغ عن أي مشكلة.

## 📄 الترخيص

[MIT](LICENSE) © 2026 Oussama Ettoukti

🌐 [الموقع الشخصي للمطوّر](https://ettouktio.github.io/)

---

<p align="center"><sub>صُمِّم وبُني بعناية — <a href="https://github.com/ettouktio">@ettouktio</a></sub></p>
