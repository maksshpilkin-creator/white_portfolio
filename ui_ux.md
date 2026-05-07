# devbymax — UI/UX Quick Reference

## Design Tokens (white theme)
| Token | Value |
|-------|-------|
| --bg | #F0F0EE |
| --surface | #FFFFFF |
| --surface-2 | #F7F7F5 |
| --accent | #1A1A1A |
| --accent-hover | #333333 |
| --text | #1A1A1A |
| --muted | #888888 |
| --border | rgba(0,0,0,0.08) |
| --border-hover | rgba(0,0,0,0.15) |
| --border-accent | rgba(0,0,0,0.20) |
| --radius-card | 16px |
| --radius-btn | 12px |

## Typography
| Role | Font | Weight | Size (desktop) |
|------|------|--------|---------------|
| H1 | Syne | 700 | 64–72px |
| H2 | Syne | 700 | 48px |
| H3 | Syne | 600 | 28px |
| Body | Inter | 400 | 16px |
| Small | Inter | 500 | 14px |
| Label | Inter | 600 | 11px uppercase |

## Spacing (8px grid)
8 / 16 / 24 / 32 / 48 / 64 / 80 / 100px

Section vertical padding: 100px desktop, 60px mobile
Container: max-width 1200px, padding 0 24px

## Components

### Button primary
bg: #1A1A1A | color: #FFFFFF | weight: 600 | radius: 12px | padding: 16px 32px
hover: bg #333333, transform scale(1.02), transition 0.2s ease

### Button secondary (ghost)
bg: transparent | border: 1px solid rgba(0,0,0,0.15) | color: #1A1A1A
hover: border rgba(0,0,0,0.30), bg rgba(0,0,0,0.03)

### Card
bg: #FFFFFF | border: 1px solid rgba(0,0,0,0.08) | radius: 16px | padding: 32px
hover: border rgba(0,0,0,0.15), translateY(-4px), box-shadow: 0 8px 24px rgba(0,0,0,0.06)
transition: all 0.3s ease

### Badge / Tag
bg: #F0F0EE | color: #1A1A1A | border: 1px solid rgba(0,0,0,0.12) | radius: 100px | padding: 4px 12px
font: Inter 600 11px uppercase tracking 0.08em

### Section label (above H2)
color: #1A1A1A | font: Inter 600 11px | uppercase | letter-spacing: 0.12em

## Sections

