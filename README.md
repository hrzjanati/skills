<div align="center">

<img src="https://raw.githubusercontent.com/hrzjanati/skills/main/assets/banner.svg" alt="HRZJanati Skills — 32 agent skills, from idea to production" width="100%">

**مجموعه ۳۲ اسکیل برای ساختن یک محصول دیجیتال از صفر: وب، PWA، اندروید و iOS، تا انتشار روی هم‌روش**

[![npm version](https://img.shields.io/npm/v/hrzjanati-skills?style=flat-square)](https://www.npmjs.com/package/hrzjanati-skills)
[![npm downloads](https://img.shields.io/npm/dm/hrzjanati-skills?style=flat-square)](https://www.npmjs.com/package/hrzjanati-skills)
[![GitHub stars](https://img.shields.io/github/stars/hrzjanati/skills?style=flat-square)](https://github.com/hrzjanati/skills)
![Claude Code](https://img.shields.io/badge/Claude-Code-D97757?style=flat-square)
![Codex](https://img.shields.io/badge/OpenAI-Codex-111827?style=flat-square)
![Skills](https://img.shields.io/badge/skills-32-0d9488?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20-339933?style=flat-square)

[🚀 نصب](#install) · [🏗️ چطور محصول می‌سازد](#how) · [📏 قانون‌های کیت](#rules) · [📚 اسکیل‌ها](#skills) · [🧩 پروژه‌های بالادستی](#upstream) · [🇮🇷 سرویس‌ها](#iran) · [⌨️ دستورات](#cli)

</div>

---

> ✍️ **همهٔ ۳۲ اسکیل این مجموعه را [حسین رضازاده جنتی (HRZJanati)](https://hrzjanati.ir) نوشته است.** جایی که روش یک پروژهٔ شناخته‌شده بهتر بوده، اسکیل آن را کپی نمی‌کند؛ موقع کار آن را از مخزن اصلی می‌گیرد و دنبال می‌کند، با ذکر منبع ([پروژه‌های بالادستی](#upstream)).

<a id="install"></a>
## 🚀 نصب سریع | Quick start

پیش‌نیاز: Node.js 20 یا جدیدتر.

```bash
npx hrzjanati-skills@latest setup
```

| هدف | دستور |
| --- | --- |
| 🧩 بسته استارتاپ | `npx hrzjanati-skills@latest install startup --agent both --yes` |
| 📦 تمام اسکیل‌ها | `npx hrzjanati-skills@latest install all --agent both --yes` |
| 🟠 Claude Code | `npx hrzjanati-skills@latest install startup --agent claude --yes` |
| ⚫ Codex | `npx hrzjanati-skills@latest install startup --agent codex --yes` |
| 📁 پروژه جاری | `npx hrzjanati-skills@latest install startup --agent both --project --yes` |

نصب‌کننده وابستگی خارجی npm ندارد؛ از اسکیل‌های مدیریت‌شده پشتیبان می‌گیرد و اسکیل‌های مدیریت‌نشده را جایگزین نمی‌کند.

<a id="how"></a>
## 🏗️ با یک جمله، یک محصول کامل | How a product gets built

<img src="https://raw.githubusercontent.com/hrzjanati/skills/main/assets/workflow.svg" alt="Plan, design, build, test, secure, deploy, monitor" width="100%">

بعد از نصب، فقط بنویسید:

> یک اپ مدیریت ساختمان برایم بساز.

اسکیل مادر (`startup-orchestrator`) کار را در سه مرحله پیش می‌برد و فقط دو بار از شما چیزی می‌پرسد:

### ۱. پرسش‌ها، همه در یک پیام

| موضوع | چه می‌پرسد |
| --- | --- |
| محصول | ایده در یک جمله، نقش‌ها (مثلاً مدیر، ساکن، سرایدار) و کارهای اصلی هر نقش |
| پلتفرم | وب، PWA، اندروید، iOS؛ برای موبایل: Native یا Flutter، و انتشار در کدام استور |
| حساب و سرویس‌ها | ورود با پیامک (کاوه‌نگار)، پرداخت (زیبال)، پیامک یادآوری (صبانوین)، و وضعیت ثبت کسب‌وکار و اینماد |
| زبان | زبان‌ها و زبان پیش‌فرض؛ فارسی یعنی راست‌به‌چپ |
| انتشار | روی هم‌روش منتشر شود یا نه؛ اسم اپ، دامنه، مخزن |
| طراحی | رنگ و لوگو، تیره و روشن؛ **«طرحی که دوست داری را بفرست تا از رویش بسازم»** |
| داده و محدودیت | داده‌های حساس، خارج از محدوده، مهلت |

هر سؤالی که جواب نگیرد، پیش‌فرض روشنی دارد و اعلام می‌شود.

### ۲. مشخصات و برنامه، یک تأیید

`docs/spec.md` (نقش‌ها، پلتفرم‌ها، امکانات نسخهٔ اول با معیار پذیرش، ماتریس دسترسی، مدل داده، طراحی) و `docs/plan.md` (برش‌های عمودی به ترتیب ساخت، با فایل‌ها و تست‌هایشان) نوشته می‌شوند، خلاصه‌شان نمایش داده می‌شود و یک بار تأیید می‌گیرد.

### ۳. ساخت تا آخر، بدون توقف

| مرحله | اسکیل‌های کیت | روشی که از بیرون می‌گیرد |
| --- | --- | --- |
| ۱. برنامه | `startup-planning` | Superpowers: brainstorming و writing-plans |
| ۲. پایه | `django-architecture`، `python-development`، `database-design`، `environment-secrets`، `localization-i18n` | Trail of Bits: modern-python و sharp-edges |
| ۳. حساب کاربری | `django-user-model`، `django-accounts`، `django-otp-auth` | |
| ۴. سرویس‌ها | `kavenegar-sms`، `sabanovin-sms`، `zibal-payment`، `iran-business-compliance` | مستندات رسمی کاوه‌نگار، زیبال، اینماد و شاپرک |
| ۵. رابط کاربری | `frontend-design`، `web-development` | چیدمان با UI/UX Pro Max، بازبینی UX و UI با Apple Design، Anthropic frontend-design |
| ۶. موبایل و PWA | `mobile-app` | مستندات PWA، Android، Flutter، Apple، کافه‌بازار و مایکت |
| ۷. ساخت و تست هر بخش | `django-api`، `python-testing`، `webapp-testing` | Anthropic webapp-testing |
| ۸. سخت‌سازی | `secure-coding`، `code-review`، `penetration-testing` | Superpowers code review، OWASP ASVS 5.0، Trail of Bits |
| ۹. آماده‌سازی انتشار | `github-ci-cd`، `docker-deployment` | |
| ۱۰. استقرار | `hamravesh-darkube` | مستندات رسمی دارکوب |
| ۱۱. نگهداری | `monitoring-logging`، `performance-optimization`، `seo-accessibility` | |

پیشرفت در `docs/progress.md` ثبت می‌شود، پس اگر جلسه قطع شود، جلسهٔ بعد از همان‌جا ادامه می‌دهد. اسکیل فقط برای کارهایی می‌ایستد که از خود شما برمی‌آید: واردکردن کلیدها، هر کار پولی یا پیامک واقعی، ورود به پنل‌ها و استورها، و حذف داده. نصب اسکیل به معنی پرداخت، ارسال پیامک یا استقرار خودکار نیست.

<a id="rules"></a>
## 📏 قانون‌هایی که در همهٔ کارها رعایت می‌شود

- **منبع را واقعاً بخوان.** هر اسکیلی که به روش یا مستندی ارجاع می‌دهد، موقع کار آن را از منبع می‌گیرد و دنبال می‌کند. اگر در دسترس نباشد، صریح می‌گوید و ادعای انجامش را نمی‌کند.
- **هر صفحه و ویو:** چیدمان با UI/UX Pro Max، بازبینی UX و UI با Apple Design، در **سه دور** (بازبینی، رفع، بازبینی دوباره).
- **بازبینی کد و امنیت:** همیشه **سه دور**، هر دور با بازبین تازه، با روش Superpowers و چک‌لیست OWASP ASVS؛ هر یافته قبل از رفع با خود کد تأیید می‌شود.
- **بدون شواهد، «تمام شد» نه.** تست‌ها و بررسی‌ها واقعاً اجرا و نتیجه‌شان گزارش می‌شود.
- **متن‌ها از فایل ترجمه؛** کد و کامنت انگلیسی؛ `.env` بیرون از Git و Docker؛ کلید و رمز هرگز در چت.
- **طرح مرجع کاربر** با برند خود محصول بازسازی می‌شود؛ لوگو، تصویر و متن شرکت دیگر کپی نمی‌شود.

<a id="skills"></a>
## 📚 فهرست اسکیل‌ها | Skill catalog

هر اسکیل مستقل است و هر ۳۲ تا را HRZJanati نوشته است. روی نام هر اسکیل کلیک کنید تا راهنمای کامل باز شود.

### 🎯 محصول و طراحی

| اسکیل | کاربرد |
| --- | --- |
| [`startup-orchestrator`](https://github.com/hrzjanati/skills/blob/main/startup-orchestrator/SKILL.md) | اسکیل مادر: ساخت کامل محصول با یک درخواست؛ پرسش‌ها، یک تأیید، ساخت تا استقرار |
| [`startup-planning`](https://github.com/hrzjanati/skills/blob/main/startup-planning/SKILL.md) | مشخصات MVP، نقش‌ها، ماتریس دسترسی و برنامهٔ قابل اجرا |
| [`frontend-design`](https://github.com/hrzjanati/skills/blob/main/frontend-design/SKILL.md) | چیدمان با UI/UX Pro Max، بازبینی UX و UI با Apple Design در سه دور |
| [`web-development`](https://github.com/hrzjanati/skills/blob/main/web-development/SKILL.md) | رابط واکنش‌گرا و توسعه وب |
| [`mobile-app`](https://github.com/hrzjanati/skills/blob/main/mobile-app/SKILL.md) | PWA، اندروید، iOS یا Flutter روی API مستند، و انتشار در بازار، مایکت و استورها |
| [`localization-i18n`](https://github.com/hrzjanati/skills/blob/main/localization-i18n/SKILL.md) | ترجمه، RTL و ممنوعیت متن فارسی هاردکد |

### 🐍 بک‌اند و حساب کاربری

| اسکیل | کاربرد |
| --- | --- |
| [`python-development`](https://github.com/hrzjanati/skills/blob/main/python-development/SKILL.md) | استانداردهای پایتون، با روش Trail of Bits |
| [`django-architecture`](https://github.com/hrzjanati/skills/blob/main/django-architecture/SKILL.md) | معماری ماژولار و ساختار اپ‌ها |
| [`django-api`](https://github.com/hrzjanati/skills/blob/main/django-api/SKILL.md) | API، اعتبارسنجی و مجوزها |
| [`database-design`](https://github.com/hrzjanati/skills/blob/main/database-design/SKILL.md) | دیتابیس، تراکنش و مهاجرت |
| [`django-user-model`](https://github.com/hrzjanati/skills/blob/main/django-user-model/SKILL.md) | مدل اختصاصی User، UUID و هویت تأییدشده |
| [`django-accounts`](https://github.com/hrzjanati/skills/blob/main/django-accounts/SKILL.md) | حساب، پروفایل، دسترسی و نشست‌ها |
| [`django-otp-auth`](https://github.com/hrzjanati/skills/blob/main/django-otp-auth/SKILL.md) | ورود و ثبت‌نام OTP امن و یک‌بارمصرف |

### 🇮🇷 سرویس‌های ایرانی

| اسکیل | کاربرد |
| --- | --- |
| [`kavenegar-sms`](https://github.com/hrzjanati/skills/blob/main/kavenegar-sms/SKILL.md) | پیامک سیستمی و OTP کاوه‌نگار |
| [`sabanovin-sms`](https://github.com/hrzjanati/skills/blob/main/sabanovin-sms/SKILL.md) | پیامک مشتریان و وضعیت تحویل صبانوین |
| [`zibal-payment`](https://github.com/hrzjanati/skills/blob/main/zibal-payment/SKILL.md) | پرداخت، Callback و تأیید تراکنش زیبال |
| [`iran-business-compliance`](https://github.com/hrzjanati/skills/blob/main/iran-business-compliance/SKILL.md) | اینماد، درگاه واقعی و قوانین پیامک: صفحه‌های حقوقی، رسید، بازپرداخت، کد ملی، شبا و تاریخ شمسی |

### 🛡️ کیفیت و امنیت

| اسکیل | کاربرد |
| --- | --- |
| [`code-review`](https://github.com/hrzjanati/skills/blob/main/code-review/SKILL.md) | بازبینی کد در سه دور با روش Superpowers و چک‌لیست ریسک‌های وب و Django |
| [`secure-coding`](https://github.com/hrzjanati/skills/blob/main/secure-coding/SKILL.md) | کدنویسی امن و بازبینی امنیتی سه‌دوره با OWASP ASVS |
| [`penetration-testing`](https://github.com/hrzjanati/skills/blob/main/penetration-testing/SKILL.md) | ارزیابی امنیتی مجاز و غیرمخرب |
| [`python-testing`](https://github.com/hrzjanati/skills/blob/main/python-testing/SKILL.md) | تست واحد و یکپارچه بدون تماس پولی |
| [`webapp-testing`](https://github.com/hrzjanati/skills/blob/main/webapp-testing/SKILL.md) | تست مرورگر با روش Anthropic webapp-testing |
| [`systematic-debugging`](https://github.com/hrzjanati/skills/blob/main/systematic-debugging/SKILL.md) | عیب‌یابی مبتنی بر شواهد با روش Superpowers |
| [`performance-optimization`](https://github.com/hrzjanati/skills/blob/main/performance-optimization/SKILL.md) | بهینه‌سازی مبتنی بر اندازه‌گیری |
| [`seo-accessibility`](https://github.com/hrzjanati/skills/blob/main/seo-accessibility/SKILL.md) | سئو و دسترس‌پذیری |

### 🚀 زیرساخت و انتشار

| اسکیل | کاربرد |
| --- | --- |
| [`environment-secrets`](https://github.com/hrzjanati/skills/blob/main/environment-secrets/SKILL.md) | مدیریت امن .env و متغیرهای محیطی |
| [`docker-deployment`](https://github.com/hrzjanati/skills/blob/main/docker-deployment/SKILL.md) | ساخت Docker و بررسی سلامت کانتینر |
| [`github-ci-cd`](https://github.com/hrzjanati/skills/blob/main/github-ci-cd/SKILL.md) | خط لوله تست و انتشار |
| [`hamravesh-darkube`](https://github.com/hrzjanati/skills/blob/main/hamravesh-darkube/SKILL.md) | استقرار دارکوب، تنظیم ENV و سلامت |
| [`monitoring-logging`](https://github.com/hrzjanati/skills/blob/main/monitoring-logging/SKILL.md) | مانیتورینگ، لاگ و خطاها |

### 🧰 ابزارهای تخصصی

| اسکیل | کاربرد |
| --- | --- |
| [`skill-creator`](https://github.com/hrzjanati/skills/blob/main/skill-creator/SKILL.md) | ساخت و ارزیابی اسکیل، با مشخصات Agent Skills |
| [`reverse-engineering-fa`](https://github.com/hrzjanati/skills/blob/main/reverse-engineering-fa/SKILL.md) | مهندسی معکوس مجاز، مکمل REA |

```bash
npx hrzjanati-skills@latest install django-otp-auth --agent both --yes
```

بسته startup شامل اسکیل‌های توسعه و سرویس‌های ایرانی است. skill-creator و reverse-engineering-fa جداگانه یا با install all نصب می‌شوند.

<a id="upstream"></a>
## 🧩 پروژه‌های بالادستی و قدردانی | Upstream methods

اسکیل‌های این کیت روش این پروژه‌ها را **موقع کار از مخزن اصلی‌شان می‌گیرند** و دنبال می‌کنند؛ متن آن‌ها داخل این بسته کپی نشده و همراه آن نصب نمی‌شوند. هر پروژه مال سازندهٔ خودش است.

| پروژه | سازنده | مجوز | استفاده در |
| --- | --- | --- | --- |
| [Superpowers](https://github.com/obra/superpowers) | Jesse Vincent | MIT | `code-review`، `secure-coding`، `systematic-debugging`، `startup-orchestrator`، `startup-planning`، `skill-creator` |
| [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | nextlevelbuilder | MIT | `frontend-design` (چیدمان و سیستم طراحی) |
| [Apple Design Skill](https://github.com/dickwu/apple-design-skill) | dickwu | MIT | `frontend-design` (بازبینی UX و UI بر اساس HIG) |
| [Anthropic Skills](https://github.com/anthropics/skills) | Anthropic | طبق هر اسکیل | `frontend-design`، `webapp-testing`، `skill-creator` |
| [Trail of Bits Skills](https://github.com/trailofbits/skills) | Trail of Bits | CC BY-SA 4.0 | `python-development`، `secure-coding` |
| [OWASP ASVS 5.0](https://github.com/OWASP/ASVS) | OWASP | CC BY-SA 4.0 | `secure-coding`، `code-review` |
| [Agent Skills Specification](https://agentskills.io/specification) | agentskills.io | | `skill-creator` |
| [REA](https://github.com/morluto/rea) | morluto | MIT | `reverse-engineering-fa` |

مستندات رسمی سرویس‌ها هم منبع حقیقت‌اند و بر متن اسکیل اولویت دارند: هم‌روش (دارکوب)، کاوه‌نگار، صبانوین، زیبال، اینماد، شاپرک، و مستندات PWA، Android، Flutter، Apple، کافه‌بازار و مایکت.

<a id="iran"></a>
## 🇮🇷 سرویس‌های ایرانی | Iranian integrations

| سرویس | کاربرد | سایت رسمی |
| --- | --- | --- |
| 💬 کاوه‌نگار | OTP و پیامک سیستمی | [kavenegar.com](https://kavenegar.com) |
| 📱 صبانوین | پیامک مشتریان و یادآوری | [sabanovin.com](https://sabanovin.com) |
| 💳 زیبال | پرداخت اینترنتی | [zibal.ir](https://zibal.ir) |
| 🛡️ اینماد و شاپرک | نماد اعتماد و قواعد درگاه | [enamad.ir](https://enamad.ir) · [shaparak.ir](https://www.shaparak.ir) |
| ☁️ هم‌روش | Docker و استقرار دارکوب | [hamravesh.com](https://hamravesh.com) |
| 🛍️ کافه‌بازار و مایکت | انتشار اپ اندروید | [cafebazaar.ir](https://cafebazaar.ir) · [myket.ir](https://myket.ir) |

اتصال فنی، تنظیم محیط و تست ایزوله در اسکیل‌ها پوشش داده می‌شود. ثبت کسب‌وکار، اینماد، احراز هویت، دریافت کلید و عملیات واقعی کار خود کاربر است و اسکیل فقط راهش را آماده و قدم‌به‌قدم توضیح می‌دهد. کلیدها فقط در محیط امن محلی یا پنل اجرا قرار می‌گیرند.

<a id="cli"></a>
## ⌨️ دستورات CLI

| دستور | کاربرد |
| --- | --- |
| `npx hrzjanati-skills@latest setup` | نصب تعاملی |
| `npx hrzjanati-skills@latest list` | فهرست اسکیل‌ها |
| `npx hrzjanati-skills@latest install <name> --agent both --yes` | نصب مستقل |
| `npx hrzjanati-skills@latest update --agent both --yes` | به‌روزرسانی اسکیل‌های مدیریت‌شده |
| `npx hrzjanati-skills@latest uninstall <name> --agent both --yes` | حذف همراه پشتیبان |
| `npx hrzjanati-skills@latest doctor` | بررسی وضعیت نصب |

Claude Code: `~/.claude/skills` · Codex: `~/.agents/skills`. برای نصب پروژه‌ای، گزینه `--project` را اضافه کنید.

## 📦 دریافت و توسعه

برای ساخت ZIP مستقل هر اسکیل و بسته استارتاپ در کلون مخزن، دستور `python3 scripts/package-skills.py` را اجرا کنید.

برای نگهدارنده: `npm test`، `npm pack --dry-run` و سپس انتشار نسخه جدید با حساب مجاز. GitHub Actions پس از تنظیم Trusted Publishing قابل استفاده است.

## 🤝 مشارکت

[گزارش مشکل](https://github.com/hrzjanati/skills/issues) · [مخزن GitHub](https://github.com/hrzjanati/skills) · [پکیج npm](https://www.npmjs.com/package/hrzjanati-skills)

اطلاعات خصوصی، کلید واقعی و کد اختصاصی را منتشر نکنید. مهندسی معکوس و تست نفوذ صرفاً در محدوده مجاز.

<div align="center">

**Built by HRZJanati for developers. Designed for AI agents.**

</div>
