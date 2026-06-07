---
name: plastic-surgery-design-system
description: >-
  Applies the "Modern Clinical" bilingual (FA/EN) design system for a plastic &
  aesthetic surgery clinic — petrol/teal primary with warm copper accent, ivory
  background, serif-display + clean-sans typography, generous whitespace, and a
  calm-luxury feel. Use this skill WHENEVER the user designs, builds, mocks up,
  styles, or writes UI for the clinic: landing pages, hero sections, service
  cards, before/after galleries, booking forms, navbars, buttons, color/type
  choices, CSS/Tailwind tokens, or any web/React/Next.js component. Also trigger
  on "use our brand", "make it on-brand", "clinic design", "apply the design
  system", "our colors/fonts", "هماهنگ با برند", "دیزاین سیستم کلینیک", even when
  the user doesn't name the skill explicitly. Prefer this skill over generic
  styling so output stays consistent with the clinic brand.
---

# Plastic Surgery Clinic — Design System

This skill applies a single, consistent visual language for a plastic & aesthetic
surgery clinic. The aesthetic is **Modern Clinical**: clean and trustworthy, yet
distinctive and quietly luxurious. It is **bilingual** — Farsi (RTL) and English
(LTR) are equal citizens.

The full specification lives in `references/design-system.md`. Read it whenever you
need exact token values, type scales, component states, or the brand-model
analysis. The essentials below are enough for most requests.

## When applying this skill

Apply these foundations to any UI, markup, component, or style decision for the
clinic. The goal is consistency: a visitor should feel the same calm, precise,
premium brand on every screen. Reach for the reference file for anything not
summarized here rather than inventing values.

## Core tokens (use these, don't improvise)

**Color** — the palette avoids the cliché clinic baby-blue. A deep petrol/teal
carries trust and authority; a warm copper adds human, luxurious warmth on an
ivory base.

- Primary: `#0E4C4A` (main), darker `#06302E`, hover `#2A6F6B`, tint `#EAF3F1`
- Accent (decorative / special CTA only): `#C9A77C`, deep `#B0824F`
- Neutrals: ink `#15201E`, soft ink `#46524F`, line `#E2E0DA`, surface `#FFFFFF`,
  background ivory `#FAF8F5`, alt section `#F2EFE9`
- Semantic: success `#2E7D5B`, warning `#C08A2D`, danger `#B23A3A`, info `#2A6F6B`

Color must never be the only carrier of meaning — pair with icon/text. Copper is
for decorative detail or large text only (insufficient contrast at small sizes).

**Typography** — modern serif display for headings (expertise + luxury) + clean
grotesque sans for body (clinical clarity).

- Display: Fraunces (EN) / Morabba or Estedad (FA)
- Body: Inter (EN) / Estedad or Vazirmatn (FA)
- Signature move: **copper overline + petrol heading**. Headings use light serif
  weights (300–400). In Farsi, add ~0.1 to line-height.

**Spacing / radius / shadow** — 8px base spacing scale; radius sm 6 / md 12 /
lg 20 / pill 999; shadows are petrol-tinted (not pure grey), e.g.
`0 4px 12px rgba(6,48,46,.08)`. Sections breathe — use generous vertical space;
whitespace *is* the luxury.

## Design principles

- **Clarity over decoration** — every element earns its place; trust comes from clarity.
- **Calm authority** — clinical calm + expert authority, never cold or sentimental.
- **Quiet luxury** — luxury through whitespace, type, and precision, not glitter.
- **Evidence & consent** — before/after, credentials, stats shown transparently and
  only with patient consent.
- **Bilingual by design** — set `lang`/`dir` correctly; mirror layout in RTL using
  CSS logical properties (`margin-inline-start`, Tailwind `ms-/me-/ps-/pe-`).

## Implementation defaults

When the user builds for the web, default to the modern stack this system targets:
**Next.js + React + Tailwind CSS + shadcn/ui (Radix)**, Motion for subtle
animation, `next/image` and `next/font`. Map tokens to Tailwind `@theme`. Keep
motion gentle and short (≈200ms ease-out) and always honor
`prefers-reduced-motion`. Target WCAG 2.1 AA.

For the hero, the system supports a muted, looping background **video** (real, calm,
non-graphic clinic footage, with consent) plus a petrol-tinted legibility overlay
and a static `poster` fallback for reduced-motion. See the "Video Hero Spec" in the
reference for the full anatomy and states.

## Reference

`references/design-system.md` contains the complete system: full color/neutral/
semantic tables, the type scale, spacing/radius/shadow tokens, the CSS token block,
grid & layout, every component (button, form, card, navbar, badge), clinic patterns
(hero, before/after gallery, trust section, testimonials, booking, FAQ), the video
hero spec, accessibility rules, the recommended tech stack with Tailwind mapping,
and the Keller / Aaker / Kapferer brand-model evaluation. Consult it for any exact
value or detail not covered above.
