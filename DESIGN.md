# DESIGN.md: EDUSPACE Laboratorium Sains dan Matematika 3D

## Design Read

Reading this as: Interactive 3D virtual laboratory web application for Indonesian senior high school (SMA) students studying Physics, Biology, and Mathematics under Kurikulum Merdeka, in a warm Soft Tactile Neumorphism style, dial `ENERGY 2 / RHYTHM 2 / MOTION 1`.

Dial: ENERGY 2 / RHYTHM 2 / MOTION 1

## Visual Identity & Personality

- **Character:** Warm physical laboratory instrument tray translated into digital UI. Soft tactile surfaces replace harsh dark-mode neon or sterile white cards so students can focus on 3D scientific apparatus without eye fatigue.
- **Identity Motif:** Warm cream canvas (`#EFECE4`) paired with softly raised (`#F6F3EC`) and recessed (`#E3DED2`) tactile panels lit from 135 deg top-left, anchored by deep laboratory teal (`#0E5A63`) as the single primary accent.

## Color Palette (WCAG AA Verified)

- **Canvas Neutral:** `#EFECE4` (warm paper/stone base)
- **Raised Surface:** `#F6F3EC` (elevated interactive panels and apparatus frames)
- **Inset Surface:** `#E3DED2` (recessed formula boxes, slider tracks, and readouts)
- **Primary Ink:** `#23272A` (12.75:1 on canvas, 13.58:1 on raised, 11.21:1 on inset)
- **Secondary Ink:** `#5C6064` (5.37:1 on canvas, 5.72:1 on raised, 4.72:1 on inset)
- **Primary Accent:** `#0E5A63` (deep laboratory teal; 6.68:1 on canvas, 7.89:1 with white text)
- **Secondary Semantic Accent (Charts / Light-State Highlight):** `#92400E` (warm burnt amber; 6.40:1 on raised, 5.28:1 on inset) and `#2D6A4F` (botanical green; 5.77:1 on raised, 4.76:1 on inset)

## Typography

- **UI & Headings:** `Plus Jakarta Sans` (chosen for clean legibility in Indonesian educational prose and friendly geometric proportions at both mobile and desktop sizes). Headings use natural sentence/title case (no all-caps hero shouting).
- **Numerical Readouts, Formulas & Parameters:** `JetBrains Mono` (chosen so tabular physics/math figures, units, and coordinates align cleanly during real-time slider manipulation).

## Border Radius, Elevation & Iconography Rationale (R-04, R-11, R-12, R-31)

- **Radius Hierarchy:**
  - `rounded-3xl` (24px): top-level tactile panels and apparatus frames.
  - `rounded-2xl` (16px): recessed 3D stages, formula containers, and segmented controls.
  - `rounded-xl` (12px): secondary buttons, navigation tabs, quick-action prompts, and chat inputs.
  - `rounded-lg` (8px): compact metadata chips and breadcrumbs.
  - `rounded-full`: reserved strictly for primary CTAs (`tactile-pill-cta`) and live toast alerts so the primary action stands out immediately.
- **Elevation & Shadow:** Soft tactile light-and-shadow pairs are reserved for primary interactive cards (`tactile-raised`) and recessed measurement wells (`tactile-inset`); inner items use flat surface contrast without stacked nested shadows.
- **Iconography:** Scientific subject icons (`TrendingUp`, `Cpu`, `Activity`, `Microscope`, `Box`) and `FlaskConical` for Asisten Praktikum are chosen for direct laboratory relevance, with zero generic AI/robot icons and zero decorative emojis.
- **Status Indicators:** Colored dots appear only where they encode live state (Gemini/Local connection status, active switch thumb, or chart legend keys), never as static heading decoration.

## Motion & Accessibility Standards

- **Motion (`MOTION 1`):** Restraint on UI chrome (subtle tactile press/hover transitions only), keeping visual motion focused inside the 3D WebGL simulation canvas. All UI transitions stop under `prefers-reduced-motion: reduce`.
- **Keyboard & Focus:** Every interactive element uses native HTML semantics (`<button>`, `<input>`, `<textarea>`, `<nav>`, `<main>`), meets a 44x44 px minimum tap target, and displays a high-contrast 2px `#0E5A63` `:focus-visible` indicator.
