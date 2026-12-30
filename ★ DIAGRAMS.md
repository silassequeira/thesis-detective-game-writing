# ★ DIAGRAMS

Diagrams for Chapters 3–8. Part A lists those still to be generated, with prompts. Part B lists those that already have an image, with what each one must show.

**Shared style (add to every prompt):** clean flat vector diagram, white background, dark gray lines and text, one muted accent color, sans-serif labels large enough to read on an A4 page, US English, no title inside the image, landscape 16:9. Use only the labels given; do not invent content.

---

## Part A — To generate

### A1. Case timeline (Ch. 5, Section 5.2.7)

| ![[ASSETS/Ch05/ch05-diag-case-timeline.png]] |
| --- |
| *Figure X — Timeline of the case.* |

The image above is your hand-drawn draft, kept until the clean version exists.

**Prompt:** A horizontal timeline in three labeled bands: "Before the night (Aug–Oct 2013)", "Night of October 12–13" (widest band), and "Aftermath (Oct 18–26)". Each event shows date/time, short label, and source ID. Events marked "Authored" use a dashed outline and hollow marker; documented events use a solid one. Include a legend.

- 18 Aug, ~19:30: Kae attempts to pickpocket Arthur near Grant Alley (E9R)
- 10 Oct, 14:00–20:00: Elara's last shift (E23R)
- 12 Oct, evening: both take Somnoryl-μ; peak Kae ~19:00–22:00, Elara ~21:00–01:00 (E7R). Draw the two peaks as bars
- 12 Oct, before 22:15: Elara leaves with the revolver (Authored)
- 12 Oct, 22:00: Arthur ends his shift (E22R)
- 12 Oct, ~22:15: the shot; Meredith Gable sees a barefoot figure (E8R)
- 12 Oct, 22:17: 911 call (E8-A)
- 12 Oct, 22:19: camera records a figure moving south (E10R)
- 12 Oct, 22:23: first unit arrives; death pronounced 22:29 (IR)
- 12 Oct, after 22:20: Elara returns; Kae hides revolver and hoodie (Authored)
- 13 Oct, 01:30: anonymous "two shapes" call (E14R)
- 13 Oct, 05:15: Kae's doorway interview (E19R)
- 13 Oct, 05:15–06:45: Kae questions Elara (Authored)
- 13 Oct, 06:45–07:10: search warrant (E1R, E3R, E13R, E15R)
- 13 Oct, 07:25: both arrested (ARE, ARK)
- 18 Oct: Thorne resigns (MEMO)
- 26 Oct: Stoker assigned; play begins (MEMO)

### A2. Convergence architecture (Ch. 5, Section 5.5.1)

| ![[ASSETS/Ch05/ch05-diag-convergence-architecture.png]] |
| --- |
| *Figure X — Convergence architecture: investigative variation, interpretive convergence, and resolution variation. The dashed line marks an accusation forced before the player is ready.* |

> Note: Generated. Chapter 5 still has your reminder in place of the figure box; this caption is a proposal. The image differs from the prompt below in two ways: it runs top to bottom, to match the Chapter 8 diagrams and stay readable on A4, and the dashed path leads to Miller rather than straight to "Failure", because a forced case must still be presented to him (Sections 5.5.2 and 8.2.3). Editable version: `5 - Narrative Design The Authored Case Model/IMAGES/ch05-diag-convergence-architecture.svg`.

**Prompt:** A left-to-right diagram in three labeled layers, wide at the start, narrowing in the middle, then branching into a few outcomes.

