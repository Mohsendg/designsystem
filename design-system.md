# Design System — Plastic Surgery Clinic
## دیزاین سیستم — کلینیک جراحی پلاستیک

> **Direction / جهت بصری:** Modern Clinical — تمیز، اعتمادساز، حرفه‌ای و در عین حال خاص و امروزی.
> **Languages / زبان‌ها:** Bilingual FA + EN (RTL / LTR) · دوزبانه فارسی و انگلیسی
> **Version:** 1.0

---

## فهرست / Contents
0. فلسفه طراحی / Design Principles
1. رنگ / Color
2. تایپوگرافی / Typography
3. فاصله، شعاع، سایه / Spacing, Radius, Shadow
4. گرید و لایوت / Grid & Layout
5. توکن‌های CSS / Design Tokens
6. کامپوننت‌ها / Components
7. الگوهای کلیدی کلینیک / Key Clinic Patterns
8. حالت‌ها و حرکت / States & Motion
9. دسترسی‌پذیری / Accessibility
10. **ارزیابی با مدل‌های برند (Keller · Aaker · Kapferer)**

---

## 0 · فلسفه طراحی / Design Principles

| اصل / Principle | فارسی | English |
|---|---|---|
| **Clarity over decoration** | اعتماد بیمار از وضوح می‌آید نه شلوغی. هر عنصر باید دلیل داشته باشد. | Trust comes from clarity, not ornament. |
| **Calm authority** | آرامش کلینیکی + اقتدار تخصصی؛ نه سرد، نه احساساتی. | Clinical calm paired with expert authority. |
| **Quiet luxury** | لوکس از طریق فضای خالی، تایپوگرافی و دقت — نه طلایی پرزرق‌وبرق. | Luxury through whitespace, type and precision. |
| **Evidence & consent** | عکس قبل/بعد، مدارک و گواهی‌ها همیشه با شفافیت و رضایت. | Before/after and credentials shown with consent. |
| **Bilingual by design** | فارسی و انگلیسی از روز اول هم‌ارز (RTL/LTR). | FA and EN are first-class from day one. |

---

## 1 · رنگ / Color

پالت روی یک «پترول/سبزآبی عمیق» به‌عنوان رنگ اصلی بنا شده — حس پزشکی و اعتماد می‌دهد بدون افتادن به آبی کلیشه‌ای کلینیک‌ها. یک «مسی/شنی گرم» نقش لوکس و انسانی را بازی می‌کند.

### 1.1 رنگ‌های برند / Brand

| Token | HEX | کاربرد / Usage |
|---|---|---|
| `--color-primary-900` | `#06302E` | متن پررنگ، فوتر |
| `--color-primary-700` | `#0E4C4A` | **رنگ اصلی** — دکمه، لینک، سرتیتر |
| `--color-primary-500` | `#2A6F6B` | hover، آیکون |
| `--color-primary-200` | `#A9C9C5` | بک‌گراند ملایم، بوردر |
| `--color-primary-50`  | `#EAF3F1` | سطح تینت‌دار |
| `--color-accent-600`  | `#B0824F` | مسی عمیق — تأکید، خط زیر |
| `--color-accent-400`  | `#C9A77C` | **اکسنت لوکس** — جزئیات |
| `--color-accent-100`  | `#F1E6D7` | بک‌گراند بَج گرم |

### 1.2 خنثی‌ها / Neutrals

| Token | HEX | کاربرد |
|---|---|---|
| `--color-ink`      | `#15201E` | متن اصلی |
| `--color-ink-soft` | `#46524F` | متن ثانویه |
| `--color-line`     | `#E2E0DA` | خطوط و بوردر |
| `--color-surface`  | `#FFFFFF` | کارت و سطوح |
| `--color-bg`       | `#FAF8F5` | **پس‌زمینه ایوری** |
| `--color-bg-alt`   | `#F2EFE9` | سکشن متناوب |

### 1.3 معنایی / Semantic

