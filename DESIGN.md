---
name: Гранит Карелии
description: B2B сайт оптового производителя гранитных изделий из Карелии
colors:
  brand-primary: "#233B46"
  brand-dark: "#252A2C"
  accent-cta: "#B55C37"
  accent-cta-hover: "#A85432"
  bg-page: "#F1F1EE"
  bg-card: "#FFFFFF"
  text-primary: "#25282A"
  text-secondary: "#556066"
  border: "#D5DADB"
  success: "#2E6B5B"
typography:
  display:
    fontFamily: "Manrope, Arial, sans-serif"
    fontSize: "clamp(1.8rem, 4vw, 2.8rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Manrope, Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.25
  body:
    fontFamily: "Manrope, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "IBM Plex Mono, monospace"
    fontSize: "0.75rem"
    fontWeight: 400
    letterSpacing: "0.12em"
rounded:
  sm: "4px"
  md: "6px"
spacing:
  sm: "0.65rem"
  md: "1.25rem"
  lg: "2rem"
  container: "1120px"
components:
  button-primary:
    backgroundColor: "{colors.accent-cta}"
    textColor: "#FFFFFF"
    rounded: "{rounded.sm}"
    padding: "0.7rem 1.1rem"
    height: "46px"
  button-primary-hover:
    backgroundColor: "{colors.accent-cta-hover}"
    textColor: "#FFFFFF"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.brand-primary}"
    rounded: "{rounded.sm}"
    padding: "0.7rem 1.1rem"
    height: "46px"
  button-lead:
    backgroundColor: "{colors.accent-cta}"
    textColor: "#FFFFFF"
    rounded: "{rounded.sm}"
    padding: "0.82rem 1.28rem"
  card:
    backgroundColor: "{colors.bg-card}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.md}"
    padding: "1.25rem"
  input:
    backgroundColor: "{colors.bg-card}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.sm}"
    padding: "0.65rem 0.8rem"
    height: "46px"
---

# Design System: Гранит Карелии

## Overview

**Creative North Star: "Карельский цех на светлой бумаге"**

Визуальная система спокойная и промышленно-честная: светлый бумажный фон, тёмный сине-серый бренд и один тёплый терракотовый акцент для действий. Плотность средняя — каталог, калькуляторы и B2B-формы читаются как рабочие поверхности, а не как витрина розницы.

Типографика опирается на Manrope для заголовков и текста; IBM Plex Mono — только для технических подписей (eyebrow, плотность, артикулы). Скругления минимальные (4–6px), тени мягкие и редкие. Motion сдержанный: короткие hover-сдвиги, без бесконечных декоративных циклов; `prefers-reduced-motion` отключает autoplay каруселей и shimmer CTA.

**Key Characteristics:**
- Один акцентный CTA-цвет на белом ≥4.5:1
- Контейнер 1120px, sticky header с лёгким blur
- Touch targets ≥44–46px на навигации, фильтрах, кнопках и точках карусели
- Фото гранита — главный визуальный якорь; UI не конкурирует с камнем

## Colors

Палитра сдержанная: холодный карельский сине-серый + тёплый терракот только на действиях.

