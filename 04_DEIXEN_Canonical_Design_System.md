---
name: DEIXEN Canonical Design System & UX Principles
owns: Product-facing design principles, experience-quality constraints, accessibility, responsive behavior, anti-patterns, and current visual-approval status
supersedes reading in isolation: AeroBridge_Design_System_and_UX_Principles.md, DESIGN_SYSTEM_UI_BLUEPRINT.md
---

# DEIXEN — Canonical Design System & UX Principles

## Authority and Current Status

**Product positioning — CLOSED.** DEIXEN should read as professional,
operational, serious aviation-operations software. It should not drift
toward a consumer app, classroom product, generic LMS, entertainment
dashboard, or similar positioning. This is a product-positioning decision,
not an approval of a particular visual treatment.

**Visual identity and detailed visual design — OPEN (07 Decision 100,
2026-11-28).** No visual identity or detailed visual-design baseline is
currently approved. This includes the product's overall visual language and
its specific visual selections. No earlier design choice, design artifact,
prototype, exported board, or implementation appearance is a current
authority or a required starting point for future visual work. Existing
application code remains its current technical state; it is not evidence of
an approved visual direction.

Decision 100 does not change product architecture, the five-area structure,
Home/Learning responsibilities, operational workflows, learning design,
Amadeus truth, assistance rules, assessment, evidence, Growth, Arabic/English
support, or other non-visual decisions. It does not authorize a redesign or
implementation task. Any future visual exploration requires separate
authorization from Karim and his explicit approval before adoption.

This document therefore owns durable product-facing design principles and
quality constraints. It does not define an approved brand identity, a
palette, a typeface system, a theme, or a finished screen composition.

## Design Principles

DEIXEN should feel professional, precise, intelligent, calm under pressure,
operational, trustworthy, and globally usable. The experience should
communicate training for real operational responsibility, not entertainment
or casual content consumption.

**Operational realism.** Interface decisions should support believable
professional workflows and the learner's understanding of the work. The
Terminal must remain the operational heart of the product and must not look
like a game, a quiz interface, or a simple exercise screen.

**Clarity over decoration.** Every visual element needs a clear purpose.
Avoid decoration without function, excessive animation, and complexity that
reduces usability. Visual hierarchy should help learners distinguish
instructions, actions, system responses, task state, and evidence.

**Purposeful use of color.** No color palette or fixed status-color mapping
is currently approved. When a future design is proposed, color must carry
clear meaning rather than decoration, and color must never be the only way
to communicate status, error, success, warning, or action.

**Readable typography.** No typeface system is currently approved. Future
typography must provide strong hierarchy and excellent readability across
Latin and Arabic scripts, desktop and mobile, dense operational data, and
the Terminal. Typeface selection is a separate design decision requiring
Karim's approval.

**Responsive density.** Professional, balanced visual density matters
across sizes. Cards and panels must not be enlarged merely to fill space or
shrunk merely to fit more content. On mobile, the goal is organized
compactness: minimal dead space, no excessive vertical stacking, no
oversized or overcompressed controls, and no sacrifice of the Terminal's
required workspace. Desktop is not simply mobile stretched wide; it should
support genuine workspace density and simultaneous context.

## Accessibility Baseline

- **Contrast:** WCAG 2.1 AA — 4.5:1 for normal text and 3:1 for large text
  and UI components. This is a floor for any future visual proposal.
- **Keyboard and focus:** every interactive element must be reachable and
  operable by keyboard with a visible focus state, including the Terminal's
  command input and tab-like segmented controls.
- **Semantic structure:** segmented controls and mode switches must use
  correct semantic roles and states, not styling alone.
- **Touch targets:** primary actions should be at least 44×44 px. Dense
  secondary controls may use the WCAG 2.2 AA minimum of 24×24 px only where
  density genuinely requires it.
- **Reduced motion:** motion must explain change, confirm actions, or improve
  understanding. It must never be decorative and must respect the platform's
  reduced-motion preference where exposed.
- **Status communication:** do not rely on color alone; pair status colors
  with text, shape, iconography, or another perceivable signal.

## Responsive Validation

Validate at minimum: **320 / 360 / 390 / 430 px** on mobile and
**768 / 1024 / 1280–1440 px** on tablet and desktop. Check real content,
dense operational states, Arabic and English, and the Terminal workspace.
The desktop experience should use additional width for genuine work context,
not simply larger empty cards.

## Design Anti-Patterns

Avoid generic SaaS dashboard templates; classroom or children's-app
aesthetics; over-gamification; content-library visual language; excessive or
purposeless cards and card grids; excessive pill-based UI; repetitive hero
sections; fake KPIs or meaningless decorative charts; decorative
glassmorphism without functional need; consumer or travel-app aesthetics;
visual complexity for its own sake; and visibly template-based or
automatically generated design patterns.

## Visual Vitality

DEIXEN should feel professional without feeling sterile. Selective,
high-quality imagery may add atmosphere or human presence where it supports
the product narrative. Imagery must never become a gallery, a travel-style
site, or a stock-image collection. No imagery or illustration language is
currently selected.

## Localization and RTL

Arabic and English with RTL and LTR support are a closed product decision
(07 Decision 11). The implementation must preserve correct reading order,
script-specific typography quality, input direction, and mixed-script
behavior. The Terminal remains strictly left-to-right even when the wider
application interface is in Arabic.

## Design Evaluation Framework

Evaluate future proposals against: product-positioning alignment, support
for the product mission, operational realism, user clarity, Terminal
support, accessibility, multilingual quality, responsive behavior, and
whether the experience supports credible professional capability rather
than decorative claims.