| Token | HEX | معنی |
|---|---|---|
| `--color-success` | `#2E7D5B` | نوبت ثبت شد |
| `--color-warning` | `#C08A2D` | هشدار ملایم |
| `--color-danger`  | `#B23A3A` | خطا / لغو |
| `--color-info`    | `#2A6F6B` | اطلاع‌رسانی |

### 1.4 دسترسی‌پذیری رنگ / Color a11y
- متن `--color-ink` روی `--color-bg` ≈ کنتراست **15:1** (AAA).
- دکمه primary: متن سفید روی `--color-primary-700` ≈ **7.4:1** (AAA).
- اکسنت مسی فقط برای جزئیات تزئینی یا متن بزرگ — برای متن کوچک کنتراست کافی ندارد.
- هرگز فقط با رنگ پیام نده؛ همیشه آیکون/متن همراه باشد.

---

## 2 · تایپوگرافی / Typography

استراتژی: **سریف نمایشی مدرن** برای سرتیتر (حس لوکس و تخصص) + **سَنس گروتسک تمیز** برای متن (حس کلینیکال). برای فارسی، معادل‌های امروزی و خوانا.

### 2.1 فونت‌ها / Families

| نقش / Role | English | فارسی |
|---|---|---|
| Display / نمایشی | **Fraunces** (یا Canela) | **مُربّع** (Morabba) یا **استعداد** |
| Body / متن | **Inter** (یا Manrope) | **استعداد** (Estedad) یا **وزیرمتن** |
| Mono / عددی | **IBM Plex Mono** | از همان بدنه |

> RTL: برای فارسی `direction: rtl` و خصوصیات منطقی CSS فعال شود. اعداد قیمت/تلفن یکدست بمانند (فارسی یا لاتین — یکی را در کل سایت ثابت نگه‌دار).

### 2.2 مقیاس تایپ / Scale (1.250 — Major Third)

| Token | Size | Line-height | وزن | کاربرد |
|---|---|---|---|---|
| `--text-display` | 56 / 3.5rem | 1.05 | 300–400 | Hero |
| `--text-h1` | 40 / 2.5rem | 1.15 | 400 | عنوان صفحه |
| `--text-h2` | 31 / 1.95rem | 1.2 | 500 | عنوان سکشن |
| `--text-h3` | 25 / 1.56rem | 1.3 | 500 | زیرعنوان |
| `--text-lead` | 20 / 1.25rem | 1.6 | 400 | پاراگراف معرفی |
| `--text-body` | 17 / 1.06rem | 1.7 | 400 | متن اصلی |
| `--text-small` | 14 / 0.875rem | 1.5 | 400 | کپشن |
| `--text-overline` | 12.5 / 0.78rem | 1.4 | 600 | برچسب بالای تیتر (tracking +۸٪) |

### 2.3 قواعد / Rules
- طول خط: ۶۰–۷۵ کاراکتر (EN).
- سرتیترها با سریف نمایشیِ سبک (`300/400`) → حس لوکس.
- **Overline مسی + سرتیتر پترول = امضای بصری برند.**
- در فارسی line-height را ~۰.۱ بیشتر بگیر (کشیدگی حروف).

---

## 3 · فاصله، شعاع، سایه / Spacing, Radius, Shadow

### 3.1 فاصله / Spacing (پایه ۸px)

| Token | px | Token | px |
|---|---|---|---|
| `--space-1` | 4 | `--space-6` | 32 |
| `--space-2` | 8 | `--space-8` | 48 |
| `--space-3` | 12 | `--space-10` | 64 |
| `--space-4` | 16 | `--space-12` | 96 |
| `--space-5` | 24 | `--space-16` | 128 |

> سکشن‌ها فاصله عمودی سخاوتمند بگیرند (`--space-12`–`--space-16`) — فضای خالی، خودِ لوکس کلینیکال است.

### 3.2 شعاع / Radius