### Primary
- **Karelian Slate** (#233B46): бренд, ссылки в nav, фокус полей, логотипный текст.
- **Forge Charcoal** (#252A2C / #25282A): заголовки и основной текст.

### Secondary
- **Quarry Terra** (#B55C37): primary/lead CTA; hover #A85432. Не использовать как заливку больших блоков.

### Neutral
- **Mill Paper** (#F1F1EE): фон страницы (с лёгким радиальным тоном brand-primary).
- **Workshop White** (#FFFFFF): карточки, формы, калькуляторы.
- **Stone Mist** (#556066): вторичный текст (≥4.5:1 на Mill Paper).
- **Hairline Border** (#D5DADB): границы карточек и инпутов.
- **Moss OK** (#2E6B5B): success / подтверждение.

### Named Rules
**The One Accent Rule.** Терракот — только на CTA и фокус-акцентах; фон, нав и карточки остаются в нейтралях.

## Typography

**Display Font:** Manrope (Arial)
**Body Font:** Manrope (Arial)
**Label/Mono Font:** IBM Plex Mono (monospace)

**Character:** Современный индустриальный гротеск без декоративной антиквы; mono подчёркивает «цех / спецификация», а не «розничный бутик».

### Hierarchy
- **Display** (700, clamp 1.8–2.8rem, lh 1.1): H1 на hero/intro.
- **Headline** (700, ~1.15–1.25rem): секции, карточки пород/изделий.
- **Body** (400, 1rem, lh 1.5): основной текст, лиды.
- **Label** (Plex Mono, 0.75rem, tracking 0.12em, uppercase): eyebrow и технические метки.

### Named Rules
**The One Family Rule.** Не подключать второй display-шрифт; заголовки остаются Manrope.

## Layout

Контейнер `min(1120px, 100% − 2rem)`. Ритм секций через `.section-gap`. Сетки калькулятора и каталога схлопываются на ~920px / 640px. Sticky header 72px. Минимальная ширина интерактивных зон 44–46px.

## Elevation & Depth

Гибрид: плоские поверхности по умолчанию + мягкая ambient-тень на поднятых панелях (калькулятор, карточки форм). CTA получает более плотную тень в покое; shimmer — только на hover/focus.

### Shadow Vocabulary
- **Panel** (`0 18px 40px rgba(37, 42, 44, 0.08)`): calc/form/results panels.
- **Lead rest** (`0 4px 10px …` + `0 12px 28px` accent): `.btn-lead`.
- **Lead hover** (чуть выше и насыщеннее accent): ответ на взаимодействие.

### Browser chrome
- `::selection` — лёгкий терракотовый фон; `caret-color` — brand-primary.
- `html { scroll-behavior: smooth }` выключается при `prefers-reduced-motion`.

### Named Rules
**The Quiet Motion Rule.** Нет бесконечных glow/shimmer в покое; autoplay карусели и smooth-scroll выключаются при `prefers-reduced-motion`.

## Shapes

Радиус системы `--radius: 4px`; панели калькулятора `6px`. Без «пилюль» и крупных rounded cards. Кнопки и инпуты — короткие прямоугольники с малым радиусом.

## Components

### Buttons
- **Shape:** 4px, min-height 46px
- **Primary:** `#B55C37` / белый текст; hover `#A85432`, лёгкий `translateY(-1px)`
- **Lead:** primary + hover shimmer один раз; без бесконечной анимации
- **Ghost:** прозрачный фон, border `--border`, текст brand-primary

### Cards / Containers
- Белый фон, border Hairline, shadow Panel, padding ~1.25rem
- Не оформлять hero как «карточку в рамке»

### Inputs / Fields
- Border Hairline, radius 4px, min-height 46px
- Focus: border brand-primary + outline `rgba(35, 59, 70, 0.18)`

### Navigation
- Sticky, blur, светлый фон; ссылки ≥44px по высоте
- Мобильное меню — те же touch targets

### Photo carousel (signature)
- Единый модуль `js/carousel.js` + стили `.photo-carousel*` в `css/styles.css`
- ≤6 слайдов: капсула с точками (hit-area 44×44); >6: капсула `‹ 1 / N ›`
- Мышь: капсула opacity 0.15 в покое, 1 на `:hover`/`:focus-within` (0.25s); тач: 0.75
- Обводка только `:focus-visible`; после клика навигации — `blur()` (без залипания)
- Autoplay по `data-interval`, пауза вне viewport / в lightbox / при reduced-motion
- Боковые `.photo-carousel-nav` скрыты на кадре; стрелки в lightbox

## Do's and Don'ts

### Do:
- **Do** держать CTA на `#B55C37` (или темнее) на белом фоне.
- **Do** оставлять фото камня главным визуалом секции.
- **Do** уважать `prefers-reduced-motion` для autoplay и декоративного motion.
- **Do** использовать B2B-язык в UI-копирайте («оптом», «от производителя»).

### Don't:
- **Don't** вводить фиолетовые/индиго градиенты или glow-neon акценты.
- **Don't** ставить бесконечный shimmer/pulse на CTA в покое.
- **Don't** уменьшать hit-area точек/фильтров ниже 44px.
- **Don't** добавлять розничные формулировки («купить недорого», «заказать надгробие») в интерфейс.