### Header
height: 72px | position: sticky | top: 0 | z-index: 100
default bg: rgba(240,240,238,0.85) with backdrop-filter blur(12px)
scrolled bg: rgba(240,240,238,0.85) | backdrop-filter: blur(12px) | border-bottom: 1px solid rgba(0,0,0,0.06)
Logo: "devbymax" — Syne 700 18px #1A1A1A
Nav links: Inter 500 15px #888888, hover #1A1A1A
CTA button in header: "Напишите в TG →" — primary style, smaller (pad 10px 20px)
Mobile: hamburger menu, nav collapses to full-screen overlay (bg #FFFFFF)

### Hero
layout: 2-col grid (1fr 1fr), gap 64px, align center
min-height: 100vh | padding-top: header offset
background: #F0F0EE with subtle radial gradient top-left rgba(0,0,0,0.02)

Left column:
- Section label above H1: "ВЕБ-РАЗРАБОТКА ДЛЯ БИЗНЕСА" — #1A1A1A, 11px caps
- H1: 64px Syne 700, line-height 1.1, color #1A1A1A
  "приводят клиентов" — color #1A1A1A (visually highlighted via underline / weight)
- Body: 18px Inter 400 #888888, max-width 480px
- CTA row: primary button + ghost button, gap 16px
- Trust line: 5 stars + text, Inter 14px #888888

Right column:
- CSS browser mockup: radius 12px, border 1px rgba(0,0,0,0.08)
  bg #FFFFFF, light chrome bar, inner content area with subtle grid lines
- Floating notification badge: position absolute, bg #FFFFFF, border 1px rgba(0,0,0,0.12), radius 12px
  "15 заявок за первый месяц 🔥"

Mobile (≤768px): single column, hero image below text, reduced font sizes

### Social Proof (Marquee)
height: 64px | bg: #FFFFFF | border-top/bottom: 1px solid rgba(0,0,0,0.06)
infinite horizontal scroll, speed: 40s linear
items: "15+ проектов ★" "кафе, салоны, магазины ★" "от 5 до 7 дней ★" "PageSpeed 90+ ★" "Telegram поддержка ★"
separator: ★ #1A1A1A
font: Inter 500 14px #888888

### Problems
section label: "ПОЧЕМУ БЕЗ САЙТА — ПЛОХО"
H2: "Ваш бизнес теряет клиентов без сайта"
3-card grid, gap 24px
Each card: icon top (emoji 32px), h3 20px #1A1A1A, body 15px #888888
Resolution line below grid: centered, #1A1A1A text, Inter 500 17px
Mobile: single column stack

### Services
section label: "УСЛУГИ"
H2: "Что я делаю"
Subtext below H2: Inter 400 17px #888888
2×2 grid (4 cards), gap 24px
Each card: emoji 40px top | h3 Syne 600 20px #1A1A1A | body Inter 400 15px #888888
Mobile: single column

### Cases
section label: "КЕЙС ПРОЕКТ"
H2: "Результаты, а не просто картинки"
2 cards stacked, each full width, internal layout 2-col (image left + content right)
Tags: inline badge row above title (ВИЗИТКА / ЛЕНДИНГ, category, КЛИЕНТ)
Case title: Syne 700 24px #1A1A1A
Проблема / Решение: labeled blocks, Inter 400 15px
Metrics row: 3 stat items (label + big number + unit), numbers #1A1A1A
Testimonial quote: italic 15px #888888, attribution #1A1A1A weight 600
CTA link: "Смотреть сайт →" underline, #1A1A1A
Mobile: stack image above content

### Process
section label: "ПРОЦЕСС"
H2: "Как мы будем работать"
Sub: "От первого сообщения до готового сайта — всего 5 шагов"
Zigzag layout: odd steps left-aligned, even steps right-aligned
Each step: black circle with white number (40px) + content card beside it
Day badge: pill tag, bg #F0F0EE, border 1px rgba(0,0,0,0.12), text #1A1A1A
Step title: Syne 600 20px #1A1A1A
Step body: Inter 400 15px #888888
Connecting line: 1px dashed rgba(0,0,0,0.15), vertical
Mobile: single column left-aligned

### Pricing
section label: "ЦЕНЫ"
H2: "Прозрачные цены без сюрпризов"
Sub: "Выберите подходящий пакет — чем больше нам сайт — тем лучше результат"
3-col grid, gap 24px
Middle card (Бизнес): border rgba(0,0,0,0.20), slight scale(1.02), "Популярный" badge above
Card structure: name Syne 700 20px | price Syne 700 36px #1A1A1A | feature list | CTA button
Feature items: checkmark ✓ + Inter 400 15px
Checkmark color: #1A1A1A
Mobile: single column, middle card first

### FAQ
section label: "FAQ"
H2: optional or none
Accordion list, full width, max-width 720px centered
Item: question row (Inter 600 17px #1A1A1A + + icon) | answer panel (Inter 400 15px #888888, 16px line-height)
border-bottom: 1px solid rgba(0,0,0,0.08) on each item
open state: + rotates to ×, answer slides down (max-height transition 0.35s ease)

### Final CTA
centered block, padding 120px 0
subtle radial wash behind: rgba(0,0,0,0.04)
H2: Syne 700 56px, max-width 640px, color #1A1A1A
Sub: Inter 400 18px #888888
Button: primary large (pad 20px 48px), Telegram icon inline
Mobile: reduced font, button full-width

### Footer
bg: #F7F7F5 | border-top: 1px solid rgba(0,0,0,0.06)
2-col: left = logo + tagline | right = nav links
Bottom row: copyright + "Все права защищены"
Font: Inter 400 14px #888888

## Animation Timings
| Type | Duration | Easing |
|------|----------|--------|
| Micro (hover) | 0.2s | ease |
| Card hover | 0.3s | ease |
| Scroll reveal | 0.6s | ease-out |
| Counter | 1.5s | ease-out |
| Accordion | 0.35s | ease |
| Marquee | 40s | linear infinite |

Scroll reveal: translateY(24px) → translateY(0), opacity 0 → 1
Trigger: IntersectionObserver, threshold 0.15, once
