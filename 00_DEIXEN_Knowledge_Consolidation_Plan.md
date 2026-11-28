---
name: DEIXEN Knowledge Consolidation Plan & Corpus Map
status: CURRENT (Part A, 2026-09-24) + HISTORICAL (Part B, the 2026-09-03 consolidation pass)
owns: The Corpus Map — every project file's role, authority, and dependencies; the list of absent artifacts; consolidation methodology (per Operating Constitution §3)
---

# DEIXEN — Knowledge Consolidation Plan & Corpus Map

> **Synchronization note — Phase 2, 2026-09-24.** Working name: **DEIXEN**
> (provisional; see `DEIXEN_Operating_Constitution.md` §1). "AeroBridge" survives
> only inside historical filenames and provenance statements. Owner: **Karim** —
> earlier project records used the name "Malik" for the same person; those
> references now read "Karim". Current project state and every decision:
> `07_DEIXEN_Canonical_Decisions_and_Current_State.md`. Amadeus facts: only
> claims marked VERIFIED under 07 Decision 12 may be taught as fact.

# Part A — Corpus Map (current as of 2026-09-24)

This map says what each file is for and how much authority it carries. When
two files disagree, the one with higher authority wins (07 "Document
Authority"); a file's category here is not changed by its filename, its
length, or the word "Canonical" in its title.

## A1. Governing — how work is done and in what order

| File | Role | Status |
|---|---|---|
| `DEIXEN_Operating_Constitution.md` | Working method, authority, evidence discipline, roles | Approved by Karim; §9 and a §8 clarification amended 2026-09-24; §5 repository address 2026-09-25 (07 D71); current team and delegation amended 2026-11-28 (07 D99) |
| `DEIXEN_Execution_Plan.md` | Phases, gates, current phase, current role assignments | Approved by Karim, 2026-09-24; current team allocation synchronized 2026-11-28 (07 D99) |
| `08_DEIXEN_Canonical_AI_Working_Rules_and_Dev_Process.md` | AI working rules, verification loop, dev process | Canonical (07 D16); renamed from `…_UNIFIED_PROPOSED.md` |

## A2. Canonical project truth

| File | Owns | Depends on |
|---|---|---|
| `07_DEIXEN_Canonical_Decisions_and_Current_State.md` | Every decision; current state; Verification Standard (D12) | Constitution, Plan |
| `13_DEIXEN_Decision_Resolution_Register.md` | Status of every decision/open item; Phase 1 findings | 07 |
| `03_DEIXEN_Canonical_Product_and_Architecture.md` | Product identity, 5 areas, platform, persistence, vertical-slice rule | 07 |
| `04_DEIXEN_Canonical_Design_System.md` | Design principles, accessibility, anti-patterns; Design Execution closed for the slice: approved design and `tokens.css` (07 D42) | 03, 07 |
| `06_DEIXEN_Canonical_Curriculum_and_Coach.md` | Curriculum goal and historical baseline; Coach contract; Ghost Mode; Speed Drills | 07 (D12, D13, D18), Verified Reference |

## A3. Amadeus domain truth, and planned files

| File | Owns / will own | Status |
|---|---|---|
| `DEIXEN_Amadeus_Verified_Reference.md` | The only authority for real Amadeus behavior (07 D15) | Current — third edition 2026-09-25 (screen layouts V-14–V-18), amended at the readiness check (U-12–U-14); approved in the Phase 3 gate (07 D28) |
| `DEIXEN_Slice_Build_Spec.md` | The build specification for the first-build slice; the evidence/state schema | Approved 2026-09-25 (07 D25, D26); G1–G3 closed; D27 (K5–K6) applied; K7 approved (07 D28); 07 D30, D32–D34, D36 applied to §5/§13 (2026-09-25); 07 D42 (approved design) to §2 and D44 (`AN` header number) to §5/§12 (2026-09-26) |
| `deixen-app/content/` — `data/slice.json`, `en/text.json`, `ar/text.json` | All slice wording and fictional data: lessons, Ghost Mode scripts, task, scenario, feedback/hints, training messages, Coach explanations, contract texts, Scope Disclosure (Build Spec G2–G3) | Approved 2026-09-25 with the readiness-check fixes (07 D28); `tm.notAccepted`, `tm.notForTask` and `feedback[].terminalLine` added by delegation (07 D33, 2026-09-25); 71 interface words as `ui.*` keys (07 D43) and `displays.AN.headerNumber` (07 D44) added 2026-09-26. Reading copy: `DEIXEN_Slice_Content_Review.md` (not a project file). Lives in the code repository's approved `content/` folder (CLAUDE.md §5), not in this repository; depends on the Verified Reference and the Build Spec |
| `DEIXEN_Design_Brief.md` | What Claude Design receives for Phase 4 | Approved 2026-09-25 (07 D28) — input to Phase 4; synchronized with 07 D30–D36 (2026-09-25); its job done at the Phase 4 gate (07 D42) — kept as the record of what Claude Design was asked |
| `design/phase4/` — 68 `*.dc.html` boards, `tokens.css`, `MANIFEST.md` | Read-only copy of the approved Phase 4 design for Claude Code (07 D45) — owns nothing: the canvas (07 D42) is the original, and a file that fails its manifest sha256 is not the approved design | Approved by Karim 2026-09-26 (07 D45); copied unchanged from canvas version `1790413092-0523` |
| `design/identity/` — `DEIXEN_Identity_Kit.md`, two reference renders (`.html`), the final boards (`.png`), `MANIFEST.md` | Read-only copy of the identity Karim chose (07 D81) for Claude Code — owns nothing: 07 D80–D81 state the decision, and a file that fails its manifest sha256 is not the chosen identity | Approved by Karim 2026-10-13 (07 D81 (g)) |
| `DEIXEN_Detour_Prompt_Package_v1.8.md` | The working copy of the detour's prompts (Prompt 0–7, the Detour Charter v1.8) — a review and transport artifact with no authority: 07 Decision 68 governs | Approved by Karim 2026-10-02 (07 D68; Execution Plan §5) |
| `CLAUDE.md` | Claude Code instructions, repository layout, verification checklist (original Execution Plan 3.5) | Approved 2026-09-25 (07 D26), D27 applied; D30/D33/D34 applied to §3; 07 D42 applied to §2/§4/§5/§8, D45 to §2/§4 (2026-09-26). Master copy is in `deixen-app`; read-only audit 2026-11-28 confirms Claude Code environment but the instructions remain explicitly scoped to the first-build slice, not a Phase 6/task-specific authorization. Refresh against the next approved task before implementation |

## A4. Draft authority — learning foundation

| File | Owns | Status |
|---|---|---|
| `DEIXEN_Learning_Design_Specification.md` | How DEIXEN teaches: skill states, assistance, feedback, assessment, evidence | Draft; reading rule added 2026-09-24; binding for the slice only through the Phase 3 Slice Build Spec |
| `DEIXEN_Learning_Experience_Architecture.md` | How the learning system becomes the learner's experience | Same as above |

## A5. Historical implementation record

| File | What it is |
|---|---|
| `05_DEIXEN_Canonical_Amadeus_Engine_Reference.md` | What the old (unavailable) engine did. Not a spec, not Amadeus truth (07 D14) |

## A6. Supporting references — consulted, never governing (07 D16)

`DEIXEN_Prompt_Engineering_and_Governance_UNIFIED_PROPOSED.md`,
`UNIVERSAL_AI_SESSION_HANDOFF_PROTOCOL.md`,
`DEIXEN_AI_Operating_Environment___Final_Extension_Ecosystem___Acceptance_Review.md`,
and `AeroBridge_Amadeus_Master_Knowledge_Constitution_and_Research_Prompt-3__1_.md`
(research methodology; Decision 12 overrides it where they differ).

## A7. Historical Amadeus evidence — research leads, all UNVERIFIED (07 D12)

| File | Note |
|---|---|
| `AeroBridge_Amadeus_Gap_Analysis_Research_Log-2__1_.md` | The findings log (A1–A4, B1–B5, D1–D21); names sources by site, no URLs/dates |
| `AeroBridge_PassC_Reconciliation_Report-1__1_.md` | Reconciliation against Phase 1 registry files that are now absent |
| `AeroBridge_PassD_Final_Closure_Report-1__1_.md` | Workflow/state/error/recovery closure |
| `AeroBridge_Evidence_State_Confirmation_Gate_Report__1_.md` | Pre-Opus gate report |
| `AeroBridge_Amadeus_Reference_Layer_Final_Deliverables-2.md` | Gap analysis, backlog, acceptance criteria (latest version) |
| `AeroBridge_Amadeus_Reference_Layer_Final_Deliverables-1__1_.md` | **Superseded** — earlier version of the file above |
| `AeroBridge_Canonical_PreOpus_Knowledge_Reference.md` | Carry-forward register; "Canonical" in its title is historical |

## A8. Historical audits and plans

| File | Note |
|---|---|
| Part B of this file | The 2026-09-03 consolidation record |
| `14_DEIXEN_Source_vs_Output_Sufficiency_Audit.md` | Pre-Opus audit; its verdict is historical |
| `DEIXEN_MASTER_PRE_OPUS_FOUNDATION_PREPARATION_PLAN-1.md` | Ended by Karim, 2026-09-24. Not in the repository (checked 2026-09-26; earlier versions of this map said it was) |
| `DEIXEN_MASTER_EXECUTION_ROADMAP.md` | Replaced by the Execution Plan. Not in the repository (checked 2026-09-26) |
| Repository folders `Historical/` and `Historical /` (trailing space) | Found 2026-09-26: the OLD-generation documents (`PROJECT-20.md`, `SDD.md`, `AMADEUS_CURRICULUM.md`, `COMMAND_REFERENCE.md`, `DESIGN_SYSTEM_UI_BLUEPRINT.md`, `DEVELOPMENT_RULES.md`, `PRODUCT_STRATEGY_UX_ARCHITECTURE-1.md`), the five NEW-generation `AeroBridge_*` source documents and the consolidation prompt, the multi-model audit files, and the Approved Corpus Review & Opus Readiness Brief. All historical (07 D16); no current file depends on them. Earlier versions of A9 listed several of them as absent |

## A9. Absent artifacts (07 Decision 19 — no work waits on them)

Former files `01_…Repository_Reality_Report`, `02_…Source_Reconciliation_Report`,
`09_…Decisions_Requiring_Approval`, `10_…New_Recommendations`,
`11_…Consistency_Audit_and_Readiness_Review`; the Claude/Manus arbitration
record; the Domain/SME Validation Brief and SME-01…SME-10 register; the
Scenario Bank architecture review; the Learning Design adversarial review;
the Phase 1 registry files
(`aerobridge-final-canonical-registry.json`, `aerobridge-command-audit.json`,
`aerobridge-out-of-scope-modules.json`, `aerobridge-final-registry-lock-report.md`);
the EgyptAir curriculum document; the two historical plans named in A8; and
every codebase (the vanilla-JS `aerobridge-main.zip` and the React "Rebound
Baseline").

*Correction 2026-09-26 (repository check):* the Approved Corpus Review &
Opus Readiness Brief and the OLD- and NEW-generation source documents named
in Part B (`PROJECT-20.md`, `SDD.md`, `AMADEUS_CURRICULUM.md`,
`COMMAND_REFERENCE.md` and the others) are **not** absent — they are in the
repository's historical folders (A8). They stay historical (07 D16); this
changes no decision and no current file.

## A10. Main dependency lines

- Constitution → Execution Plan → every phase.
- 07 (decisions) → 03, 04, 06, 13, LDS, LXA.
- Verified Reference (Phase 3) → 06 lessons, Coach, Terminal behavior, scenarios, assessment criteria; → `deixen-app/content/` (a change to any V- or U- entry re-checks the content files).
- 07, 03, 04, 06, LDS, LXA, Verified Reference → Slice Build Spec → Claude Code; 03, 04, 07, LXA → Design Brief → Claude Design. A change upstream re-checks these two files.
- LDS → LXA (LXA translates LDS; it never redefines it).
- A change to any upstream file triggers an impact check on everything below it (Constitution §15).
- 07 D27 (element numbering; partly verified details) → Build Spec §4/§5/§13, `CLAUDE.md` §3/§8, LDS/LXA reading rules, Design Brief §4, Scope Disclosure — impact check done 2026-09-25.
- 07 D30–D36 (Phase 4: Terminal content and placement, direction A, script/direction, wrong-entry lines, long messages, validation matrix, phone Terminal) → Build Spec §5/§13, Design Brief §4/§6/§8, `CLAUDE.md` §3, file 04, `slice.json`, `en/text.json`, `ar/text.json`, content reading copy, 13, Execution Plan — impact check done 2026-09-25. Not affected: 03 (Behavioral Skeleton unchanged), 06 (panel is "alongside"), LDS/LXA (LXA §18 already has Coach on demand on mobile), Verified Reference, Scope Disclosure (`disc.5` already covers training messages).
- 07 D42–D44 (Phase 4 gate; interface words as keys; `AN` header number) → Build Spec §2/§5/§12, `CLAUDE.md` §2/§4/§5/§8, file 04, Design Brief (status, §6), `slice.json`, `en/text.json`, `ar/text.json`, content reading copy, 13, Execution Plan §3/§5/§7 — impact check done 2026-09-26. Not affected: 03, 06, LDS/LXA, the Verified Reference (U-09 stays UNVERIFIED; D44 only fixes a displayed value), Scope Disclosure (`disc.6` already lists the header number).
- 07 D45 (approved boards copied to `design/phase4/`) → Build Spec §2, `CLAUDE.md` §2/§4, 13, Execution Plan §5/§7, this file (A3) — impact check done 2026-09-26. Not affected: 03, 04 (principles unchanged; values stay in `tokens.css`), 06, LDS/LXA, Verified Reference, content files, Design Brief (a record of what Claude Design was asked). A later change to the canvas does not change the approved design unless Karim approves it; the folder is then re-copied and its manifest re-made.
- 07 D68 (the four-step detour between Phase 5 and Phase 6) → Execution Plan §3/§5/§7 and status line, 13, this file (A3, A10), 07 current state — impact check done 2026-10-02. Not affected: Constitution, 03, 04, 06, 08, LDS/LXA, Verified Reference, Build Spec, Design Brief, `CLAUDE.md`, content files, `design/phase4/`. Later changes reach them only through accepted detour results: the Freeze recorded in 07, and the Detour Closing Report Karim accepts.
- 07 D69–D71 (the accepted Freeze, step 4's design scope and landing times; Prompt 7 authorized; the Constitution's repository address) → Execution Plan §3/§7 and status line, 13, this file (A1, A10), the Constitution's Amendment Record, 07 current state — impact check done 2026-10-03. Reached later, each by its own Karim-started task at the landing time 07 D69 (c) sets, not now: 03 (F-08 starting point), 06 (F-08 lesson standard, F-09 annotation step), Build Spec (F-05, F-06 (d), F-08, F-09), LDS (F-07 note), LXA §22 (F-09), the content files in both copies (F-04, F-06, F-08, F-10, F-21), the `deixen-app` engine, bridge and tests (F-02–F-05, F-12–F-17, F-19). `CLAUDE.md`: the master copy is made identical to the app copy (S3-03). Not affected: 04, 08, Verified Reference, Design Brief, `design/phase4/`, `tokens.css` (07 D69 (b): not edited). The claude.ai Project's own copy of the Constitution is updated by Karim (07 D71).
- 07 D77–D78 (Karim's seven owner decisions: dark, red for errors, the re-test learner, replays, recovery, content details, two languages; the identity exploration before step 4 and the Skill accepted) → Execution Plan §3/§7 and status line, 13, file 04 (status note), 07 current state — impact check done 2026-10-05. Reached later, by the tasks that implement them: `tokens.css` and `design/phase4/` (with the chosen identity, through Karim's decision), the Build Spec (red's role when implemented; recovery with its Phase 6 chunk), 06 and the LDS (recovery), the content files (content details, each change approved by Karim; CF-C01 `ui.ghost.explain` names colours and needs a content change on a dark ground). Not affected now: 03, 08, the Verified Reference, `deixen-app`, `CLAUDE.md`. The Design Exploration Skill (tool, outside both repositories) updated to v1.1.
- 07 D79 (Claude Design may refine the direction Karim chooses after the identity exploration; a proposal until he approves it) → Execution Plan §2/§3/§7 and status line, 13, this file (A10), 07 current state — impact check done 2026-10-06. Not affected: the Constitution (§9 already gives Claude Design this role without final authority; not amended), 03, 04 (principles unchanged), 06, 08 (Claude Design stays Design Executor), LDS/LXA, Verified Reference, Build Spec, Design Brief (the refinement's brief is a working file in the Project, not a canonical file), `CLAUDE.md`, content files, `design/phase4/`, `tokens.css`, `deixen-app`, the Detour Prompt Package, the Design Exploration Skill (v1.1 unchanged). Reached later, by the decision that records Karim's approved direction and restates step 4's scope: how the approved refinement reaches Claude Code (any export into this repository needs Karim's approval, Execution Plan §5), `tokens.css`, the boards, the Build Spec.
- 07 D80–D81 (Option C; the chosen identity — the DEIXEN Kit — and Step 4's restated design scope; the folder `design/identity/`) → Execution Plan status line/§3/§5/§7, 13, this file (A3, A10), 04 (status note), Build Spec §2/§5/§7D item 6, `CLAUDE.md` §2/§3/§4/§8 (master copy; Karim copies it into `deixen-app` before Step 4), knowledge copies `text.json`/`text-1.json` (`ui.unverifiedMarker`), Verified Reference §3 (marker wording), 08 §28 (header-mirroring line), 07 current state — impact check done 2026-10-13. Not affected: Constitution, 03 (structure unchanged), 06, LDS/LXA, Design Brief (a record), `design/phase4/` (kept as the D42/D45 record), `slice.json`. Reached later: `deixen-app` (`tokens.css`, `src/ui/**`, app string copies, font files) by Step 4; the Verified Reference and `slice.json` by the `INVALID FORMAT/NOT ENTERED/` task (07 D81 (e) item 8).
- 07 D82 (Step 4's plan and checkpoint answered: base and branch, typefaces, `ui.ghost.explain`, the training-line states the kit does not draw, the V-13 bypass, a lighting comparison) → Execution Plan status line, 13, this file (A10), knowledge copies `text.json`/`text-1.json` (`ui.ghost.explain`), 07 current state — impact check done 2026-10-15. Not affected: Constitution, 03, 04, 06, 08, LDS/LXA, Build Spec, Verified Reference, `CLAUDE.md`, `slice.json`, `design/identity/`, `design/phase4/`. Reached later: `deixen-app` by Step 4; the lighting choice by its own 07 decision.
- 07 D83 (lighting, no boxes, typeset wordmark) → 13, this file (A10), 07 current state — impact check done 2026-10-15. Not affected: Constitution, 03, 04, 06, 08, LDS/LXA, Verified Reference, `slice.json`, content files, `design/identity/` (kept as the kit chosen 2026-10-13). Reached later: `CLAUDE.md` / Build Spec only if a line names lockup B or card surfaces (Detour Closing Report).
- 07 D84 (the Detour Closing Report accepted; Step 4's design changes join the project; the new `tokens.css` sha256; the merge; `.gitignore`; S3-03 closed) → 13, this file (A10), Execution Plan status line/§3/§7, Build Spec status line/§2/§7B items 4 and 9/§7D item 8, `CLAUDE.md` §4/§5/§8 (master copy; copied into `deixen-app` in the merge), 07 current state — impact check done 2026-10-15. Not affected: Constitution, 03, 04, 06, 08, LDS/LXA, Verified Reference, content files (identical at the push, F-21), `design/phase4/` (stays the D42 record), `design/identity/` (stays the kit as chosen). Reached later: the F-09 task, after Karim chooses its pattern (D84 (f)).
- 07 D85 (the Step 4 branch merged into `deixen-app` `main`; `main` = tag `detour-step4` = `73e4b3a`; the phone drawer check; two open items: the push refusal, the drawer marker's order) → 13, this file (A10), Execution Plan status line/§7, 07 current state — impact check done 2026-10-15. Not affected: Constitution, 03, 04, 06, 08, LDS/LXA, Verified Reference, Build Spec, `CLAUDE.md` (master unchanged; the app copy now equals it), content files (identical, F-21), `design/phase4/`, `design/identity/`.
- 07 D86 (F-09's presentation pattern: the opened display; a fourth K5 line and its grey token) → 13, this file (A10), Execution Plan status line/§3, 07 F-09 and current state — impact check done 2026-10-15. Not affected: Constitution, 03, 04, 06, 08, LDS/LXA, Verified Reference, Build Spec, `CLAUDE.md`, content files, `design/phase4/`, `design/identity/` (stays the kit as chosen; D86 amends it), `deixen-app`. Reached later, by the F-09 task: 06 (annotation step), Build Spec, LXA §22, content files in both copies (F-21), `tokens.css`, `src/ui/**`, the bridge.
- 07 D87 (F-09's content: names, Ghost Mode texts, `disc.6`, `ui.ann.markerFirst`; K2–K3; the token, control, Ghost grouping and screen-reader list by delegation) → 13, this file (A10), Execution Plan status line/§7, Build Spec status line/§2/§5/§7E/§12, Verified Reference (U-15, U-16, handling note, change log), 06 (the `annotate` step), LXA §22 (candidate answered), `text.json`, `text-1.json`, `slice.json` (knowledge copies), 07 F-03/F-09/F-10 notes and current state — impact check done 2026-10-15. Not affected: Constitution, 03, 04, 08, LDS, `CLAUDE.md` (its `tokens.css` sha256 pointer changes at the build's acceptance), `design/phase4/`, `design/identity/`. Reached later, by the F-09 build: the app's content copies (F-21), `tokens.css`, `src/ui/**`, the bridge, tests.
- 07 D88 (F-09 built and merged into `deixen-app` `main` = `c8b13f9`, with F-03's explanation and F-10 (1); Karim's choice for a `SSR CTCM` line with an ending, header only; Claude Code's readings; the evidence pictures taken on Karim's computer; I-36, I-38 deferred, I-39) → 13, this file (A10), Execution Plan status line/§7, Build Spec status line/§2/§7E items 2, 4 and 8, `CLAUDE.md` status line/§4/§5 (master copy; the `tokens.css` sha256 record is now D88; Karim copies it into `deixen-app`, or the next task does), 07 F-03/F-09/F-10 notes and current state — impact check done 2026-10-16. Not affected: Constitution, 03, 04, 06, 08, LDS/LXA, Verified Reference, content files (identical in both copies, F-21), `design/phase4/`, `design/identity/`.
- 07 D89 (F-07's LDS note: Build Spec §8 governs the three lenient passages) → LDS (§8, §12, §15 notes), LXA (§10, §11 notes: the same rule repeated), 13, this file (A10), Execution Plan status line/§7, 07 current state — impact check done 2026-10-16. Not affected: Constitution, 03, 04, 06, 08, Verified Reference, Build Spec, `CLAUDE.md`, content files, `deixen-app`.
- 07 D90 (the before-Phase-6 batch: F-04 (C) and F-06 (a)–(c) wording approved by Karim; F-14 (a) and app I-36 by delegation) → 13, this file (A10), Execution Plan status line/§7, Build Spec status line/§7C item 5/new §7F, `text.json`, `text-1.json`, `slice.json` (knowledge copies), 07 current state — impact check done 2026-10-16. Not affected: Constitution, 03, 04, 06, 08, LDS/LXA, Verified Reference (V-11 already names `APM`/`APE`), `CLAUDE.md`, `design/phase4/`, `design/identity/`. Reached later, by the batch: the app's content copies (F-21), the bridge, `src/ui/**`, `src/engine/classify.ts`, tests.
- 07 D91 (the identity completed: raven-in-D mark and lockup A, ember in the eye only, route band K11, tonal bands, one corner rule with the phone's soft family, green and the route, one node shape, no mirroring, Growth recomposed; Kit v0.3 the specification) → 03 (approved brand-identity status, distinct from the still-provisional working product name), 04 (current D91 identity update and explicit historical status for pre-choice design framing), 13 (design status summary, D91 closure, and separate source-asset/platform-validation follow-ups), this file (A10), Execution Plan status line/§7, `design/identity/` (Kit v0.3 and r14; `MANIFEST.md` and source files as recorded), 07 current state — impact check corrected 2026-11-28. The earlier statement that 03 and 04 were “Not affected” is corrected: D91 changes the current brand-identity statement in 03 and the current-status reading of 04. The older `DEIXEN_Identity_Kit.md` v0.2.1 remains provenance for the D81 selection; Kit v0.3 is the current D91 specification. The separately tracked missing source-file deliverables, untested platforms/accessibility coverage, and remaining post-choice design follow-ups listed in 13 do not reopen the approved identity. Reached by the D91 build branch `feature/identity-d91` of `deixen-app`: `CLAUDE.md` §4/§8, Build Spec §2/§7B/§7D, `src/styles/tokens.css`, `src/ui/**`, favicon, and tests.
- 07 D92 (Scenario Bank v1: the case page; the scenario as a mode inside the Terminal; `SCENARIO_SESSION` in the Terminal area; amends D57 (e), D59 (d)) → 13, this file (A10), Execution Plan status line/§7, Build Spec status line/§7B items 15 and 20, 07 current state — impact check done 2026-10-23 (07 D92 (e)). Not affected: Constitution, 03 (five areas unchanged), 04, 06, 08, LDS/LXA (`SCENARIO_SESSION` and Transition 2 unchanged), Verified Reference, content files (no string added), Design Brief, `design/phase4/` (`P1-06` stays the record of the screen's content), the bridge, events. Reached by the same build branch: `src/ui/Shell.tsx`, the new case page, styles, tests.
- 07 D93 (project lead role and standing technical delegation moved from Claude (Opus) to Gemini; roles attach to tasks; self-reviews labeled under D17; Amadeus Verification Standard non-delegable) → Constitution §9, 08 §9.4, Execution Plan §2, 07 Decisions 17 and 29, 13, 07 current state, this file (A10) — impact check done 2026-10-25.
- 07 D94 (D90 before-Phase-6 batch accepted by Karim; D91–D92 merged in `deixen-app` PR #1 at `6022358`; Scenario Bank SRCTCR route-node fix merged in PR #2 at `fcbbcb4`; I-46 command-specific route independence rule decided) → 13, this file (A10), Execution Plan §7, 07 current state — impact check done 2026-10-25. Reached `deixen-app`: PR #1, PR #2, PR #3 (`b2f5bd5`), `src/evidence/legible.ts`, tests.
- 07 D95 (Lesson rewrite criteria standard v1.5 aligned with canonical decisions for F-08 preparation: 13-criterion framework N1–N4, P1–P6, T1–T3 with 5 canonical alignments) → 06, Curriculum Ledger, 13, this file (A10), 07 current state — impact check done 2026-10-25.
- 07 D96 (F-08 Beginner Lessons formal acceptance and repository integration for L01-AN through L10-FQD in EN and AR; unverified concepts strictly untaught; U-14 resolved per approved task wording; F-21 content parity) → `text.json`, `text-1.json`, `deixen-app/content/{en,ar}/text.json`, `tests/content/content.test.ts`, 06, 13, this file (A10), Execution Plan §7, 07 current state — impact check done 2026-10-27.
- 07 D97 (Native cumulative Ghost Mode and isolated independent workflow assessment: S2-28 and S2-74 closed; F-07 preserved; assessment isolation and task distinction; seven conditions of D97 (e) before first affected Phase 6 assessment) → 07 current state, Build Spec §7A item 11, §8, §9, 06 (Ghost Mode architecture), Execution Plan §7, 13, this file (A10) — impact check done 2026-10-28.
- 07 D98 (Home naming and Home/Learning experience direction; preserves the five-area architecture, Terminal centrality, and existing evidence/learning rules; does not authorize implementation) → `02 — DEIXEN UX Strategy & Experience Architecture.md`, `03_DEIXEN_Canonical_Product_and_Architecture.md`, `13_DEIXEN_Decision_Resolution_Register.md`, `DEIXEN_Learning_Experience_Architecture.md` (reading-rule clarification only; remains a draft), 07 current state, and this file (A10), as specified in 07 D98 (g). The LXA reading-rule clarification was applied 2026-11-28 without promoting the draft to canonical or authorizing implementation. Detailed UX specifications, validation, and any later implementation remain separate work and gates.
- 07 D99 (current project team and role allocation: Fable 5.2 at two strategic engagements; Claude Opus as standing Project Lead and Implementation Executor with D29 delegation; Claude Sonnet and Haiku as Implementation Executors; no other model/tool has an active role absent Karim's decision), plus Karim's 2026-11-28 implementation-environment clarification (Claude Code is current; Antigravity is not) → 07 current state, Constitution §9, Execution Plan §2/§6, 08 §9.4, 13, this file (A1/A3/A10), and the continuity section of `DEIXEN — Strategic Product Direction, Learning Architecture & Partnership Goals.md` (refreshed for the current Phase 4 status and D99/Claude Code arrangement). D17/D93 role assignments are superseded only where inconsistent; D29 reserved matters and D12/D13 non-delegable Amadeus rules remain unchanged. The read-only audit of `deixen-app/CLAUDE.md` confirms that it names Claude Code but remains first-build-slice guidance; refresh it against the next approved implementation task before code work.

**Repository note (2026-09-26).** Checked by Claude against the Project: the
12 files of the Phase 4 gate are current in the repository (see 13). The
repository also holds historical folders not listed before (A8, A9
correction).

**Repository note (2026-09-25).** Karim reports that the Project and the
repository now hold the same current files. In the Project, `text.json` is
`en/text.json` and `text-1.json` is `ar/text.json`; `text_PATCH.json` is
obsolete (merged 2026-09-25).

**Phase 4 working material (2026-09-25/26) — not project files.** The Claude
Design session prompts (session 1; `DEIXEN_Phase4_Claude_Design_Prompt_Refinement_A.md`;
`DEIXEN_Phase4_Claude_Design_Part1_Fixes.md`; `DEIXEN_Phase4_Claude_Design_Session3_Prompt.md`)
and the directions artifact (https://claude.ai/artifact/PaSoos61b5By1yqdmUK1JM)
are session inputs and outputs. **At the Phase 4 gate (07 D42, 2026-09-26)**
the canvas at version `1790413092-0523` — the boards listed in Build Spec §2
— became the approved design, and its `tokens.css` the one token file of
the code repository (`deixen-app/src/styles/tokens.css`, CLAUDE.md §5); a
read-only copy of those boards is in `design/phase4/` (07 D45). The
session prompts stay working material.

---


# Part B — Historical record: the 2026-09-03 knowledge-consolidation pass

### 0. What this pass actually did

Per the governing `AeroBridge_Master_Knowledge_Consolidation_Prompt.md`, this
pass DISCOVERED, INVENTORIED, MAPPED, EXTRACTED, RECONCILED, VERIFIED, and
CONSOLIDATED all 12 supplied knowledge files plus the supplied repository
archive. Every factual claim in the sibling reports was checked against either
(a) the literal text of a source document, or (b) the literal content of the
repository (code read directly, hashes computed directly, JSON inspected
directly) — not against memory, assumption, or general Amadeus/GDS knowledge.
Where something could not be verified this way, it is labeled accordingly
rather than presented as fact. See `11_AeroBridge_Consistency_Audit_and_Readiness_Review.md`
for the explicit verification checklist this pass satisfied.

### 1. Full Source Inventory

| # | File | Generation | Size | Language | Role |
|---|---|---|---|---|---|
| 1 | `AeroBridge_Master_Knowledge_Consolidation_Prompt.md` | Governing instruction | 1,647 lines | EN | The task specification for this entire pass. Not a knowledge source itself. |
| 2 | `PROJECT-20.md` | OLD (v9, earliest of the two OLD strata) | 128 lines | AR | Master index/roadmap for the OLD generation. Near word-for-word identical to the repository's own internal `Project.md`. |
| 3 | `SDD.md` | OLD (v9 stratum) | 89 lines | AR | System Design Document — tech stack, architecture, data contracts, Event Log design. |
| 4 | `AMADEUS_CURRICULUM.md` | OLD (v9 stratum) | 135 lines | AR | Full training curriculum (Basic/Advanced/Customer Service tracks), Ghost Mode & Speed Drills specs. |
| 5 | `COMMAND_REFERENCE.md` | OLD (v9 stratum, later code-audited) | 211 lines | AR | Code-derived Amadeus command reference. Governing prompt flagged this IMPORTANT. |
| 6 | `PRODUCT_STRATEGY_UX_ARCHITECTURE-1.md` | OLD (later stratum — explicitly archives the v9 UI/DESIGN docs) | 327 lines | AR | Product/UX strategy: personas, domains, principles, retention/metrics philosophy. |
| 7 | `DESIGN_SYSTEM_UI_BLUEPRINT.md` | OLD (Phase 2, successor to #6) | 128 lines | AR | Real visual tokens and screen blueprints, with documented historical Karim approval. |
| 8 | `DEVELOPMENT_RULES.md` | OLD (spans both strata) | 145 lines | AR/EN mixed | Process rules, AI dev loop, known tech-debt registry, cost-efficiency policy. |
| 9 | `AeroBridge_Master_Context.md` | NEW | 310 lines | EN | Product identity, vision, philosophy, 5-area IA, design direction. |
| 10 | `AeroBridge_Product_Architecture_and_Rules.md` | NEW | 364 lines | EN | IA detail, Terminal state skeleton, persistence architecture, vertical-slice rule. |
| 11 | `AeroBridge_Design_System_and_UX_Principles.md` | NEW | 409 lines | EN | Abstract design principles, accessibility baseline, anti-pattern list, arbitration outcome. |
| 12 | `AeroBridge_Decisions_and_Current_State.md` | NEW | 479 lines | EN | The control document — closed/open decisions, baseline hash, evidence contracts. |
| 13 | `AeroBridge_AI_Working_Rules.md` | NEW | 84 lines | EN | Multi-agent operating protocol. |
| 14 | `aerobridge-main.zip` | **Neither OLD nor NEW's own claimed current baseline — see §2** | 37 files | Code + AR/EN UI strings | The only implementation artifact supplied. |

**Two OLD-generation strata, not one.** `PROJECT-20.md`/`SDD.md`/`AMADEUS_CURRICULUM.md`/`COMMAND_REFERENCE.md` form an earlier "v9" checkpoint that itself named `DESIGN_SYSTEM.md` and `UI_GUIDELINES.md` as current. `PRODUCT_STRATEGY_UX_ARCHITECTURE-1.md` explicitly archives those two and the v9 phase plan, while re-affirming the tech stack, the engine, and the curriculum as non-negotiable reality. `DESIGN_SYSTEM_UI_BLUEPRINT.md` is that document's own named "Phase 2" successor. Treat these four+two as one continuous OLD lineage, not a flat pile.

**Artifacts referenced but NOT supplied to this pass** (their absence is load-bearing — see `01_AeroBridge_Repository_Reality_Report.md` §5 and `09_AeroBridge_Decisions_Requiring_Malik_Approval.md`):
- `AeroBridge_Pre_Phase3_Arbitration_and_Scope.md` (the historical pre-Phase 3 arbitration record; the 5 NEW docs only summarize its conclusions)
- `AeroBridge_Domain_SME_Validation_Brief.md` + the SME-01…SME-10 claim register
- `AeroBridge_Scenario_Bank_Architecture_Decision_Review.md` (referenced from inside the repo's own `event-bridge.js` code comments, §8A/§9)
- The actual NEW-generation React/TypeScript "Rebound Baseline" codebase itself (hash `5ac24787…`/`7ca3beb8…`) — what was supplied instead is a different, older, Vanilla-JS codebase (see next section)

### 2. The single most important finding of this pass

`AeroBridge_Decisions_and_Current_State.md` states, with an exact SHA-256, that
the current authoritative implementation is a React + TypeScript + pnpm
project (`client/src/pages/Home.tsx`, `client/src/index.css`, 85 files).
**Directly computing the SHA-256 of the supplied `aerobridge-main.zip`
(`73f1ca01…9950`) shows it matches neither that hash nor the earlier
"unavailable" one, and the archive contains 37 files of plain HTML/CSS/vanilla
JavaScript — no React, no TypeScript, no `package.json` anywhere.** Full
evidence and consequences are in `01_AeroBridge_Repository_Reality_Report.md`
§1. Every other file in this consolidation should be read with that fact in
mind: wherever a document below draws on "the repository," it is drawing on
this Vanilla-JS artifact, not on NEW's own current baseline, because the
latter was never provided.

### 3. Workflow phases and their status

| Phase | Status | Where the output lives |
|---|---|---|
| 1. Discover (read everything once, no conclusions) | Complete | This document, §1 |
| 2. Inventory (catalog every file's real scope) | Complete | This document, §1 |
| 3. Map (topic → source-file ownership, old and new) | Complete | `02_AeroBridge_Source_Reconciliation_Report.md` |
| 4. Extract (pull every fact, tagged by source) | Complete | Distributed across the canonical files (03–08) |
| 5. Reconcile (classify: superseded/recovered/conflict/open/etc.) | Complete | `02_AeroBridge_Source_Reconciliation_Report.md` |
| 6. Verify (repository + code-level checking) | Complete | `01_AeroBridge_Repository_Reality_Report.md` |
| 7. Decide / flag for Karim | Complete | `09_AeroBridge_Decisions_Requiring_Malik_Approval.md` |
| 8. Consolidate (final canonical files) | Complete | `03`–`08` (see §4 below) |
| 9. Pre-implementation readiness review | Complete | `11_AeroBridge_Consistency_Audit_and_Readiness_Review.md` |
| 10. Cross-audit | Complete | `11_AeroBridge_Consistency_Audit_and_Readiness_Review.md` |
| 11. Finalize | This document | — |

### 4. Final file map (single owner per concept, per the governing prompt's own rule)

| File | Owns |
|---|---|
| `01_AeroBridge_Repository_Reality_Report.md` | What the supplied code actually does, verified line-by-line where it mattered. Hash mismatch, architecture, per-command verification, tech-debt current status. |
| `02_AeroBridge_Source_Reconciliation_Report.md` | The OLD-vs-NEW comparison itself: topic by topic, what each generation said, and the classification. |
| `03_DEIXEN_Canonical_Product_and_Architecture.md` | Product identity, vision, personas, the 5-area IA, platform direction, navigation. |
| `04_DEIXEN_Canonical_Design_System.md` | Visual/UX principles (Design Positioning closed, Design Execution open), historical tokens, accessibility baseline, anti-patterns. |
| `05_DEIXEN_Canonical_Amadeus_Engine_Reference.md` | The full command set, RBD table, error taxonomy, and current-implementation status per command. |
| `06_DEIXEN_Canonical_Curriculum_and_Coach.md` | Lesson structure, both tracks, Ghost Mode, Speed Drills, and the Coach behavioral contract. |
| `07_DEIXEN_Canonical_Decisions_and_Current_State.md` | The single decisions log going forward — supersedes reading the original NEW `Decisions_and_Current_State.md` in isolation. |
| `08_DEIXEN_Canonical_AI_Working_Rules_and_Dev_Process.md` | How any AI (or Karim) should work on this project — multi-agent protocol plus the still-valid OLD process/testing/cost rules. |
| `09_AeroBridge_Decisions_Requiring_Malik_Approval.md` | Everything that is a judgment call, not a fact — waits on Karim. |
| `10_AeroBridge_New_Recommendations.md` | This pass's own suggestions, explicitly labeled as suggestions. |
| `11_AeroBridge_Consistency_Audit_and_Readiness_Review.md` | Final self-check against the governing prompt's own completion criteria. |

### 5. Legend used throughout the sibling reports

- **RECOVERED** — real OLD content that NEW does not contain and does not contradict; carried forward.
- **SUPERSEDED** — NEW consciously and explicitly replaces an OLD position (stated as a decision, not a silent drop).
- **CONFLICT** — OLD and NEW state genuinely incompatible things and neither has formally superseded the other.
- **OPEN** — neither generation has decided; flagged for Karim.
- **VERIFIED (code)** — checked directly against the supplied repository's source. This establishes implementation truth only — what the code does — never real-world Amadeus/GDS accuracy, which is a separate, still-pending domain/SME validation question regardless of how many times something has been code-verified.
- **VERIFIED (doc-only)** — internally consistent across documents but the repository doesn't cover it. Most notably: the React/TypeScript "Rebound Baseline" NEW's own documents describe. No such codebase was ever supplied to any pass of this work. Treat every detail about it (file count, hash, `pnpm` results, internal structure) as a claim those documents make, not as something this consolidation inspected — and do not let a future pass drift into writing about it as if it had been.
- **UNVERIFIABLE** — depends on one of the missing referenced artifacts (§1 above).
- **Design Positioning vs. Design Execution** — a distinction introduced during the post-consolidation correction pass (see `04_DEIXEN_Canonical_Design_System.md`): Positioning (professional/operational register) is closed and was never actually reopened; Execution (exact colors, type, identity) is the part genuinely open for the next design phase. Treat any older phrase like "visual direction: open" as referring to Execution only.

### 6. What remains genuinely open after this pass

Arabic/RTL and the PWA-sequencing question were resolved by Karim directly
after this pass and are no longer open — see
`07_DEIXEN_Canonical_Decisions_and_Current_State.md` Decisions 11 and
Platform Direction. What genuinely remains open, each detailed in
`09_AeroBridge_Decisions_Requiring_Malik_Approval.md`: the missing
NEW-baseline codebase (no React implementation has ever been supplied to
inspect — see the VERIFIED (doc-only) note above), the three missing
referenced artifacts, and several smaller items surfaced during repository
verification (the `ancillary.js` wiring gap, the `cleanRunsNeeded`
placeholder status, the live-echo numbering bug's fix timing). The
engine-strategy question (rebuild clean, reuse selectively, or hybrid) is
technical judgment delegated to Claude rather than a Karim-approval item —
see the recommendation in `10_AeroBridge_New_Recommendations.md`.