| Token | px | کاربرد |
|---|---|---|
| `--radius-sm` | 6 | بَج، ورودی |
| `--radius-md` | 12 | کارت، دکمه |
| `--radius-lg` | 20 | کارت بزرگ، مودال |
| `--radius-pill` | 999 | دکمه pill، چیپ |

### 3.3 سایه / Elevation (تینت پترول، نه خاکستری خالص)

| Token | مقدار |
|---|---|
| `--shadow-xs` | `0 1px 2px rgba(6,48,46,.06)` |
| `--shadow-sm` | `0 4px 12px rgba(6,48,46,.08)` |
| `--shadow-md` | `0 12px 32px rgba(6,48,46,.10)` |
| `--shadow-lg` | `0 24px 60px rgba(6,48,46,.14)` |

---

## 4 · گرید و لایوت / Grid & Layout

| پارامتر | مقدار |
|---|---|
| Max width محتوا | `1200px` |
| ستون‌ها (دسکتاپ) | 12 |
| Gutter | `--space-5` (24px) |
| حاشیه موبایل | `--space-4` (16px) |
| Breakpoints | `sm 480 · md 768 · lg 1024 · xl 1280` |

- در RTL لایوت آینه‌ای شود؛ از خصوصیات منطقی استفاده کن (`margin-inline-start` به‌جای `margin-left`).
- ریتم عمودی بر پایه ۸px؛ سرتیترها به گرید قفل شوند.

---

## 5 · توکن‌های CSS / Design Tokens

```css
:root {
  /* Brand */
  --color-primary-900:#06302E; --color-primary-700:#0E4C4A;
  --color-primary-500:#2A6F6B; --color-primary-200:#A9C9C5; --color-primary-50:#EAF3F1;
  --color-accent-600:#B0824F; --color-accent-400:#C9A77C; --color-accent-100:#F1E6D7;
  /* Neutral */
  --color-ink:#15201E; --color-ink-soft:#46524F; --color-line:#E2E0DA;
  --color-surface:#FFFFFF; --color-bg:#FAF8F5; --color-bg-alt:#F2EFE9;
  /* Semantic */
  --color-success:#2E7D5B; --color-warning:#C08A2D; --color-danger:#B23A3A; --color-info:#2A6F6B;
  /* Radius */
  --radius-sm:6px; --radius-md:12px; --radius-lg:20px; --radius-pill:999px;
  /* Spacing */
  --space-1:4px; --space-2:8px; --space-3:12px; --space-4:16px; --space-5:24px;
  --space-6:32px; --space-8:48px; --space-10:64px; --space-12:96px; --space-16:128px;
  /* Shadow */
  --shadow-xs:0 1px 2px rgba(6,48,46,.06);
  --shadow-sm:0 4px 12px rgba(6,48,46,.08);
  --shadow-md:0 12px 32px rgba(6,48,46,.10);
  --shadow-lg:0 24px 60px rgba(6,48,46,.14);
  /* Type */
  --font-display:"Fraunces","Morabba",serif;
  --font-body:"Inter","Estedad",system-ui,sans-serif;
}
[dir="rtl"]{
  --font-display:"Morabba","Fraunces",serif;
  --font-body:"Estedad","Inter",sans-serif;
}
```

---

## 6 · کامپوننت‌ها / Components

### 6.1 دکمه / Button
**Variants:** `primary` · `secondary` (بوردری پترول) · `ghost` · `accent` (مسی، فقط CTA ویژه)
**Sizes:** `sm 36` · `md 44` · `lg 52`
**States:** default → hover → focus-visible → active → disabled → loading

```html
<button class="btn btn-primary btn-lg">رزرو نوبت مشاوره</button>
<button class="btn btn-secondary btn-md">مشاهده نمونه‌کارها</button>
<a class="btn btn-ghost btn-md">تماس با کلینیک</a>
```
قواعد: دکمه primary پس‌زمینه `--color-primary-700` + متن سفید. حالت focus حلقه `2px` مسی `--color-accent-400` با فاصله. ارتفاع لمسی حداقل ۴۴px.

