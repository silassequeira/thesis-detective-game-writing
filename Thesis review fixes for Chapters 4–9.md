# Thesis review: fixes for Chapters 4–9

Dec 10, 2026 · @Silas Sequeira

## How to use this doc

This doc lists every fix found in the merged draft of Chapters 4 to 9: two drafted rewrites, repeated passages, inconsistencies, overstated claims, and small typos and formatting slips. Each item quotes the draft's own words, so you can find it with search.

It leaves out anything an appendix will already explain, and the chapters you plan to rewrite (Abstract, Introduction, Methodology). Missing figures are listed only where a placeholder caption is wrong.

## Drafted rewrites

Two groups of passages are drafted in full. The cause-sorting drafts keep your A/B/C classification and move the argument about coverage to Chapter 10. The Petri net draft justifies the choice without claiming the alternatives could not do the job.

### Cause sorting and coverage (Chapter 9)

Each missing pair stays an A-type finding. One added sentence says that when such findings recur across phases, the pattern goes to the Discussion. That leaves room for your defense there.

**9.1.6, last paragraph of "Sorting causes"**

Now: "Only C-type findings speak directly to the design proposition. A- and B-type findings are reported because they explain the questionnaire results and set the agenda for the next build. They are not evidence for or against the proposition itself."

Draft: "Only C-type findings speak directly to the design proposition. A- and B-type findings are reported because they explain the questionnaire results and set the agenda for the next build. A single A- or B-type finding is not evidence for or against the proposition. Where the same kind of finding recurs across phases, as missing pairs did, the pattern is reported here and its meaning for the proposition is discussed in Chapter 10."

**9.6.1, last sentence of "Claim"**

Now: "In this design, the authoring of coverage is part of whether play is epistemic."

Draft: "Whether a player experiences the investigation as reasoning or as searching therefore depends not only on the two-slot grammar, but also on whether the pairs that carry a line of reasoning toward a verdict have been authored."

**9.6.1, last sentence of "Changes between iterations"**

Now: "The coverage problem moved deeper into the case rather than disappearing, as each phase's players reached further."

Draft: "The gaps found in the second phase lie mostly deeper in the case, in lines of reasoning reached by players who progressed further. Coverage improved between the phases, and each phase revealed the next set of pairs to author. Whether coverage keeps converging with further sessions is discussed in Chapter 10."

Check before using: the height chain for Kae appears in both phases (PT-04 P1 asked for it in F-Q9), which is why the draft says "mostly".

**9.10, criterion 1, Reading column**

Now: "Does not count against, with a qualification: the searching players reported traces to unauthored pairs and to the gate, not to the two-slot grammar."

Draft: "Does not count against, with a qualification: the searching that players reported traces to unauthored pairs and to the four-report gate, not to the two-slot grammar. How far authored coverage can keep up with players' reasoning is discussed in Chapter 10."

**For Chapter 10: points that strengthen your defense**

- Name the two kinds of combination: those that carry a line of reasoning toward one of the four verdicts, which need full coverage, and those that only need a response acknowledging the intention and redirecting the player. The argument is then that only the first kind must be complete. To show it converging, split the COMBINATION tags by kind and count how many of the first kind each phase found.
- Your strongest evidence: none of the recurring first-phase pairs recurred in the second phase after the alibi chains and about 150 interactions were added.
- Address the cost of a gap, not only how many gaps there were. A missing pair costs patience as a weak question, and in PT-06 two missing pairs led to a dismissal. An examiner will ask about that case, so say how a future build would soften it, for example a neutral response that costs nothing.

### Choice of notation (7.2.2)

**Now:** the sentence "The project then turned to Petri nets, which fitted the problem better than the common alternatives:" and the three bullets after it.

**Draft:**

"The project then turned to Petri nets. Two properties suited this project. A condition is represented as a marked place, which corresponds directly to the flags the build would use to coordinate its systems (Section 8.1.5). And a transition fires only when all its input places are marked, so the several independent conditions behind an interaction appear in a single drawing. Other notations were considered and set aside for reasons of fit rather than capability:

- **Flowcharts and decision trees** read most naturally as a sequence of steps. The investigation has no fixed order: the clock, the player's location, the inventory and the dialogue flags change in parallel. A Petri net shows such conditions side by side without placing them in sequence.
- **Statecharts** could also have modeled the prototype, since their hierarchy and parallel regions are designed for systems with many concurrent states. Petri nets were preferred because their places map one-to-one onto the flags of the build, and because Araújo and Roque (2009) had already applied them to game flow.
- **Machinations** is designed for game economies: resource flows, feedback loops and probabilities. The prototype is built mostly from discrete events gated by conditions, so a notation centered on the flow of resources fitted it less directly."

### Two kinds of combination (Chapters 4, 7, 8 and 9)

No chapter says outright that the design needs every pair covered. The trouble is that none of them separates the two kinds of combination either:

- **Verdict-bearing combinations** carry a line of reasoning toward one of the four verdicts. These need full coverage.
- **Acknowledging combinations**, such as most of the roughly 150 evidence interactions, recognize the player's intention, add nothing new, and steer them toward a line that leads somewhere. They exist for perceived agency and guidance, and they don't need to be complete.

Without that distinction, "coverage", "valid pairs" and "14%" read as "every pair should eventually be covered". Defining the two kinds once, in 7.3.2, and using them in the passages below fixes it.

**7.3.2, "Evidence interactions" (the definition; add at the end)**

Draft: "Their role is to acknowledge an intention rather than to reward it. Most add no new information: they show the player that the proposal was heard and point toward evidence or a line of reasoning that leads somewhere. Unlike the chains, which carry the lines of reasoning that lead to a verdict, evidence interactions do not need to cover every combination."

**4.2.2, "What the system recognizes"**

Now: "If the interpretation is supported by evidence, it is a gap in the authored coverage, and the author should add it; the design assumes such gaps are found and closed through playtesting."

Draft: "If the interpretation is supported by evidence and leads toward a defensible verdict, it is a gap in the authored coverage, and the author should add it; the design assumes such gaps are found and closed through playtesting. Other combinations need only a response that acknowledges the player's intention and points back toward a line of reasoning the case supports."

**7.3.3, the paragraph after the trade-offs**

Now: "And because no author can anticipate every line of reasoning, the chains require continuous playtesting to find and cover the ways players try to express themselves."

Draft: "And because no author can anticipate every line of reasoning, the chains require playtesting to find the lines that lead toward a verdict and are not yet covered. Other attempts need only a response that acknowledges them and redirects the player."

**8.1.3, after "About 250 of the 1,830 possible pairs … roughly 14%"**

Add: "The share does not need to be high. Only pairs that carry a line of reasoning toward one of the four verdicts need a chain step of their own. Most other pairs are answered by evidence interactions, which acknowledge the intention without adding information, or by the weak question."

**8.2.4, last paragraph**

Now: "which do not yet cover every combination of evidence players may reasonably use to express their theory."

Draft: "which do not yet cover every combination of evidence that can defend one of the four verdicts."

**8.6, "Authored coverage"**

Now: "Every meaningful pair of evidence must be authored explicitly, as a chain step, an interaction, or a terminal rule. About 14% of possible pairs are authored, and the chains do not yet cover every reasonable line of reasoning, so their ranges are extended through playtesting."

Draft: "Every pair that carries a line of reasoning toward a verdict must be authored explicitly, as a chain step, an accusation option or a terminal rule. About 14% of possible pairs have an authored response. The chains do not yet cover every such line of reasoning, so their ranges are extended through playtesting. Other pairs need only a response that acknowledges the intention."

**9.1.6, the A-type definition**

Now: "a bug or a missing piece of authored content, such as a valid pair that the build did not recognize."

Draft: "a bug or a missing piece of authored content, such as a pair that carried a defensible line of reasoning but that the build did not recognize."

**9.1.4 or 9.1.6: one defining sentence for the whole chapter**