1. "Investigative variation": many parallel paths (request reports, examine objects, choose questions; focus on Kae's history and the firearm, or on Elara's condition and impairment).
2. "Interpretive convergence": paths merge into one node, "Theory of responsibility" (weigh conflicting clues, judge Kae's confession, decide when to commit), then "Present theory to Miller".
3. "Resolution variation": four outcomes: "Verdict 1: Kae guilty of murder; Elara released"; "Verdict 2: Elara manslaughter; Kae obstruction"; "Verdict 3: Elara manslaughter; Kae gun and drug possession"; "Failure: case dismissed; Stoker fired" (dashed, visually distinct). Show small "emotional variants" markers under the three verdicts.

Add a dashed bypass from layer 1 to "Failure", labeled "reckless conduct or expired deadline forces the case early".

### A3. Dialogue system overview (Ch. 7, Section 7.3.2)

| ![[ASSETS/Ch07/ch07-diag-system-overview.png]] |
| --- |
| *Figure X — Overview of the dialogue system.* |

> Note: Generated. Editable version: `7 - Narrative System Design/IMAGES/ch07-diag-system-overview.svg`.

**Prompt:** A diagram with three columns.

- "What the player brings": Evidence; Two slots (A and B); Inquiry / Confrontation. These combine into one node, "Conversational proposal" (evidence + mode + suspect).
- "What the author prepares": Logic chains, containing Dialogue nodes; each node has Evidential fit (Advancing / Related / Out-of-range); Evidence interactions (outside chains); Slip events.
- "What the system remembers": Suspect memory; Patience; Strength; Narrative flags.

Arrows: the proposal is read against the chains, memory, and flags; slip events set flags and can grant new evidence; flags open or close chains; out-of-range evidence inside a chain lowers patience; Confrontation raises strength; new evidence returns to the player column.

### A4. Player interaction loop (Ch. 7, Section 7.3.2)

| ![[ASSETS/Ch07/ch07-diag-player-loop.png]] |
| --- |
| *Figure X — The player interaction loop.* |

> Note: Generated. Editable version: `7 - Narrative System Design/IMAGES/ch07-diag-player-loop.svg`.

**Prompt:** A circular five-step loop with clockwise arrows.

1. "Frame a proposal": choose suspect, Inquiry or Confrontation, and zero to two items
2. "System reads the proposal": builds the supported questions; the deflecting question comes last
3. "Commit to a hypothesis": the player picks a question
4. "Suspect responds": chain advances, memory and strength update, possible slip; out-of-range evidence costs patience
5. "World reacts": flags and new evidence open or close chains

Bracket steps 1–3 as "Material constraints" and steps 4–5 as "Formal constraints". Center label: "The system never declares a hypothesis correct".

### A5. How the five systems depend on one another (Ch. 4, Section 4.2)

| ![[ASSETS/Ch04/ch04-diag-five-systems.png]] |
| --- |
| *Figure X — How the five systems depend on one another.* |

> Note: Generated. Editable version: `4 - Design Proposal/IMAGES/ch04-diag-five-systems.svg`.

**Prompt:** A layered diagram with five labeled nodes and arrows.

- Bottom, as the base: "Multi-Item Clue System", with the note "evidence: the material every other system works with".
- Center, largest: "Two-Slot Epistemic Interaction System", with the note "the single gesture that puts evidence to use". An arrow from the clue system feeds it.
- Left and right of the center, pointing at it as costs: "Patience System" (note "social cost of arguing badly") and "Window of Opportunity" (note "temporal cost of acting and waiting").
- Top: "Dream Sequence" (note "symbolic material"). An arrow from the two slots enters it; a dashed arrow returns from it to the clue system, labeled "can change how the waking evidence is read".

---

### A6. The research cycle (Ch. 3, Section 3.2.3)

| ![[ASSETS/Ch03/ch03-diag-research-cycle.png]] |
| --- |
| *Figure X — The research cycle (frame, make, enact, reflect) and its passes through the tabletop rehearsals, the planning models, and the digital builds.* |

> Note: Generated. Editable version: `3 - Methodology/IMAGES/ch03-diag-research-cycle.svg`.

**Prompt:** Two parts side by side. On the left, a circular loop of four steps with clockwise arrows:

1. "Frame": state what is uncertain
2. "Make": build the simplest artifact that exposes it
3. "Enact": let people play with it, or test it against the rules
4. "Reflect": compare with expectations; decide and record

Mark "Reflect" with the accent color. On the right, three smaller versions of the loop in a row, joined by arrows, each with its period and what it passed on:

- "Tabletop rehearsals" (Feb–Mar 2026) → "Six themes and their design implications"
- "Planning models" (Mar–May 2026) → "Explicit rules, states, and interface"
- "Digital builds" (Mar–Nov 2026) → "Findings on participation"

Below the row, a thin bar labeled "Design knowledge: framework, conditions, principles" receives an arrow from each loop. Show the second and third loops overlapping slightly, since planning and implementation ran in parallel.

### A7. 1st semester work plan (Ch. 3, Section 3.4.1)

| *Image to be added: 1st semester work plan* |
| --- |
| *Figure X — 1st semester work plan.* |

Replaces the old Figure 29. No week numbers.

**Prompt:** A Gantt chart with months only on the horizontal axis, from September 2025 to January 2026. One row per activity, with these bars:

- A1 State-of-the-Art Study: 13 Oct – 22 Dec 2025
- A2 Survey of Design Case Studies: 13 Oct – 7 Dec 2025
- A3 Design Proposal: 15 Sep – 19 Oct 2025, and 22 Dec 2025 – 11 Jan 2026
- Milestone "Proposal delivered": 12 Jan 2026

### A8. 2nd semester work plan (Ch. 3, Section 3.4.2)

| *Image to be added: 2nd semester work plan* |
| --- |
| *Figure X — 2nd semester work plan, until delivery.* |

Replaces the old Figure 30. No week numbers.

**Prompt:** A Gantt chart in the same style as A7 (the diagram above), with months only on the horizontal axis, from January 2026 to the submission month. Group the parts of A5, A6, and A7 under a heading row each, with these bars:

- A4 Concept Rehearsal Mockup: 22 Jan – 6 Feb
- A5 Early Design Rehearsals
  - A5.1 Workshop design: 6 – 18 Feb; milestone "Pilot session", 6 Feb
  - A5.2 Sessions and data for concept expansion: 21 Feb – 16 Mar
  - A5.3 Thematic analysis: 27 Mar – 15 May; milestone "Third version", 28 Aug
- A6 Narrative Redesign and System Modeling (mark as "added to the plan")
  - A6.1 Narrative redesign: from 21 Feb, end date to be confirmed
  - A6.2 System modeling with Petri nets: 2 Mar – 15 May (Petri net itself, 22 Apr – 12 May, in a darker tone)
- A7 Digital Prototyping
  - A7.1 Dialogue engine and authoring tools: 8 Mar – 20 Apr
  - A7.2 Precinct, evidence, and interface: 24 Apr – 23 May
  - A7.3 Complete investigation and refinement: 18 May – 17 Nov
- A8 Playtesting: three separate bars, 27 Sep – 6 Oct, 22 – 28 Oct, 17 – 18 Nov
- A9 Game Design Synthesis: from 19 Nov
- A10 Reflections and Design Insights: from 19 Nov
- A11 Dissertation Writing: thin bar throughout, solid from 19 Nov

> Note: confirm A6.1, the end dates of A9 to A11, and the submission month before generating.

---

### A9. Work plan in weeks (Ch. 3, Section 3.3)

| ![[ASSETS/Ch03/ch03-diag-work-plan.png]] |
| --- |
| *Figure X — Work plan of the project, in weeks (Week 1 begins on 15 September 2025).* |

> Note: Generated. Editable version: `3 - Methodology/IMAGES/ch03-diag-work-plan.svg`. A6.1 and A9 are drawn with a dashed, open end ("End week open" in the legend) until their end weeks are confirmed. A6.1 is drawn up to Week 35, where Chapter 3 ends A6, and A9 up to Week 70.

Replaces A7 and A8, since Chapter 3 now uses one figure and project weeks.

**Prompt:** One Gantt chart with project weeks on the horizontal axis, from Week 1 to Week 70, labeled every five weeks. Above the weeks, a thin row marks the months, from September 2025 (Week 1) to January 2027 (Week 70). One row per activity, with sub-activities indented under a heading row:

- A1 State-of-the-Art Study: Weeks 5–15
- A2 Survey of Design Case Studies: Weeks 5–12
- A3 Design Proposal: Weeks 1–5 and 15–17; milestone "Proposal delivered", Week 18
- A4 Concept Rehearsal Mockup: Weeks 19–21
- A5 Early Design Rehearsals
  - A5.1 Workshop design: Weeks 21–23; milestone "Pilot session", Week 21
  - A5.2 Sessions: Weeks 23–27
  - A5.3 Thematic analysis: Weeks 28–35; milestone "Third version", Week 50
- A6 Narrative Redesign and System Modeling
  - A6.1 Narrative redesign: from Week 23, end week to be confirmed
  - A6.2 System modeling: Weeks 25–35 (Petri net, Weeks 32–35, in a darker tone)
- A7 Digital Prototyping
  - A7.1 Dialogue engine and authoring tools: Weeks 25–32
  - A7.2 Precinct, evidence, and interface: Weeks 32–36
  - A7.3 Complete investigation and refinement: Weeks 36–62
- A8 Playtesting: three separate bars, Weeks 54–56, 58–59, and 62
- A9 Game Design Synthesis: from Week 62, end week to be confirmed
- A10 Dissertation Writing: thin bar throughout, solid in Weeks 62–70; milestone "Delivery", Week 70

---

## Part B — Already drawn

> Note: the Petri nets are very wide with small labels on a dark background. They will be hard to read in Google Docs; consider re-exporting from draw.io with a light background, cropped to the relevant part.

### B1. diag-precinct-layout (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-precinct-layout.png]] |
| --- |
| *Figure X — Planned layout of the digital precinct.* |

**Shows:** Six-room precinct with the added Bathroom and Locked Room. The image labels only the Locked Room, Bathroom, and Jail Room; consider labeling the others.

### B2. diag-mindmap-architecture (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-mindmap-architecture.png]] |
| --- |
| *Figure X — Mind map of the system architecture.* |

**Shows:** First mind map: the intended systems of the digital prototype.

### B3. diag-mindmap-player-actions (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-mindmap-player-actions.png]] |
| --- |
| *Figure X — Mind map of the player's actions.* |

**Shows:** Second mind map: the actions available to the player.

### B4. diag-petri-paper-draft (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-paper-draft.png]] |
| --- |
| *Figure X — Paper draft of the Petri net.* |

**Shows:** First paper version of the Petri net.

### B5. diag-petri-full (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-full.png]] |
| --- |
| *Figure X — Final Petri net in draw.io (full diagram in Appendix X).* |

**Shows:** The complete merged net: rooms plus interactions with Miller.

### B6. diag-petri-rooms-sequences (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-rooms-sequences.png]] |
| --- |
| *Figure X — Petri net diagram of the rooms and sequences.* |

**Shows:** First net version: rooms, movement, computer, Bathroom, Locked Room, Dream Sequence.

### B7. diag-petri-miller-interactions (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-miller-interactions.png]] |
| --- |
| *Figure X — Petri net diagram of the interactions with Miller.* |

**Shows:** Second net version: evidence requests, presenting the case, suspect reactions, Miller's angry sequence.

### B8. diag-petri-trace-01-initial-sequence (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-01-initial-sequence.png]] |
| --- |
| *Figure X — Petri net diagram of the initial linear sequence.* |

**Shows:** GameStarts, both Miller briefings, case folder, free movement, clock start.

### B9. diag-petri-trace-02-equip-pe (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-02-equip-pe.png]] |
| --- |
| *Figure X — Petri net diagram of equipping Elara's portrait (PE) in Slot B.* |

**Shows:** Inventory opens, PE selected and equipped in Slot B.

### B10. diag-petri-trace-03-computer (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-03-computer.png]] |
| --- |
| *Figure X — Petri net diagram of the computer terminal.* |

**Shows:** Computer and Medical Unit tape produce E4R, then E4-C.

### B11. diag-petri-trace-04-trace-inquiry (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-04-trace-inquiry.png]] |
| --- |
| *Figure X — Petri net diagram of the Observation Room and the Inquiry for the trace analysis (E4-TRACE).* |

**Shows:** Observation Room: E4R shown to Miller, trace countdown starts.

### B12. diag-petri-trace-05-ir-locked (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-05-ir-locked.png]] |
| --- |
| *Figure X — Petri net diagram of the locked Interrogation Room.* |

**Shows:** Interrogation Room entry denied without a summoned suspect.

### B13. diag-petri-trace-06-request-elara (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-06-request-elara.png]] |
| --- |
| *Figure X — Petri net diagram of requesting to bring Elara in for interrogation.* |

**Shows:** Miller is shown PE; ELARA_IN_IR is set.

### B14. diag-petri-trace-07-ir-elara (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-07-ir-elara.png]] |
| --- |
| *Figure X — Petri net diagram of the Interrogation Room with Elara.* |

**Shows:** Entry allowed; Elara questioned with the two slots.

### B15. diag-petri-trace-08-advance-time (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-08-advance-time.png]] |
| --- |
| *Figure X — Petri net diagram of advancing the time by 4 hours.* |

**Shows:** Chair and slider advance the clock 4 h.

### B16. diag-petri-trace-09-trace-report (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-09-trace-report.png]] |
| --- |
| *Figure X — Petri net diagram of going back for the trace report.* |

**Shows:** Countdown complete; Miller delivers E4-TRACE.

### B17. diag-petri-trace-full (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-trace-full.png]] |
| --- |
| *Figure X — Full Petri net diagram of the trace.* |

**Shows:** The whole trace (steps 1–9) in one view.

### B18. diag-petri-outcome-sequence (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-outcome-sequence.png]] |
| --- |
| *Figure X — The outcome sequence in the Petri net.* |

**Shows:** Conviction flags leading to the reaction and outcome phases.

### B19. diag-petri-accusation-sequence (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-accusation-sequence.png]] |
| --- |
| *Figure X — The accusation sequence in the Petri net: the entry gate, the rounds of questioning, and the two outcomes of exhausting Miller's patience.* |

**Shows:** Entry gate, rounds of questioning, two results of exhausted patience.

### B20. diag-petri-dream-sequence (Ch. 7)

| ![[ASSETS/Ch07/ch07-diag-petri-dream-sequence.png]] |
| --- |
| *Figure X — The Dream Sequence and the ways to trigger it: (1) the sequence itself, (2) inside the Bathroom, and (3) anywhere else.* |

**Shows:** Trigger and the Dream Sequence, Bathroom return, and return anywhere else.

### B21. diag-software-architecture (Ch. 8)

| ![[ASSETS/Ch08/ch08-diag-software-architecture.png]] |
| --- |
| *Figure X — Architecture overview: authored data assets feed runtime managers, which communicate through the shared flag vocabulary with independent world, character, audio, and ending listeners.* |

**Shows:** Authored data read by the persistent and scene managers, which write to the shared flag vocabulary; world triggers, characters, audio, and the ending resolver read from it.

> Note: The label "OnSlipEventFired" does not match the Build 2.7 code, where the event is `OnEventFired`; "behaviours" should be "behaviors" in US English.

### B22. diag-scenes-persistent-layer (Ch. 8)

| ![[ASSETS/Ch08/ch08-diag-scenes-persistent-layer.png]] |
| --- |
| *Figure X — The four scenes and the persistent layer of managers that carries the investigation's state from one scene to the next.* |

**Shows:** The four scenes with their scene-local content, and the persistent layer of managers beneath them.

### B23. diag-option-ranking (Ch. 8)

| ![[ASSETS/Ch08/ch08-diag-option-ranking.png]] |
| --- |
| *Figure X — Dialogue option ranking.* |

**Shows:** The nine levels in which questions are ranked, from a chain to resume to the weak question, and whether each appears with empty slots or equipped evidence.

### B24. diag-dialogue-engine (Ch. 8)

| ![[ASSETS/Ch08/ch08-diag-dialogue-engine.png]] |
| --- |
| *Figure X — How a proposal is read: the equipped evidence, the mode, and the character's log feed the assembly of questions, filtered by flags and suppression rules; each kind of answer updates a different part of the state, and all of them reach the narrative state manager.* |

**Shows:** Equipped evidence, mode, and character log feeding the assembly of questions; the four kinds of answer, the state each updates, and the narrative state manager they reach.

### B25. diag-logic-chains-paper-plan (Ch. 8)

| ![[ASSETS/Ch08/ch08-diag-logic-chains-paper-plan.png]] |
| --- |
| *Figure X — Paper planning of Elara's and Kae's logic chains: chain names, levels, gating flags, node modes, evidence ranges, and outputs.* |

**Shows:** Photograph of the paper plans of Elara's and Kae's chains.

### B26. diag-ui-color-palette (Ch. 8)

| ![[ASSETS/Ch08/ch08-diag-ui-color-palette.png]] |
| --- |
| *Figure X — UI color palette.* |

**Shows:** Base tones, semantic accents, and system states of the interface, with their hexadecimal values.

### B27. diag-animation-layers (Ch. 8)

| ![[ASSETS/Ch08/ch08-diag-animation-layers.png]] |
| --- |
| *Figure X — The two animation layers: locomotion, including the fall of the Locked Room collapse, and the seated layer, with the reactions that narrative flags trigger.* |

**Shows:** The locomotion layer with the fall sequence, and the seated layer with the four reactions triggered by flags.

> Note: Low resolution (1223 × 417). Re-export from `8 - Digital Prototyping/IMAGES/DIAGRAMS/SVG/Figure_animation_layers.svg`.