### 6.2 فرم / Input & Form
**States:** default · focus (بوردر پترول) · filled · error (`--color-danger`) · disabled

```html
<div class="field">
  <label class="field-label" for="name">نام و نام خانوادگی</label>
  <input id="name" class="input" type="text" placeholder="نام شما">
  <span class="field-hint">اطلاعات شما محرمانه است</span>
</div>
```
هر ورودی label صریح دارد (نه فقط placeholder). پیام خطا متن + آیکون، نه فقط رنگ.

### 6.3 کارت / Card
`--radius-md`، `--shadow-sm`، بوردر `--color-line`. در hover یک پله بالا: `--shadow-md` + ترنزیشن `200ms ease-out`. برای کارت خدمت: آیکون خطی پترول + عنوان h3 + توضیح کوتاه + لینک «بیشتر بدانید →».

### 6.4 ناوبری / Navbar
Sticky با `backdrop-filter: blur(12px)` روی `--color-bg` نیمه‌شفاف. لوگو + لینک‌ها + سوییچ زبان FA/EN + دکمه CTA «رزرو نوبت» (accent یا primary). موبایل: منوی همبرگری تمام‌صفحه.

### 6.5 بَج و چیپ / Badge & Chip
`--radius-pill`. بَج اعتماد (بورد، سال تجربه، تعداد عمل) با بک‌گراند `--color-primary-50` و متن `--color-primary-700`.

---

## 7 · الگوهای کلیدی کلینیک / Key Clinic Patterns

| الگو / Pattern | توضیح |
|---|---|
| **Hero با CTA دوگانه** | تیتر نمایشی + زیرتیتر اعتمادساز + دو دکمه: «رزرو مشاوره» (primary) و «دیدن نمونه‌ها» (secondary). تصویر/ویدئوی آرام پزشک. |
| **گالری قبل/بعد** | اسلایدر مقایسه‌ای با دستگیره، برچسب رضایت‌نامه، فیلتر بر اساس نوع عمل. هشدار: فقط با رضایت کتبی بیمار. |
| **کارت خدمات** | شبکه کارت برای هر خدمت (بینی، صورت، بدن…) با آیکون خطی و توضیح کوتاه. |
| **بخش اعتماد** | بوردها، گواهی‌نامه‌ها، آمار (تعداد عمل، سال تجربه)، عضویت انجمن‌ها. |
| **نظرات بیماران** | کارت testimonial با عکس/نام اختیاری و ستاره. صداقت بر زرق‌وبرق مقدم است. |
| **رزرو نوبت** | فرم چندمرحله‌ای ساده + تأیید با پیام success. CTA همیشه در دسترس (sticky). |
| **FAQ** | آکاردئون با عناوین پررنگ پترول؛ پاسخ‌های شفاف درباره ریسک، نقاهت و هزینه. |

### 7.1 مشخصات Hero ویدئویی / Video Hero Spec

> برای استفاده از کلیپ کوتاهِ واقعیِ جراحی به‌صورت لوپ پس‌زمینه. این یک *مشخصات طراحی* است، نه پیاده‌سازی.

**آناتومی / Anatomy**
- لایهٔ مدیا (تمام‌عرض): ویدئوی لوپ + لایهٔ اوورلی.
- لایهٔ محتوا (روی مدیا): Overline → تیتر نمایشی → Lead → دو CTA.

**رفتار مدیا / Media behavior**
| ویژگی | مقدار |
|---|---|
| طول لوپ | ۸–۱۲ ثانیه، seamless (کراس‌فید ابتدا/انتها) |
| صدا | بی‌صدا (muted) |
| پخش | autoplay · loop · playsInline |
| Poster | فریم استاتیک برای لود اولیه و LCP |
| فالبک حرکت | با `prefers-reduced-motion` فقط Poster نمایش داده شود |
| فرمت | WebM (اصلی) + MP4 (فالبک)، هدف < ۲–۳MB |
| محتوا | پلان آرام و غیرگرافیکی + رضایت کتبی بیمار |