Add: "In this chapter, a valid pair is one that carries a line of reasoning the case can support toward one of the four verdicts. Pairs that only need an acknowledging response are not counted as gaps."

Check before using: if your COMBINATION tags include both kinds (E3R + E3 may be an acknowledging pair), say so here and mark in the appendix which tags were verdict-bearing.

**9.2.2, "Coverage"**

Now: "Coverage grew by more than 150 two-item interactions across Elara, Kae and Miller, generated with an editor tool, and by alibi chains for both suspects. These targeted the pairs players had tried and the build had missed (the COMBINATION tags; Appendix X)."

Draft: "Coverage grew in two ways. Alibi chains for both suspects added lines of reasoning toward the verdicts that players had tried and the build had missed. More than 150 two-item interactions across Elara, Kae and Miller, generated with an editor tool, added responses that acknowledge a player's intention and redirect them without new information, so that more of the pairs players tried received an answer (the COMBINATION tags; Appendix X)."

**9.5, the paragraph after the table**

Now: "Section 8.6 anticipated that the evaluator would miss reasonable lines of reasoning and that playtesting would close the gaps."

Draft: "Section 8.6 anticipated that the evaluator would miss some lines of reasoning that lead toward a verdict, and that playtesting would close those gaps."

**9.6.1, "Claim"**

Now: "The combination lock returned through incomplete coverage of valid pairs, not through the grammar itself"

Draft: "The combination lock returned through gaps in the lines of reasoning that lead toward a verdict, not through the grammar itself". The last sentence of this paragraph is redrafted in "Cause sorting and coverage" above.

**9.11, Table X, "Which chains changed between iterations, and why?"**

Now: "More than 150 two-item interactions and alibi chains for both suspects were added after the first phase, covering the pairs it found missing."

Draft: "Alibi chains for both suspects covered lines of reasoning the first phase found missing, and more than 150 two-item interactions added responses that acknowledge other attempts."

**9.11, closing paragraph**

Now: "and, above all, valid pairs that were not authored."

Draft: "and, above all, pairs that carried a defensible line of reasoning but were not authored."

**9.11, trade-offs table (moving to Chapter 10)**

Now: "Valid pairs the author had not anticipated were rejected"

Draft: "Pairs that carried a defensible line of reasoning, but that the author had not anticipated, were rejected"

## Repeated passages

Fourteen ideas are explained more than once across the chapters. The first three are repeated word for word. The rest restate the same point in full where a short reference back would do. The first row is the one to fix first, because the two copies also contradict each other (see Inconsistencies).

