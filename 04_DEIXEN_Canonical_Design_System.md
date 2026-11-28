---
name: DEIXEN Canonical UX, Accessibility & Visual Approval Status
owns: Non-visual product UX requirements, accessibility, localization, validation expectations, and current visual-approval status
supersedes reading in isolation: AeroBridge_Design_System_and_UX_Principles.md, DESIGN_SYSTEM_UI_BLUEPRINT.md
---

# DEIXEN — Canonical UX, Accessibility & Visual Approval Status

## Authority and Current Status

**Product positioning — CLOSED.** DEIXEN is a training and work-simulation
product for aviation travel operations. It is not a travel-booking product,
airline, travel agency, generic course library, or certification provider.
This is product scope and positioning only; it does not prescribe a visual
style.

**Visual identity and detailed visual design — OPEN (07 Decision 100,
2026-11-28).** No visual identity, visual language, visual system, or
detailed visual-design baseline is currently approved.

No prior aesthetic preference, logo or brand treatment, composition, layout,
color, typography, theme, imagery, motion, component appearance, spacing
system, shape language, or design artifact is a current approval or binding
starting point. Existing application appearance is implementation state
only, not evidence of design approval.

Any future visual exploration must start from a new, separately authorized
task. A proposal becomes current only after Karim explicitly approves it.
This file does not authorize visual exploration, redesign, asset replacement,
or implementation.

This file owns non-visual product UX constraints, accessibility and
localization requirements, validation expectations, and the current visual
approval status. It does not preserve earlier aesthetic preferences or
pre-approve any visual direction.

## Non-Visual Product UX Requirements

- **Operational truth:** the Terminal remains the authoritative simulation
  environment. Amadeus output must follow the verified domain source and
  must not be rewritten, fabricated, or confused with DEIXEN teaching text.
- **Information distinction:** the product must make it possible to
  distinguish learner input, system output, DEIXEN explanations, hints,
  feedback, and recorded evidence. Their meaning must not depend on visual
  styling alone.
- **Evidence integrity:** interface copy and state presentation must not
  imply that lesson completion, attendance, assisted work, or a final state
  proves independent competence. Evidence and assessment meanings remain
  governed by their owning canonical contracts.
- **Truthful interaction:** a visible control must perform its stated action
  or be truthfully identified as planned or unavailable. A successful state
  must never be shown when the underlying action or persistence did not
  succeed.
- **Workflow continuity:** UX decisions must preserve the approved
  operational workflow, Terminal authority, scenario behavior, learning
  boundaries, and evidence rules. Detailed navigation and presentation
  belong to their owning product decisions and future task specifications.

## Accessibility Baseline

- **Contrast:** WCAG 2.1 AA — 4.5:1 for normal text and 3:1 for large text
  and UI components. This is a minimum requirement for any future visual
  proposal.
- **Keyboard and focus:** every interactive element must be reachable and
  operable by keyboard with a visible focus state, including Terminal input
  and mode-switch controls.
- **Semantic structure:** controls must expose appropriate names, roles,
  values, and states to assistive technology; styling alone is insufficient.
- **Touch targets:** primary actions should be at least 44×44 px. Dense
  secondary controls may use the WCAG 2.2 AA minimum of 24×24 px only where
  density genuinely requires it.
- **Reduced motion:** any future motion must respect the platform's
  reduced-motion preference. Motion must not be required to understand
  task state, feedback, or system output.
- **Status communication:** color must never be the sole signal for
  success, error, warning, refusal, or other meaningful status.

## Localization and Directionality

Arabic and English with RTL and LTR support are a closed product decision
(07 Decision 11). Future UX and implementation work must preserve correct
reading order, script handling, input direction, and mixed-script behavior.
The Terminal remains strictly left-to-right, including when the wider
application interface is Arabic.

## Responsive Validation

No detailed responsive layout or breakpoint matrix is currently approved
by this document. Every future implementation task must define and test a
representative viewport matrix for small phones, larger phones, tablets,
and desktop, using real Arabic and English content. The chosen viewports
and acceptance criteria must be recorded in that task's approved scope;
they must not be inferred from an earlier design artifact.

## Future Visual Approval Gate

A future visual proposal must be reviewed as a new proposal, not as a
continuation or revision of an earlier visual selection. Its scope must
identify the surfaces and states it covers, show real DEIXEN content in
Arabic and English, and include accessibility and responsive evidence.
No palette, font, logo, layout, component treatment, or visual language
becomes binding until Karim explicitly approves it.