**اوورلی خوانایی / Legibility overlay**
- تینت پترول نیمه‌شفاف: `background: rgba(6,48,46,.45)` یا گرادیان از پایین.
- متن روی اوورلی: `--color-surface` (سفید)؛ کنتراست ≥ ۴.۵:۱ تضمین شود.

**توکن‌های محتوا / Content tokens**
| عنصر | توکن |
|---|---|
| Overline | `--text-overline` · `--color-accent-400` |
| تیتر | `--text-display` · `--font-display` · `--color-surface` |
| Lead | `--text-lead` · `--color-surface` |
| CTA اصلی | دکمه `primary` |
| CTA ثانویه | دکمه `secondary` (بوردری روشن روی ویدئو) |

**حالت‌ها / States**
- بدون JS یا قبل از لود ویدئو → Poster دیده شود (بدون پرش لایوت).
- موبایل → ارتفاع `min-height: 90svh`، تیتر یک پله کوچک‌تر، CTAها تمام‌عرض.
- دوزبانه → چیدمان در RTL آینه‌ای؛ متن و CTA راست‌چین.

---

## 8 · حالت‌ها و حرکت / States & Motion

- **Transition پایه:** `200ms cubic-bezier(0,0,0.2,1)` برای رنگ/سایه/جابه‌جایی.
- **Hover:** بالا آمدن ملایم کارت (`translateY(-2px)`) + ارتقای سایه.
- **Focus-visible:** حلقه مسی `2px` با `outline-offset: 2px` روی همه عناصر تعاملی.
- **حرکت محتاطانه:** ترانزیشن‌های نرم و کوتاه؛ بدون انیمیشن پرتحرک — حس کلینیکال آرام.
- **`prefers-reduced-motion`:** همه انیمیشن‌ها تا حد ۰.۰۱ms کوتاه شوند.

---

## 9 · دسترسی‌پذیری / Accessibility (WCAG 2.1 AA)

- کنتراست متن عادی ≥ ۴.۵:۱، متن بزرگ ≥ ۳:۱.
- همه تعامل‌ها با کیبورد؛ ترتیب Tab منطقی؛ focus ring واضح.
- آیکون‌های تنها `aria-label` دارند؛ تصاویر `alt`؛ فرم‌ها `label`.
- زبان صفحه `lang` و جهت `dir` درست ست شود (FA=rtl، EN=ltr).
- رنگ هرگز تنها حامل معنا نباشد.
- گالری قبل/بعد: متن جایگزین و برچسب رضایت‌نامه داشته باشد.

---

## 10 · ارزیابی با مدل‌های برند / Brand-Model Evaluation
### Keller · Aaker · Kapferer — کدام برای جراح پلاستیک بهتر است؟

سه مدل، سه نگاه متفاوت‌اند. این دیزاین سیستم را با هر سه می‌سنجیم و در پایان توصیه می‌کنیم.

### 10.1 Keller — هرم ارزش ویژه برند (CBBE)
مدل کِلِر برند را از دید **ذهن مشتری** و در چهار طبقه می‌سازد: هویت (Salience) → معنا (Performance + Imagery) → پاسخ (Judgments + Feelings) → رابطه (Resonance).

| طبقه | تجلی در این دیزاین سیستم |
|---|---|
| **Salience / شناخت** | لوگو، امضای بصری (overline مسی + تیتر پترول)، یکدستی در FA/EN باعث به‌خاطرسپاری می‌شود. |
| **Performance / عملکرد** | کارت خدمات، گالری قبل/بعد، فرم رزرو روان → کیفیت واقعی خدمت را نشان می‌دهد. |
| **Imagery / تصویر** | پالت پترول+مسی، فضای خالی لوکس، تایپ سریف → شخصیت «اقتدار آرام و گران‌قیمت». |
| **Judgments / قضاوت** | بخش اعتماد (بورد، آمار، گواهی) به اعتبار و کیفیت پاسخ می‌دهد. |
| **Feelings / احساس** | لحن آرام، رنگ‌های ملایم، شفافیت دربارهٔ ریسک → امنیت و اطمینان. |
| **Resonance / وفاداری** | نظرات بیماران، CTA پیگیری، تجربهٔ یکدست → رابطهٔ بلندمدت و ارجاع. |