| Passage | Appears in | Keep in | Elsewhere |
| --- | --- | --- | --- |
| The three accusation questions, with "The difficulty lay in choosing questions…", the asymmetry between suspects and "The structure lets a prepared player…" | 7.2.5 and 8.2.2, almost word for word | 8.2.2 | 7.2.5: keep only the planned structure (a sequence of questions answered with evidence, the entry gate, the patience outcomes) and point to 8.2.2 |
| "Each document is cited by its evidence identifier… Appendix X" | 5.2.2, twice (after Arthur's figure and after the photographs and physical evidence figures) | The first | Delete the second |
| "Time … is an epistemic currency bounded by an institutional countdown" | 4.2.4 and 8.1.6, same wording | 4.2.4 | 8.1.6: "As proposed in Section 4.2.4, time is spent rather than raced against." |
| Patience explained in full: costs only for unsupported arguments, felt through the characters and not a meter, cooldown | 4.2.3, 6.2.6, 7.3.2, 8.1.3, 8.3.5 | 4.2.3 (the idea) and 8.1.3 (the values) | 6.2.6, 7.3.2 and 8.3.5 refer back and add only what is new there |
| "The social cost attaches to arguing badly, not to looking" | 4.2.3, 8.1.3, 8.6 summary | 4.2.3 | Reword or drop in 8.1.3 and 8.6 |
| "The player perceives a weakening position through the characters themselves rather than through a meter" | 4.2.3 and 8.3.5 | 8.3.5 | 4.2.3: one shorter clause |
| "Miller evaluates defensibility, not truth" | 5.4.6, 5.5.3, 5.6, 8.2.4 | 5.5.3 | Cut from 5.4.6 and 5.6; 8.2.4 can refer to 5.5.3 |
| Misleading evidence can produce a verdict Miller accepts | Last paragraph of 5.4.6 and first paragraph of 5.5.3 | 5.5.3 | Cut the 5.4.6 paragraph or reduce it to a reference |
| The system "never declares a hypothesis correct or incorrect" | 4.1.4, 7.3.2, 7.3.3, 8.1.3, 8.3.5 | 4.1.4 and 8.1.3 ("Where the evaluation stops") | Drop from 7.3.2 and 7.3.3; also calibrate the claim (Claims section) |
| The accusation as a commitment, not a quiz or submission for marking | 6.4.7, 7.2.5, 8.2.4 | 8.2.4 ("Why It Is Not a Quiz") | Shorten in 7.2.5 |
| The Locked Room: dust, allergy, auto-injector with adrenaline vial, Thorne's archive "meant to hold every report the terminal can produce" | 7.1.2, 8.1.6, 8.3.8, 8.4.2 | 7.1.2 (why it exists) and 8.3.8 (what it teaches) | 8.1.6 and 8.4.2: a sentence each and a reference |
| "Sensemaking held where the operational side of Challenge did not" | End of 9.4 and end of 9.11 | 9.11 | 9.4: end at the observation, without the lens phrase |
| In the rehearsals, two of the five sessions with the confession saw past it | 9.6.2 and 9.7.3 | 9.6.2 | 9.7.3: refer back |
| PT-07 read the end of Elara's chains as evidence of her innocence | 9.6.2, 9.7.4, 9.11 (trade-offs table) | 9.6.2 | Shorten the other two to a reference |

## Inconsistencies between passages

Ten places say two different things. Most need one sentence changed. The first matters most, because the two passages also repeat each other.

| Where | The problem | Fix |
| --- | --- | --- |
| 7.2.5 and 8.2.2 | 7.2.5 lists Miller's three questions as planned in the Petri net. 8.2.2 says "The Petri net fixed the structure of the accusation but not what Miller would ask" and that the questions were written later. | The questions were worded only after the dialogue system existed. In 7.2.5, describe them as planned steps (who the shooter is, why, and whether the other suspect was involved, each answered with evidence), drop Miller's quoted wording and "Three questions were chosen", and point to 8.2.2 for the questions as written. |
| 4.1.3, interpretive freedom | "whom to convict: one suspect, the other, or both". No verdict convicts Elara alone: Kae is always convicted of something (Verdict 3 is gun and drug possession). | For example: "whom to convict of the killing, and what the other suspect is charged with, if anything". Check that wording against Verdict 1, where Elara is released. |
| 5.4.5 and 5.4.6 | E13R is a revelation in Table 5.4.5 ("Elara's discontinued medication") and filler in 5.4.6 ("for example E8-A, E13R, X4"). | Remove it from one list, or say that it confirms what the starter material already shows. |
| 6.1 and 6.4.3 | "From S03 onward" relies on the codes being in date order, but S04, S09, S11 and S12 came before the change. S07 is also on 25 February. | Write "from 25 February onward" and say whether S07 had the tutorial sheet. |
| 6.2.6 and 6.4.4 | "Miller intervened only once, in S08", but in S12 Miller opened a forced confrontation after the revolver gesture. | "Miller intervened on grounds of patience only once, in S08." |
| 6.3, durations | "ranged from 2 hours 20 minutes to 5 hours 47 minutes". 2 h 20 is S01, which was incomplete. | The shortest completed session is S04, at 2 h 22. |
| 9.3 and 9.11 | 9.3 says seven sessions produced a logged ending, six verdicts and one dismissal (PT-06). PT-08 was also dismissed and its ending is in the logs. 9.11 refers to "four of the seven main-session accusations", but PT-08 had a forced accusation too. | Leave PT-08 out of both counts, and say so once in 9.3: for example, "PT-08 is excluded from these counts, because the pair did not engage with the case (Section 9.1.3)". With PT-08 out, "four of the seven" in 9.11 already matches. |
| Chapter 8 introduction and 9.1.1 | Chapter 8 describes Build 2.7 as the second-phase build. 9.1.1 says PT-08 also had the second page of E16R and the terminal identifier fix, which Build 2.7 lacks. | Name PT-08's build (for example "2.7 with two fixes") in Table 9.1.1 and in 9.5. |
| 8.3.7 | "Slate blue marks the detective", then "The detective's yellow is deliberate". | Say what is yellow about the detective (his coat, the light on him), so it does not read as the interface color. |
| 8.3.7 and 9.6.3 | 8.3.7 lists "voiced dialogue" as planned for future versions. 9.6.3 quotes praise for "the voice acting in the cutscenes". | Mention in 8.4.3 that the introduction (and any other cutscene) is voiced, and narrow 8.3.7 to voiced in-game dialogue. |

## Claims to calibrate against the results

Seven sentences in the earlier chapters claim more than Chapter 9 shows. Phrasing them as aims of the design, with a pointer to where the results qualify them, keeps the earlier chapters consistent with your own findings.

| Where | Now | Change |
| --- | --- | --- |
| 4.1.4 | "the system never declares a hypothesis correct or incorrect. Because the captain accepts any accusation the evidence can defend…" | "The system is designed never to declare…" and "is designed to accept…". 9.6.2 shows one place where it did judge a doubt (the weak question after the confession), and 9.11 shows that the accusation did not accept every defensible pair. |
| 4.1.3, interrogative freedom | "choosing which evidence to present, and in which mode" | Build 2.7 offers the switch when the next step is in the other mode (8.1.3, 9.7.4). Keep the sentence as the proposal, and discuss the in-chain switch in Chapter 10. |
| 8.1.2 | "the player learns one gesture … and carries it across the whole precinct" | "is meant to carry it across the whole precinct". 9.7.5 found it did not carry into the world. |
| 4.3, contribution 5 | "and whether doing so increases perceived agency" | "supports" in place of "increases". The study has no baseline to compare against. |
| 4.3, contribution 2 | "and to progression driven by quest markers" | Quest markers appear nowhere else in these chapters. Drop the phrase, or check that Chapter 2 discusses them. |
| 6.4.1 | "Six themes emerged" | "Six themes were developed". In reflexive thematic analysis, themes are generated by the researcher, not found in the data. Add Braun & Clarke's later papers (2019, "Reflecting on reflexive thematic analysis"; 2021) beside the 2006 citation, and call the deductive plus inductive approach a hybrid. Apply the same citation in 9.1.6. |
| 9.10, criterion 3 | "Does not count against. The confession narrowed the reading of the players who reached it." | "Does not count against, with a qualification:", matching criterion 1, since every session that reached the confession convicted Kae. |

## Typos, grammar, formatting and placeholders

All of these are quick fixes. Chapter 7 has the most, almost all in 7.2.4 and the figure captions of 7.2.5 and 7.2.6.

### Across chapters

- **"Petri net" vs "Petri-Net":** the text writes "Petri net" and the captions in 7.2 write "Petri-Net Diagram". Use "Petri net" throughout; hyphenate only as a compound adjective ("Petri net–inspired").
- **Unnumbered subheadings:** "Session Protocol" and "Physical Materials and Tabletop Interface" (6.1), "Limitations of the Rehearsal Setting" (6.3) and "Summary" (8.6) have no numbers, unlike every other subsection.
- **Figure placeholder format:** Chapters 4 to 7 put placeholders in a one-cell table; Chapter 8 uses a plain italic line. Pick one so captions number and style consistently later.
- **Identifier spelling:** "CONF\_TAPE" in 8.2.2 and "CONF\_TAPE" in 9.1.5. Check how each renders in your final format.

### Chapter 4

- 4.2.2: "a single verb used across dialogue, doors, the request of new reports" → "requests for new reports".
- 4.2.5 (and 5.2.9): "symbolic/dream logic" → "a symbolic, dream-like logic" or simply "dream logic".

### Chapter 5

- 5.2.3 refers to a figure of Somnoryl-μ ("the name that gives the prototype its title (Figure X)"), but that image sits in the revolver figure in 5.2.4. Split the figure, or move it up and refer to it from both places.
- 5.2.2: the photographs and physical evidence figures come before the sentence that introduces them ("Figure X shows the photographs…"). Place them after it.
- 5.2.5, caption: "Figure X —E17 Wallet (Left) , Contents Inside (Right)" → "Figure X — The wallet (E17, left) and its contents (right)".
- 5.2.7: "Image X, documents the whole timeline" → "Figure X documents the whole timeline".
- 5.3.1: readers will take "Miller" as a surname, as "Captain Miller" usually reads. One clause at his first mention, saying he goes by his first name, avoids the confusion.

### Chapter 6

- 6.2.3: "Pairing the Forensics Laboratory tape (FL) tape" → "Pairing the Forensics Laboratory tape (FL)".
- 6.2.3, caption: "Limited initial case folder \]" has a stray space before the bracket.
- 6.2.3, the paragraph beginning "Due to the limitation of not being able to provide the actual physical objects". Draft: "Physical objects could not be provided, so they were printed as images on a white background, which set them apart from the photographs. The facilitator explained briefly that objects offered different affordances from photographic evidence."

### Chapter 7

- 7.2.4, grammar: "The player then click on the inventory icon" → "clicks the inventory icon"; "click on the Elara's Portrait (PE) card" → "clicks Elara's portrait (PE)"; "`INTERNAL_CLOCK_STARTS`begins" is missing a space; "using newly acquired Barefoot Condition report" → "using the newly acquired"; "After Interrogating Elara, the player can then go back to Evidence Room" → "After interrogating Elara, the player can go back to the Evidence Room"; "select the option with a slider to advance 4h" → "uses the slider to advance the clock by 4 hours".
- 7.2.4, length: nine figures and flag names inline make this the hardest passage to read. Consider keeping the story in prose with one or two figures, and moving the flag-by-flag trace to the appendix with the state-machine reference.
- 7.2.4, captions: "Petri-Net Diagram of the Advancing the time 4h" → "Petri net of advancing the clock by 4 hours"; "Equipping PE in Slot B " has a trailing space.
- 7.2.5, wrong placeholder captions copied from other figures: "The physical materials and tabletop interface" (after the opening paragraph), and "Paper draft of the Petri net" three times (after the three questions, after the patience paragraph, after the reaction and outcome paragraph).
- 7.2.6: the dream-branch placeholder also reads "The physical materials and tabletop interface".
- 7.4.1: "The same fixed view would later for future improvements allow hand-painted textures" → "In future versions, the same fixed view would also allow hand-painted textures".
- 7.4.1: "allowing also the descriptions and some interactions, environments and scenes to be suggested through text using the built Dialogue Narrative System" → "and the dialogue system (Section 7.3) can suggest descriptions, interactions and scenes in text".
- 7.4.1: "lighting, painterly environments, writing, mood, music, sound effects etc." → drop "etc." and end the list with "and sound".
- 7.4.4: the paragraphs after the "Main Dialogue/Interaction panel" and "Conversation Archive" placeholders start on the line right after the table, with no blank line. In Markdown, that can pull the paragraph into the table.

### Chapter 9

- Table 9.1.1: "ET - Build 1.5 to ET - Build 1.6" and "PT - Build 1.7" are spaced differently from "Build 2.7" elsewhere. For example: "ET Build 1.5" and "PT Build 1.7".
- 9.10, criterion 1: "the searching players reported traces to" reads as if players were searching for traces (redrafted in Drafted rewrites).
