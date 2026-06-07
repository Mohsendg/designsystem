# Clinic Design System — Modern Clinical (FA/EN)

دیزاین سیستم دوزبانه برای سایت یک کلینیک **جراحی پلاستیک و زیبایی**. حس بصری: **Modern Clinical** — تمیز، اعتمادساز و در عین حال خاص و لوکسِ بی‌سروصدا.
A bilingual (Farsi RTL / English LTR) design system for a plastic & aesthetic surgery clinic website.

---

## محتویات / Contents

| فایل | توضیح |
|---|---|
| [`design-system.md`](./design-system.md) | سند کامل دیزاین سیستم — رنگ، تایپوگرافی، توکن‌ها، کامپوننت‌ها، الگوها، استک، و ارزیابی مدل‌های برند (Keller/Aaker/Kapferer). |
| [`tokens.css`](./tokens.css) | توکن‌های آماده به‌صورت CSS Custom Properties. |
| [`skill/`](./skill) | نسخهٔ Skill قابل نصب در Claude (شامل `SKILL.md`). |

## خلاصهٔ برند / Brand at a glance

- **Primary (پترول):** `#0E4C4A` · **Accent (مسی):** `#C9A77C` · **BG (ایوری):** `#FAF8F5`
- **Type:** Fraunces / Morabba (display) + Inter / Estedad (body)
- **Stack:** Next.js + React + Tailwind CSS + shadcn/ui · WCAG 2.1 AA

## استفاده / Usage

```bash
# توکن‌ها را وارد پروژه کن
import "./tokens.css";
```

برای جزئیات کامل، [`design-system.md`](./design-system.md) را ببین.

## لینک خام / Raw link

پس از push، می‌توانی فایل‌ها را مستقیم با لینک خام فراخوانی کنی:
```
https://raw.githubusercontent.com/<USERNAME>/clinic-design-system/main/design-system.md
```

## License

MIT — see [`LICENSE`](./LICENSE).