**ارزیابی:** این مدل مستقیم‌ترین نقشه برای **یک سایت** است، چون با سفر تجربهٔ کاربر هم‌راستاست. ✅ بهترین تطبیق عملی.

### 10.2 Aaker — هویت و ارزش ویژهٔ برند
آکر برند را در چهار بُعد می‌بیند: برند به‌مثابه **محصول، سازمان، شخص، نماد**؛ به‌علاوهٔ پنج دارایی ارزش ویژه (آگاهی، وفاداری، کیفیت ادراک‌شده، تداعی‌ها، دارایی‌های اختصاصی).

| بُعد | تجلی |
|---|---|
| **Product** | خدمات جراحی (بینی، صورت، بدن) و نحوهٔ نمایش‌شان. |
| **Organization** | کلینیک: ایمنی، استانداردها، گواهی‌ها → اعتماد سازمانی. |
| **Person** | شخصیت برند: «متخصص آرام، دقیق، گران‌قیمت» — لحن و تایپ این را می‌سازد. |
| **Symbol** | امضای بصری مسی/پترول، لوگو، گالری → نمادهای به‌یادماندنی. |

**ارزیابی:** آکر برای **استراتژی و جایگاه‌یابی** عالی است (مخصوصاً بُعد «شخص» که برای یک جراحِ شخص‌محور کلیدی است)، ولی بیشتر سطح استراتژیک است تا راهنمای مستقیم UI. ✅ مکمل قوی برای تعریف شخصیت برند.

### 10.3 Kapferer — منشور هویت برند
کَپفِرِر شش وجه دارد: **Physique (فیزیک)، Personality (شخصیت)، Culture (فرهنگ)، Relationship (رابطه)، Reflection (بازتاب مخاطب)، Self-image (خودانگارهٔ مشتری)**.

| وجه | تجلی |
|---|---|
| **Physique** | پالت پترول+مسی، تایپ سریف، فضای خالی، گالری. |
| **Personality** | اقتدار آرام، دقیق، لوکسِ بی‌سروصدا. |
| **Culture** | ایمنی، شواهد علمی، احترام به رضایت بیمار. |
| **Relationship** | همراهی محترمانه و مطمئن پزشک–بیمار. |
| **Reflection** | تصویر مخاطب: فردی که به کیفیت و ظرافت اهمیت می‌دهد. |
| **Self-image** | حس بیمار: «من بهترین و امن‌ترین انتخاب را کردم». |

**ارزیابی:** قوی‌ترین مدل برای **حوزهٔ احساسی و خودانگاره** — که در جراحی زیبایی (تصمیمی عمیقاً شخصی و هویتی) بسیار مهم است. کمی انتزاعی‌تر برای پیاده‌سازی مستقیم. ✅ بهترین برای عمق هویتی و ظرافت احساسی.

### 10.4 جمع‌بندی و توصیه / Verdict

| مدل | تمرکز | برای این پروژه |
|---|---|---|
| **Keller (CBBE)** | تجربهٔ ذهنی مشتری، گام‌به‌گام | ⭐ **بهترین برای ساخت و سنجش سایت** |
| **Aaker** | استراتژی و جایگاه‌یابی، بُعد «شخص» | مکمل برای تعریف شخصیت برند جراح |
| **Kapferer** | عمق هویتی و خودانگاره | مکمل برای لایهٔ احساسی/ظرافت |

