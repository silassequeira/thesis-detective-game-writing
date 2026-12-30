# Future Improvements from the Old Drafts

Working material for revising Section 11.4. This is not a chapter. Part 1 is draft text, Part 2 shows where each item comes from, and Part 3 lists open points.

## Part 1. Draft Text

### Dialogue Coverage

The logic chains should keep growing from what players try to say. Further playtesting, recording each player's intention alongside the pair they presented, would show which questions, ranged evidence, and changes to the chains are still needed. Complete coverage is unlikely (Section 10.1.2), so the aim is to answer the lines of reasoning that recur across players and that the evidence can support. The chains could also be extended with branching dialogue paths.

### The Accusation

The three-step accusation should accept a wider range of evidence at each step, so that players can present a case without the author translating their intention. The requirement of four specific reports also needs further testing, in particular for a player who is ready to accuse Elara, or who obtained Kae's confession without the report on the August incident. The version of the motive step that needs no evidence is still incomplete. Developing it would let what the player established during the interrogations carry into the accusation.

### The Dream Sequence and the Second Layer

The dream should lead to new questions and dialogue options in the waking investigation, complicating or supporting the player's interpretation without proving it. The suspects and Captain Miller should be able to respond when the player raises what the dream suggested. Physical objects modeled in 3D, with interactions of their own, could make it clearer that the vials and the auto-injector can be used. The entity and its connection to Somnoryl-μ could also be explored further, while its motives and any wider conspiracy remain unrevealed.

### The Authored Case and the Evidence

Players could be allowed to dial the telephone numbers found in the reports and receive a response. Further reports could be added where playtests reveal recurring questions that the corpus cannot answer, including optional documents that the player must decide whether to request. A 3D reconstruction of the crime scene and the suspects' apartment would help keep distances and details consistent. It could also supply images and videos that the corpus lacks, such as the low-frame-rate surveillance footage of Elara.

### The Endings

Three parts of the authored resolution are not yet implemented: Elara's gradual devastation, her cold acceptance of Kae's conviction after learning of his deceptions, and Kae's reaction to the trace analysis. Other variants may be worth adding if playtesting supports them. The ending scene should also give a role to Officer Ruiz, Officer Buckley, and Rico, and finished illustrations should replace the placeholder outcome panels.

### Time and Balance

The 24-hour limit, the processing delays, and the cooldown lengths are provisional. Further playtesting should establish whether they create felt pressure, and whether reports that would arrive after the deadline should remain out of reach.

### Interface and Accessibility

Accessibility options should address both sight and reading: support for color-blind players, adjustable text size, voiced dialogue for all characters, and an option to have reports read aloud. The slip marker should describe the new information in a few words instead of showing an internal label. The folder limits and the effort required to equip evidence could be revisited if testing shows that they hinder reasoning.

### Audiovisual Presentation

The environments still need textures and final lighting. Character animations should be refined and tied more closely to narrative events. The evidence card art, some case images, the music, and the free 3D assets are placeholders to be replaced. The main menu could have audiovisual feedback of its own, and the introductory video would benefit from footage filmed for the case.

### Technical Foundations

The save system should be made reliable. The scripts, tooltips, and comments left over from replaced features should be refactored and optimized, including the data that defines the endings.

### Further Playtesting

Many of these choices can only be settled with more players. Further sessions should examine whether the authored questions support or steer players' interpretations, whether the accusation requirements work as intended, whether players find and use the dream, and whether social and time constraints lead them to investigate more meaningfully.

## Part 2. Sources

File codes: **SA** System Architecture, **ID** Interface Design, **VE** Visual Environments, **DP** Design Proposal, **ER** Early Design Rehearsals, **ND** Narrative Design, **NSD** Narrative System Design. Numbers are line numbers in the old drafts. The last column compares each item with the current Section 11.4.