**توصیه:** برای **ساخت و ارزیابی این دیزاین سیستم/سایت**، مدل **Keller (CBBE)** بهترین گزینه است — چون مستقیماً با سفر کاربر و عناصر صفحه نگاشت می‌شود و به وفاداری/ارجاع ختم می‌شود.

برای **پایهٔ استراتژیک**، **Aaker** را به‌کار بگیر تا «شخصیت و جایگاه» جراح را پیش از طراحی تثبیت کنی؛ و **Kapferer** را برای **تنظیم دقیق لحن و خودانگارهٔ بیمار** (که در جراحی زیبایی تعیین‌کننده است).

> ترکیب پیشنهادی عملی: **Aaker برای تعریف هویت → Kapferer برای پالایش احساس → Keller برای پیاده‌سازی و سنجش.**

---

## 11 · استک پیشنهادی / Recommended Tech Stack
### مقایسه با وب مدرن امروز (۲۰۲۶)

این دیزاین سیستم framework-agnostic است؛ اما برای یک سایت «مدرن روز» استک زیر توصیه می‌شود:

| لایه / Layer | انتخاب | چرا |
|---|---|---|
| **Framework** | **Next.js 16.2** روی **React 19.2** | App Router + React Server Components، SEO عالی برای کلینیک، Turbopack سریع، React Compiler پایدار (memoization خودکار). |
| **Styling** | **Tailwind CSS** | توکن‌های این سند مستقیم به `@theme` نگاشت می‌شوند؛ سرعت و یکدستی. |
| **Components** | **shadcn/ui + Radix UI** | کامپوننت‌های در دسترس (a11y) و قابل تم‌دهی: مودال رزرو، آکاردئون FAQ، اسلایدر قبل/بعد. |
| **Motion** | **Motion** (Framer Motion) یا **View Transitions** داخلی React | حرکت آرام و کلینیکال، با احترام به `prefers-reduced-motion`. |
| **Images** | **next/image** | بهینه‌سازی گالری قبل/بعد، lazy-load، WebP/AVIF. |
| **Fonts** | **next/font** | لود بهینهٔ فونت فارسی (Estedad/Morabba) و لاتین (Inter/Fraunces) بدون CLS. |
| **Forms** | **React Hook Form + Zod** | فرم رزرو نوبت با اعتبارسنجی و پیام خطای استاندارد. |
| **Deploy** | **Vercel** | سازگاری کامل با Next.js، CDN جهانی. |

### 11.1 نگاشت توکن به Tailwind v4 (`@theme`)
```css
@theme {
  --color-primary: #0E4C4A;
  --color-primary-strong: #06302E;
  --color-accent: #C9A77C;
  --color-bg: #FAF8F5;
  --color-ink: #15201E;
  --radius-md: 12px;
  --font-display: "Fraunces", "Morabba", serif;
  --font-body: "Inter", "Estedad", sans-serif;
}
```

### 11.2 پشتیبانی دوزبانه در Next.js
- مسیر `app/[locale]/...` با `next-intl` یا i18n داخلی.
- `<html lang dir>` بر اساس locale ست شود (FA → `rtl`، EN → `ltr`).
- در CSS از خصوصیات منطقی استفاده کن (`ps-`, `pe-`, `ms-`, `me-` در Tailwind) تا لایوت در RTL خودکار آینه شود.
- فونت‌ها با `next/font/local` برای فارسی و `next/font/google` برای لاتین.

### 11.3 چه چیزی این را «مدرن روز» می‌کند
- **Server Components** → بارگذاری سریع و SEO قوی (حیاتی برای جذب بیمار از گوگل).
- **Core Web Vitals**: تصاویر بهینه + فونت بدون CLS + انیمیشن سبک.
- **دسترسی‌پذیری AA** از پایه (Radix).
- **توکن‌محور** → تغییر برند در یک نقطه، اعمال در کل سایت.

---

*Plastic Surgery Clinic — Design System v1.0 · Modern Clinical · FA/EN*