| No. | Improvement | Where you said it | In 11.4? |
| --- | --- | --- | --- |
| 1 | More questions, ranged evidence, and chain changes from playtests | SA 234, 238; DP 69, 195, 199; NSD 546, 580 | Partly |
| 2 | Branching dialogue paths | SA 278 | No |
| 3 | Write the dialogue lines yourself, without AI assistance | NSD 561 | No |
| 4 | More accepted evidence in each accusation step | SA 605; NSD 395; ND 367 | No |
| 5 | Test and adjust the accusation gate | SA 591; ND 369 | Partly |
| 6 | Finish the motive step that needs no evidence | SA 609 | No |
| 7 | Elara's gradual devastation | ND 316 | Yes |
| 8 | Elara's cold acceptance of Kae's conviction | ND 381 | No |
| 9 | Kae's reaction to the trace analysis | ND 377 | No |
| 10 | Other ending variants | SA 499, 527; ND 363 | No |
| 11 | Ruiz, Buckley, and Rico in the ending scene | VE 135; ND 156 | No |
| 12 | Finished outcome panels | NSD 399 | No |
| 13 | Dream opens new waking questions | DP 282; ER 492 | Yes |
| 14 | Second layer can be discussed with suspects and Miller | ND 177 | Partly |
| 15 | 3D physical objects with their own interactions | ER 490 | Partly |
| 16 | Explore the entity further | ND 183 | No |
| 17 | Phone numbers the player can dial | NSD 172 | No |
| 18 | Further reports and optional documents | NSD 155, 165 | No |
| 19 | 3D crime scene and apartment, with new images and videos | ND 57 | No |
| 20 | Surveillance video of Elara | ND 168 | No |
| 21 | Balance the clock, delays, and cooldowns | SA 391, 558 | Partly |
| 22 | Decide what happens to reports due after the deadline | SA 562 | No |
| 23 | Color-blind support, voiced dialogue, reports read aloud | ID 175 | Yes |
| 24 | Text size (the question you answered raised 8px text) | ID 175 | No |
| 25 | Descriptive slip labels | ID 136 | No |
| 26 | Balance the friction of dragging and hotkeys | ID 40 | No |
| 27 | Folder limits | ID 92 | Partly |
| 28 | Textures and final lighting | VE 18 | No |
| 29 | Animations and flag-driven reactions | VE 168, 170 | No |
| 30 | Final evidence card art and case images | ID 88; SA 655 | No |
| 31 | Main menu audio or visual feedback | VE 36 | No |
| 32 | Film new footage for the introduction | VE 40 | No |
| 33 | Replace free 3D assets | NSD 593 | No |
| 34 | Replace placeholder music | SA 456 | No |
| 35 | Reliable save system | VE 38 | No |
| 36 | Refactor and optimize scripts | SA 527, 529 | No |
| 37 | More playtesting to validate the systems | SA 240, 591; DP 318; NSD 580 | Yes |

*Table X. Future improvements mentioned in the old drafts and their presence in Section 11.4.*

## Part 3. Open Points (not thesis text)

1. **Coverage.** SA 234 expects playtests to stabilize until almost all valid intentions are covered. Section 10.1.2 says full coverage is not a realistic goal. Part 1 follows Chapter 10.
2. **Two-player version.** Section 11.4.3 proposes one. Your note at ER 494 says co-op is not needed. Decide which position you hold.
3. **Patience meter.** Left out on purpose, since you argued against it (ER 485).
4. **Cut features, not promised.** You described these as dropped for scope but did not say you would restore them: threatening or shooting with the revolver, the self-injection death prompts, Buckley's bathroom remark, and the window observations of the riot (SA 353). The richer interrogation options, such as bluffing and lying, are in ER 450.
5. **Before submission, not future work.** The placeholder credits text (SA 586), the sound and music credits (SA 456), and the licensing check with your advisors (SA 568).
6. **Dialogue authorship (item 3).** Left out of Part 1 because it touches your AI use declaration. Add it only if you and your advisors want it in the conclusion.
7. **Scope of the search.** Only the seven files in *Context - Old Drafts with Notes* were gathered. Build status was spot-checked against Chapter 8, not against the Unity project.
8. **AI assistance.** Part 1 was drafted with AI assistance from your notes, so it falls under item 7 of the note in Section 3.6.2.
