

> These were the revisions that my thesis advisors suggested, the files that have (Revised) were adjusted based on their feedback. This was exported from google docs so there might be some formatting quirks, but my thesis advisors also adjusted the some of the formatting so it needs to be preserved. 
> 
> Files marked with (v1) were copied from this file.

# 

# 4\. Design Proposal

This chapter proposes a detective game in which player agency lies in constructing, testing, and revising interpretations of a case, and in the consequences those interpretations carry for the characters and the verdict, rather than in choosing between branching narrative paths. The proposal was developed into a prototype titled *Moonlight*, after the street name of the drug at the center of its case.

## 4.1 Concept Overview

The proposal grew from an interest in mysteries where an ordinary surface conceals a stranger layer that only some details reveal. *Twin Peaks* provided the model of a surreal layer beneath a realist investigation, communicated through dreams that hint at what cannot be stated directly. The first season of *Gravity Falls* showed how small, hidden details can point toward a larger mystery that is revealed only later. Among games, *Ace Attorney* and *L.A. Noire* each put evidence into action during dialogue, presenting it to characters to test what they say, which is the practice the Two-Slot Epistemic Interaction System builds on. *Disco Elysium* showed that a game centered on reading dialogue can be engaging, and contributed both its isometric presentation and the idea that the items a detective carries can open new options in conversation.

These influences led to a design question: how might an interactive investigation treat interpretation itself as a playable activity, and let the story answer to the interpretation the player commits to? Detective games commonly ask players to search environments, collect evidence, question characters, and reconstruct events. Dream sequences are often used to communicate psychological states, memories, or surreal information. The project explores what happens when both are brought into one investigative structure: factual, indexical evidence in the waking world, alongside symbolic and affective material in a dream.

### 4.1.1 The Design Problem: Automated Deduction

The design problem the project addresses is automated deduction: the player performs the actions associated with investigation, while the game performs most of the interpretive work that turns information into knowledge. The problem is identified in the literature reviewed in Chapter 2: that many detective games ask the player only to trigger the next step while the detective solves the case (Larsen & Schoenau-Fog, 2020); that they rely on "combination lock" designs in which the player must find the one input the game expects (Ingold, 2019); and that even ambitious games can remove deduction as a meaningful action, leaving the mystery unsolvable until the narrative allows it (Alborov, 2015; Section 2.5.4).

The problem appears when clues have predetermined meanings, when the protagonist explains their significance automatically, when progression depends on selecting an expected dialogue option, or when the structure of the game reveals the correct interpretation before the player has formed one. Under these conditions, a player can take part in an investigation without ever being responsible for building and testing a theory.

The proposal therefore moves investigative agency toward interpretation. The player must decide which information is relevant, which pieces of evidence can be meaningfully related, which questions those relations support, when more information is worth pursuing, and when a theory is supported well enough to justify an accusation. Agency is distributed across a sequence of investigative decisions rather than concentrated in explicit narrative branches.

### 4.1.2 Epistemic and Dramatic Agency

The proposal combines two kinds of agency. Epistemic agency is the capacity to take an active, responsible role in forming questions, seeking and evaluating evidence, constructing interpretations, revising beliefs and shaping the conditions under which knowledge is produced. Dramatic agency is the experience of taking action within a story and perceiving that action as meaningful, intelligible, and consequential (Laurel, 2014; Murray, 1997; Section 2.1). Here it covers what the player's conclusions do to the story: how the suspects respond under questioning, how far each one's arc develops, and the verdict that decides their fates.

The knowledge-based detective games discussed in Section 2.6.2 concentrate on the first. In *Return of the Obra Dinn*, *Her Story*, *Telling Lies*, and *Outer Wilds*, the player transforms their own knowledge, but the story they uncover is largely complete before they arrive, and understanding it does not change it. Games built on branching choices offer the opposite: the player changes the course of the story, but by selecting among options rather than by arguing for a conclusion. This proposal couples the two. In Ryan's (2013) terms, it joins an epistemic narrative, centered on the transformation of the player's knowledge, to an ontic one, centered on the transformation of characters and their world. The story of the crime remains fixed, but the story of the investigation responds to the player (Section 2.6), and its consequences can be reached only through epistemic work. A suspect yields because the player pressed the right contradiction with the right evidence; a verdict is delivered because the player built and defended the case behind it. Dramatic agency is earned through epistemic agency rather than offered beside it.

The player's freedom is allocated across four dimensions. Evidential and temporal freedom are exercised mainly over knowledge; interrogative and interpretive freedom are where knowledge turns into dramatic consequence:

1. **Evidential freedom:** choosing which documents, objects, and reports to examine and request. 
2. **Interrogative freedom:** choosing which evidence to present, and in which mode, to test a hypothesis against a suspect's resistance. Pressing a suspect far enough can also make them yield, which changes their arc and what the rest of the case can draw on. 
3. **Temporal freedom:** choosing when an investigation is sufficient and when to commit to an accusation under limited time. 
4. **Interpretive freedom:** choosing which defensible theory to present, and with it whom to convict: one suspect, the other, or both. The theory the player commits to is also the verdict the story carries out, so the choice carries both epistemic and moral weight.

The design restricts the player in equally deliberate ways. The past events of the crime are fixed, the lines of questioning are limited to authored lines of reasoning, and accusations unsupported by evidence are rejected. Agency is therefore neither branching choice nor unconstrained freedom: the player cannot reach any conclusion at all, because the interaction space is bounded by an authored corpus of evidence and the logic of the arguments it can support (Section 4.1.4).

### 4.1.3 A Bounded Interaction Model

The proposal does not attempt to simulate unrestricted human reasoning or to remove authorial control. It proposes a bounded model with three concrete boundaries:

* **The corpus boundary.** The investigation draws on a finite, authored pool of evidence, not an open database. What each item yields depends on how the player reads it, but no evidence exists beyond what the case provides. 
* **The interaction boundary.** The player neither types freely nor clicks a generic "ask about the crime" button. Every interaction is framed by one or two items in the slots, within the context of the line of argument the player is pursuing. 
* **The institutional boundary.** The final accusation is bounded by what the evidence can support. The captain who hears the case will not accept an accusation the player cannot back with evidence.

Within these boundaries, the system never declares a hypothesis correct or incorrect. Because the captain accepts any accusation the evidence can defend while leaving room for competing interpretations, the moral and epistemic weight of the verdict rests on the player, who must commit to the interpretation they are able to live with.

### 4.1.4 The Neo-Aristotelian Frame

The proposal adopts the neo-Aristotelian model of interactive drama introduced in Section 2.1, in which dramatic agency arises from a balance between formal constraints from above and material constraints from below (Laurel, 2014; Mateas & Stern, 2004). In this project, the balance is reconfigured for an epistemic narrative:

* **Material affordances (from below):** the Two-Slot Epistemic Interaction System and the evidence corpus give the player the means to build conversational hypotheses by selecting and presenting pairs of evidence. 
* **Formal constraints (from above):** character patience, the cost of time, and the rules of each line of argument govern how suspects yield or resist, narrowing the space of dramatic probability toward a resolution without the system ever revealing an objective truth.

Because the player's conclusions shape the suspects' arcs and the verdict, the player also becomes a partial source of formal causation, as Laurel (2014) describes for interactive drama: the plot the story resolves into is the case the player made. The formal constraints keep that resolution dramatically probable; they do not decide it in advance.

### 4.1.5 Research Questions

The proposal addresses the three research questions set out in Chapter 1:

* **RQ1.** How can an interactive detective game shift player agency from discovering pre-authored deductions toward actively constructing, testing, and committing to an interpretation of incomplete evidence, and let that commitment carry consequences for the characters and the outcome of the story? 
* **RQ2.** How can a symbolic dream space be connected to indexical waking investigation, and what conditions determine whether players use it for theory-building rather than treating it as an atmospheric interlude? 
* **RQ3.** How do social friction (character patience) and temporal constraint (the Window of Opportunity) influence investigative strategy and force commitment to an interpretation under uncertainty?

## 4.2 Core Design Systems

Five interconnected systems operationalize epistemic agency and connect it to dramatic consequence: the Multi-Item Clue System, the Two-Slot Epistemic Interaction System, the Patience System, the Window of Opportunity, and the Dream Sequence. Rather than locating agency in dialogue choices, they distribute it across discovering, selecting, combining, presenting, delaying, and reinterpreting information. The aim is not an infinite number of paths, but an investigation the player experiences as an active process of interpretation: considering what a clue means, how it relates to other information, when and to whom it should be presented, and whether a current interpretation is well enough supported. The systems move the player from someone who retrieves information to someone who constructs provisional knowledge and acts on it.

The systems depend on one another (Figure X). Evidence is the material every other system works with. The two slots are the single gesture through which that material is put to use. Patience and the Window of Opportunity attach social and temporal costs to the gesture, and the Dream Sequence offers a different kind of material that can change how the waking evidence is read.

*\[Figure X — How the five systems depend on one another.\]*

### 4.2.1 Multi-Item Clue System

Evidence in this proposal is not only an inventory object or a single-use key that unlocks the next predetermined event. A clue is an epistemic object: something that can be collected, read, inspected, organized, compared, presented in dialogue, or used to obtain further information, depending on the context. It can play four roles at once:

* a **physical item** that can be carried, handled, and used as a tool; 
* **dialogue evidence** presented to characters to draw out a response; 
* a **conceptual clue** that contributes to building a theory; 
* a **social lever** that changes a character's behavior, opens access, or creates an opportunity.

The vials of Somnoryl-μ in the case show all four. They are a physical object that can be handled and, paired with the right tool, used to force a door open. They can be presented to either suspect to inquire about the drug or to confront them with it. Read closely, they are a conceptual clue: one vial holds about twice as much of the substance as the other, which bears on who took the larger dose. And they are a lever, because they open the possibility of entering the Dream Sequence.

The system is informed by indexical storytelling, in which evidence is a trace that points toward an absent event rather than revealing its meaning (Fernández-Vara, 2011; Section 2.6.1). A report, an object, an image, or a testimony does not tell the player what happened. It invites the player to ask what it implies, which other traces it relates to, and which interpretation it supports. The meaning of a clue is not fixed when it is acquired; it emerges from the relations the player builds around it. The system makes the move from trace to hypothesis part of play.

### 4.2.2 Two-Slot Epistemic Interaction System

The Two-Slot Epistemic Interaction System is the main structure through which the player expresses an investigative interpretation. Before questioning or confronting a character, or using certain investigative systems, the player equips one or two pieces of evidence. The selection communicates what the player considers relevant at that moment.

The two slots are a small, accessible language of evidential relation rather than an inventory-management feature. One item expresses a direct inquiry about a clue; two items can express a comparison, contradiction, association, suspicion, or possible causal relation. A player might, for example, present a testimony alongside a forensic report to ask whether the two accounts can both be true.

**Why two slots.** The number follows the physical act it represents. In an interrogation, a detective holds a report or a photograph in one hand and perhaps another in the other hand, and puts them on the table. Slot A is the left hand and Slot B the right. Two items are enough to express a relation, and the limit is easy to understand without explanation. It is what Laurel (2014) calls an intrinsic constraint: like a character who can carry only what two hands allow, it belongs to the fiction rather than announcing itself as a rule (Section 2.5.1).

**How it differs from existing mechanics.** The system builds on the contradiction mechanics discussed in Sections 2.6.3 and 2.6.4 but departs from them in two ways:

* In *Ace Attorney*, the player presents a single item against a single line of testimony during cross-examination, a reactive, one-to-one lock-and-key structure. The two-slot system is proactive and relational: the player frames a proposal from up to two items before engaging a character, and the proposal can open several lines of reasoning. 
* In *Ace Attorney Investigations: Miles Edgeworth*, the Logic mechanic asks the player to connect two thoughts in an internal menu, and a valid connection produces a new, confirmed fact. The two-slot system moves pairing out of the detective's head and into the world. A pair surfaces questions that must be tested against a suspect's resistance, and nothing confirms whether the inference behind it is true.

The system can therefore express things these mechanics cannot: a relation between two traces rather than a single check; the same pair as gentle Inquiry or as accusatory Confrontation; a single verb used across dialogue, doors, the request of new reports, and entry into the dream; and an evaluation of local relevance rather than of correctness.

The system also requires what Aarseth (1997) calls nontrivial effort. The player does not simply receive the investigation; they must retrieve, review, select, and present evidence, and test its relevance in a particular situation. Investigation becomes less like completing a checklist and more like building and revising a working theory.

**What the system recognizes.** The system evaluates only whether a pair of evidence forms an authored, relevant argument in the current context. It does not evaluate whether the player's overall theory is true, and it has no access to what the player is thinking. It provides a vocabulary, in the form of the questions a pair surfaces, while the work of combining the clues into an inference remains with the player. It cannot anticipate every inference. It aims instead to satisfy the player's intention within a given context, to answer even partly the questions the player could not ask, and to redirect proposals that do not fit the line of argument in progress.

When a player forms a reasonable interpretation that the author did not anticipate, the response depends on the evidence. If the interpretation is supported by evidence, it is a gap in the authored coverage, and the author should add it; the design assumes such gaps are found and closed through playtesting. If it is not supported, the system's responses redirect the player to review the evidence and build a more defensible interpretation.

### 4.2.3 Patience System

The Patience System gives the investigation social consequences. In many detective games, characters are information dispensers: the player can ask every available question, test every option, and exhaust a conversation at no cost. In this proposal, access to information depends not only on investigative effort and theory-building but also on each character's willingness to engage, shaped by their place in the narrative.

Each major character has a limited amount of patience. It is spent only when the player commits to a line of argument and then fails to support it, by presenting evidence that does not fit the argument in progress. Examining or equipping evidence outside a line of argument costs nothing. The social cost therefore attaches to arguing badly, not to looking. When patience runs out, the character stops cooperating for a while, and the player must wait before returning.

The player perceives a weakening position through the characters themselves rather than through a meter. Answers become evasive, the character breaks off the exchange, the player loses time waiting to resume, and repeated pressure brings the captain to warn the detective or, eventually, to demand that the case be presented at once. The purpose is not to punish failure but to make it meaningful. A failed confrontation can reveal that a theory is not yet grounded, that evidence has been misread, or that another route must be pursued first.

The system draws on two principles of *Disco Elysium* discussed in Section 2.5.4: social reactivity, in which characters respond to the player's conduct rather than serving as neutral menus, and failure as narrative content, in which a failed interaction opens a new direction rather than ending play. It departs from *Disco Elysium* by removing dice rolls, skill values, and automated skill checks. No statistic solves a clue for the player; all the synthesis is theirs.

### 4.2.4 Window of Opportunity: A Kairos Mechanic

The Window of Opportunity makes time an investigative and interpretive condition. Conventional game timers measure quantitative time, *chronos*. This mechanic is built around *kairos*, the opportune and consequential moment for action (Sipiora & Baumlin, 2002). The player may hold a clue without yet being ready to use it well. A character may be unavailable, a line of reasoning may still lack support, a requested report may still be processing, or an earlier interaction may have exhausted a character's patience. The relevant question is not only "What evidence do I have?" but also "Is this the right moment to act on it?"

Time in this proposal is an epistemic currency bounded by an institutional countdown. The countdown is the outer container: a deadline by which the captain expects the case to be presented. Within it, time is spent deliberately: waiting for a delayed report, recovering from a damaged conversation, or exploring at the cost of hours that could have bought something else. The main choice is not how to beat the clock, but which leads are worth the time they cost.

The mechanic builds on two lines of the State of the Art. *Deadline* (Section 2.2.4) showed how a strict time limit and events tied to specific moments create temporal agency in a detective game. The knowledge-based games of Section 2.6.2 replace physical obstacles with epistemic ones: in *Outer Wilds*, progress depends on what the player has understood; in *Her Story* and *Telling Lies*, on the questions the player thinks to ask; in *Return of the Obra Dinn*, on deductions the player commits to. In this proposal, too, the obstacle is often an epistemic threshold rather than a locked door: a lack of context, an unrecognized opportunity, or an interpretation not yet supported. The Window of Opportunity couples that threshold to time, so the player needs not only the clue but also the readiness to use it before the window closes.

### 4.2.5 Dream Sequence

The Dream Sequence introduces an alternative mode of investigation based on symbolic and affective interpretation. The waking investigation deals in physical traces, testimonies, documents, access, and contradiction. The dream offers a different epistemic space, governed by symbolic/dream logic: images, atmosphere, memory, and symbolic relations that factual evidence alone cannot reach.

The dream is not a passive cutscene or an atmospheric interruption. It is a navigable and interpretable space in which the player must still explore, notice, associate, and form an understanding of what is represented. What changes is the object of investigation: from the reconstruction of external events to the interpretation of symbolic messages. The dream never supplies proof. Its role is to suggest, and to complicate or support the interpretation the player builds while awake.

The design draws on three works discussed in Section 2.6.5:

* ***Yume Nikki*** strips away dialogue and explicit plot, so that navigating a space becomes the act of reading its symbolic motifs. 
* ***Alan Wake*** uses recurring motifs and environmental symbolism that follow dream logic rather than forensic logic, opening lines of inquiry without resolving them. 
* ***Max Payne*** uses drug-induced nightmares that distort the space and the player's control to convey a psychological state; the Dream Sequence similarly frames Somnoryl-μ as a substance whose altered state hints at an unconscious, symbolic layer of the case.

Entering the dream is optional and carries a cost. It is open to players who see the drug, altered consciousness, or a suspect's state as relevant to their theory, and its value depends on how they connect what they find there back to the waking evidence.

## 4.3 Expected Contributions

The proposal is a set of design ideas that require testing. It aims to contribute to interactive narrative design in five ways, each worded according to how far the thesis carries it, from proposal to implementation and evaluation:

1. **A framework for epistemic agency.** The thesis *proposes* a framework that distributes player agency across the construction, testing, and revision of interpretations, bounded by corpus, interaction, and institution, in which the story's consequences follow from that interpretive work (Section 4.1). 
2. **An alternative to automated deduction.** The thesis *implements and evaluates* an interaction model that requires players to combine evidence and commit to an interpretation themselves, as an alternative to automated deduction and to progression driven by quest markers (Chapters 7–9). 
3. **Social and temporal constraints as investigative tools.** The thesis *examines* whether character patience and a limited window of time shape investigative strategy and force commitment under uncertainty within a bounded narrative (RQ3). 
4. **Symbolic and indexical investigation together.** The thesis *examines* how a symbolic dream space can be connected to an indexical investigation, and under what conditions players use it to build theories (RQ2). 
5. **Authoring fragmented evidence for multiple readings.** The thesis *examines* how a fragmented corpus of indexical traces can be authored to support different interpretations and styles of investigation, and whether doing so increases perceived agency.

By treating mystery as the structural foundation of agency rather than as narrative content, the project seeks to show how cognitive work and emotional engagement can combine in interactive experiences that are both meaningful and intellectually demanding.

## 4.4 Evaluation Criteria

To keep the evaluation honest, this section states explicitly the conditions under which the core proposition would be judged not to have worked. The analysis in Chapter 9 would count against the proposition if it showed that:

1. **Players did not experience the deductions as their own.** Players felt that their investigative decisions were made by the game rather than by their own reasoning, for example if they relied on trying pairs of evidence until something appeared rather than forming hypotheses. 
2. **The dream played no part in interpretation.** Players showed no curiosity about the Dream Sequence, or the prototype's affordances were not enough for them to engage with it, so that it produced no observations relevant to their theories. 
3. **Interpretation converged on a single reading.** Players consistently formed the same interpretation, and the resolution felt fixed to a single outcome. 
4. **Conclusions did not feel consequential.** Players felt that the suspects' responses and the ending were detached from the case they had built, so that the verdict read as a reward for finishing rather than as the consequence of their accusation. 
5. **The constraints did not shape investigation.** Social and temporal constraints were not felt, or did not lead players toward more deliberate and meaningful lines of investigation.

These criteria are qualitative. Confirming the proposition fully would require many more sessions than a thesis can provide; the aim is to identify whether patterns in the playtests support it, contradict it, or leave it unresolved.

# 

# 5\. Narrative Design: The Authored Case Model

This chapter presents the complete designer-facing model of the case that the player investigates. In Laurel's (2014) terms, this model is the formal cause of the experience: the authored whole that exists before play begins and from which every report, testimony, and character reaction is derived.

## 5.1 Chapter Purpose

Laurel (2014) describes formal causation as flowing downward through six qualitative elements: action, character, thought, language, pattern, and enactment. The case model follows that sequence. The crime defines the suspects. Their motivations determine what they conceal, and their concealment shapes what they say. Their statements and the physical traces of the crime form the patterns the player can test, and the rooms, documents, and interfaces enact those patterns. Table X maps each element to the part of the case that carries it.

| Element       | In the authored case                                                                                                                                     | Section          |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| Action (plot) | The crime, its concealment, and the investigation that follows                                                                                           | 5.2, 5.4         |
| Character     | Stoker, Miller, Elara, Kae, and the supporting cast, each defined by what they know and what they protect                                                | 5.3              |
| Thought       | The motivations, impairments, and hidden goals that govern disclosure: Elara's memory gap, Kae's protective deception, Miller's institutional pragmatism | 5.3, 5.4.4       |
| Language      | The evidence reports, statements, and dialogue through which the case is expressed                                                                       | 5.2, 5.4.5       |
| Pattern       | The relations between documents and testimonies that form testable hypotheses                                                                            | 5.4.5, 5.4.6     |
| Enactment     | The material presentation of the case to the player                                                                                                      | Chapters 6 and 8 |

*Table X. Laurel's six elements in the authored case.*

Formal cause does not prescribe a single sequence of discoveries. It defines a field of competing possibilities in which several interpretations can become plausible, and it fixes what each character can and cannot do within that field. Chapter 7 describes how this static model was translated into runtime rules, which the neo-Aristotelian framework calls formal constraints from above (Mateas & Stern, 2004), balanced against the material affordances of the Two-Slot Epistemic Interaction System.

The player never receives the model whole. They encounter it in fragments: police reports, photographs, physical traces, testimony, and character reactions. Presenting the full model here gives the reader the ground truth against which the player behavior reported in later chapters can be interpreted.

## 5.2 The Authored Case

The authored case is a single homicide. On the night of 12 October 2013, Arthur Penhaligon was shot once in the forehead in an alley behind Wharf Street. Two suspects are in custody, and the original investigation was left unfinished.

### 5.2.1 Origins and Scope

The narrative began as a wider mystery set in a small town (Figure X). A private detective investigated the disappearance of a young woman across several locations and a cast of interactable residents. Dream sequences explored the characters' traumas, including the detective's own repressed memory. That scope exceeded what a single developer could implement, test, and analyze within the thesis timeline, so the project was rebuilt around a bounded homicide in one police precinct, with fewer characters and a contained evidence corpus. The original proposal is documented in Appendix X.

| |
| ----- |
| |
| *\[Figure X — Concept art of the dream environment (left) and the small town (right) from the original proposal.\]* |

The reduction kept the elements the research depends on: the Two-Slot Epistemic Interaction System, the Inquiry and Confrontation modes, evidence with several simultaneous functions, the organization of evidence into folders, social resistance, the time constraint, the optional Dream Sequence, and the commitment to several defensible interpretations. The missing-person premise also survives inside the fiction, as the archived Mirror Lake file (Case 19\) that Detective Thorne gathered before his resignation (Section 5.2.9).

### 5.2.2 Setting and Situation

The case takes place in Gallow's Creek, a deteriorating neighborhood of the fictional city of Oakhaven, under the jurisdiction of the Oakhaven Central Police Department's Fourth District. The victim, Arthur Penhaligon (Figure X), was 42 years old, a night shift supervisor at the city's transit authority, married, and the father of two children. His background profile records no criminal history, no debts, and no known enemies (E22R).

| |
| ----- |
| |
| *\[Figure X — Arthur Concept Art.\]* |

*Each document is cited by its evidence identifier (for example, E8R for Meredith Gable's witness statement), and the complete evidence corpus is reproduced in Appendix X.*

Detective Elias "Dutch" Thorne led the initial investigation between 12 and 15 October and oversaw the arrests of both suspects. On 18 October, he resigned without explanation, leaving an incomplete file and several forensic requests that were never submitted. On 26 October, Captain Miller Turner assigned the case to Detective Julian Hammond Stoker, the character the player controls (MEMO).

| |
| ----- |
| |
| *\[Figure X — Photographs: crime scene (E18), Elara's feet (E4-C), the two surveillance stills (E10, E10-B), the footprints (E21), the map (MAP), and the portraits (PE, PK, PA).\]* |

| |
| ----- |
| |
| *\[Figure X — Physical evidence: the revolver (E1), the projectile (E2), the hoodie (E3), the Somnoryl-μ vials (E15), Elara's prescription vial (E13), the wallet (E17), and Thorne's note (TN)\]* |

The case reaches the player as documents, photographs, and physical evidence. Figure X shows the photographs in the case file, and Figure X shows the physical evidence. The complete corpus, including every report, is reproduced in Appendix X.

### 5.2.3 Elara, Kae, and Somnoryl-μ

Elara Vance and Kaelen "Kae" Ward (Figure X) began their relationship two years before the murder, each carrying significant personal difficulties. Elara, 26, works as a cashier at a local market. She has a fragile relationship with her family, a pattern of emotional dependency on troubled partners, and a long history of treatment for depression and anxiety that she had largely abandoned by the time of the murder (E13R). Kae, 28, grew up in instability and learned to approach the world as hostile and unsafe. He has prior convictions for robbery and car theft, completed his parole in July 2013, and is unemployed (E11R, ARK).

| |
| ----- |
| |
| *\[Figure X — Concept art of Kaelen (left) and Elara (right).\]* |

Shortly after they began dating, Kae introduced Elara to Somnoryl-μ, a withdrawn experimental compound sold on the street as "Moon" or "Moonlight" (X2), the name that gives the prototype its title (Figure X). The substance sedates the user and produces vivid, emotionally charged dreams that feel indistinguishable from waking experience, while impairing the formation of short-term memory (X2, N1). Its physical withdrawal is mild compared with that of classical opioids, but its pull on the user is strong. For Elara, the drug became an escape from a waking world she experienced as painful and difficult to control. Her attachment to it was tied not only to dependence but to the emotional relief it provided.

Over time, Kae's relationship with the substance changed. He lost the ability to experience the dreams as pleasurable and took smaller doses only to avoid withdrawal. He kept buying the drug because he believed Elara still needed it, obtaining it on credit from a dealer, Marco Rico, while his debt grew. Having lost his employment, he returned to street robbery to pay Rico, settling part of the debt with stolen jewelry (L1). Elara knew of his criminal past but not of his unemployment or his return to crime.

### 5.2.4 The Firearm and the August Incident

As his debt grew and crime increased around the building, Kae acquired a Taurus 905 revolver with its serial number ground off from an associate of Rico (E1R; Figure X). He hid it beneath a loosened floorboard under the bedroom window and never told Elara that it existed.

| |
| ----- |
| |
| *\[Figure X — Taurus 905 (left) and Somnoryl-μ (right).\]* |

On 18 August 2013, at about 19:30, Kae attempted to pick Arthur's pocket as Arthur walked home from the bus stop near Grant Alley. Arthur spun around and shouted. Kae, hooded and with the lower half of his face covered, shoved him against a wall and fled down the alley. No weapon was displayed and no witness came forward. Arthur reported the incident the next day, and it was logged as an attempted theft with no suspect identified (E9R).

In the authored model, this encounter is a coincidence. Arthur was one of several people Kae targeted along the same corridor, and the August incident has no causal connection to the murder. The coincidence is designed to make Kae appear guilty. A careful reader of the robbery pattern, however, finds that Kae's method is to approach from behind, use minimal force, and flee at the first resistance, and that no firearm was ever displayed in the series (E11R, F1). A fatal shooting with nothing stolen breaks that pattern.

### 5.2.5 The Night of the Murder

Elara was not scheduled to work on Saturday, 12 October; she had requested the weekend off a month earlier (E23R). That evening, both suspects injected Somnoryl-μ before falling asleep. Kae's dose took effect earlier and wore off sooner; Elara's was heavier and peaked later, covering the whole window in which Arthur died (E7R, E15R).

While Kae slept, Elara rose in a somnambulistic state. She retrieved the hidden revolver, put on a dark hoodie the couple shared, and left the apartment barefoot in the rain. Arthur had finished his shift at 22:00 and, following his regular routine, was walking from the bus stop toward his car parked at 1812 Wharf Street (E22R).

| |
| ----- |
| |
| *\[Figure X — Map of the Crime Scene\]* |

In the alley (Figure X), Arthur noticed someone following him and turned to find Elara aiming a revolver at him without any visible emotion. Terrified, he lowered his posture, and before he could speak she shot him once in the forehead from about one meter away (E2R, E16R). His lowered posture reconciles the slight downward trajectory recorded in the autopsy with a shooter 13 cm shorter than the victim. That detail is deliberately left open to competing arguments about which suspect's height fits the shot. Nothing was taken: Arthur's wallet (Figure X), with \$87 inside, remained in his pocket, and his body showed no sign of a struggle (E16R, E17R).

| |
| ----- |
| ** |
| *\[Figure X —E17 Wallet (Left) , Contents Inside (Right)\]* |

At about 22:15, Meredith Gable, an elderly resident of a neighboring building, heard a loud crack and looked out of her kitchen window. She saw a single figure in a dark, soaked hoodie standing over the body. The figure was barefoot, and then walked away toward the south end of the alley. Because of the darkness, the rain, and the distance, she could not see a face or tell whether the figure was a man or a woman. She called 911 at 22:17 (E8R, E8-A). At 22:19, a low-resolution maintenance camera south of the scene recorded a blurred human form moving south (E10R). The first police unit arrived at 22:23.

Elara walked back to the apartment with the same slow, mechanical gait. Kae had woken as his dose wore off, found her gone, and waited. She returned soaked, barefoot, and unresponsive, carrying his revolver, and went back to bed without offering any account of where she had been. Hearing sirens outside, Kae understood that something serious had happened. Rather than call the police or wake Elara, he returned the revolver to its hiding place and put the wet hoodie in the laundry basket. Even without knowing what had happened outside, he recognized that the weapon could link one or both of them to a major crime. His fear turned his knowledge into active concealment.

### 5.2.6 Kae's First Deception and the Arrests

At 05:15 the next morning, officers conducting door-to-door inquiries knocked on the couple's door. Kae stepped into the corridor and closed the door behind him. He told the officers he had been watching television all evening and had heard nothing, and that Elara was asleep because she had to work early that morning (E19R). Both claims were false, and the second is contradicted by her employment record (E23R). The officers noted his nervousness, but his account kept them out of the apartment.

Before the police returned, Kae asked Elara whether she remembered anything from the night. She misunderstood the question and described a pleasant dream. She had no memory of leaving the apartment, walking barefoot in the rain, or carrying a gun. Kae took her lack of memory as evidence that she had fired the shot while impaired, without awareness or intent. Blaming himself for bringing the weapon and the drug into their lives, he resolved to keep her from being charged.

Between 06:45 and 07:10, officers executed a search warrant. They recovered the revolver from beneath the floorboard, which showed fresh pry marks, along with the two vials of Somnoryl-μ, Elara's unused prescription, and the wet hoodie (E1R, E15R, E13R, E3R). Both suspects were arrested at 07:25 (ARE, ARK). Elara was still barefoot, her feet cut and cold (E4R). Ballistics later confirmed that the revolver fired the fatal bullet (E2R). Each suspect is tied to the crime by a different set of evidence, and the two sets support competing interpretations of responsibility.

### 

### 5.2.7 Timeline of Events

Image X, documents the whole timeline of events that can be established from the reports and Table X lists the authored events in chronological order, with the document that records each one. Events marked "authored" exist only in the designer's model; no document in the corpus records them, and the player can only infer them.

| |
| ----- |
| |
| *\[Figure X — Diagram of the Timeline\]* |

| Date and time | Event | Source |
| :---: | :---: | :---: |
| 18 Aug 2013, \~19:30 | Kae's attempted pickpocketing of Arthur near Grant Alley | E9R |
| 10 Oct, 14:00–20:00 | Elara's last shift before the murder | E23R |
| 12 Oct, evening | Both suspects take Somnoryl-μ; Kae's effect peaks \~19:00–22:00, Elara's \~21:00–01:00 | E7R |
| 12 Oct, before 22:15 | Elara leaves the apartment with the revolver | Authored |
| 12 Oct, 22:00 | Arthur ends his shift and travels to Wharf Street | E22R |
| 12 Oct, \~22:15 | The shot; Meredith Gable sees the barefoot figure | E8R |
| 12 Oct, 22:17 | 911 call | E8-A |
| 12 Oct, 22:19 | Camera records a blurred figure moving south | E10R |
| 12 Oct, 22:23 | First unit arrives; Arthur pronounced dead at 22:29 | IR |
| 12 Oct, after 22:20 | Elara returns; Kae hides the revolver and the hoodie | Authored |
| 13 Oct, 01:30 | Anonymous call reporting "two shapes" in the alley | E14R |
| 13 Oct, 05:15 | Kae's doorway interview | E19R |
| 13 Oct, 05:15–06:45 | Kae questions Elara about the night | Authored |
| 13 Oct, 06:45–07:10 | Search warrant executed | E1R, E3R, E13R, E15R |
| 13 Oct, 07:25 | Both suspects arrested | ARE, ARK |
| 18 Oct | Thorne resigns | MEMO |
| 26 Oct | Stoker is assigned the case; play begins | MEMO |

*Table X. Timeline of the authored events. The times of death recorded in the corpus span 21:30–23:30 (E7R, E16R).*

### 5.2.8 The First Layer: The Complete Account

The authored model contains two separable layers of explanation. The first is the grounded murder case, which carries the moral tension that every legal verdict must address.

Within this layer, Elara shot Arthur Penhaligon. She acted while severely impaired by Somnoryl-μ, in an altered state that compromised her perception and erased her memory of the act. Kae did not commit the murder, but his actions created the conditions that made it possible. He bought an illegal weapon and hid it from Elara, returned to street crime, accumulated drug debt, and sustained their shared dependency. After finding Elara in a disturbed state, he concealed the weapon and lied to the police. His protective behavior implicates him legally and morally even though he did not fire the shot.

This distinction between direct physical action and indirect responsibility is the central moral tension of the case. Elara is responsible for the act of killing Arthur, yet her capacity to understand and control that act was severely compromised. Kae did not kill Arthur, yet his reckless choices and his concealment enabled the crime. The case therefore cannot be reduced to an opposition between an innocent suspect and a guilty one.

Players can resolve this layer fully by examining the reports and photographs and by questioning the suspects. Under sufficient pressure, Kae's own knowledge of the night can be partly drawn out of him: he admits that he invented Elara's alibi because she came home terrified, impaired, and with her feet cut. He stops short of saying that she returned with the revolver and falls back on his false confession, so this admission is as far as his testimony goes. A player who never engages with the second layer can reach any of the verdicts in Section 5.5 using this evidence alone.

The first layer leaves one question deliberately open: how Elara found a weapon she did not know existed. No document answers it. The question is the authored point of entry into the second layer.

### 

### 5.2.9 The Second Layer

The second layer addresses three questions the first leaves open: how Elara found the hidden revolver, why she was the one who acted, and why Thorne resigned. It operates through symbolic/dream logic rather than indexical proof, and it is intentionally underdetermined. It is designed to sustain interpretation and discussion after play rather than to be resolved.

In the optional Dream Sequence, the player encounters a nihilistic entity that enters the consciousness of people who take Somnoryl-μ. It speaks in riddles:

> "You wanted the truth, but as you can see, it's nothing but pure darkness. We are merely vessels for our minds and our senses to perceive something, an illusion, because it's so paradoxical to be existing here that we try our hardest to be anywhere but here."

The line echoes the note Thorne left behind, in which he writes that he would rather be anywhere else (TN). Recognizing the echo is meant to lead the player toward the older, closed missing-person file among Thorne's archived materials (Case 19), suggesting that Elara's case belongs to a recurring pattern. A restricted clinical memorandum on the drug records a further anomaly: a small number of long-term users reported convergent dreams with identical spaces and shared symbolic figures (N1).

Within the designer's complete model, the entity chose Elara because her natural predisposition to sleepwalking, combined with the unusually heavy dose she took that night, made her body susceptible to control during sleep. It found the hidden revolver by reaching into Kae's dreams, and it directed the shooting without leaving physical traces. Once a person has taken Somnoryl-μ, the entity retains access to them during sleep, so they never feel fully rested even after they stop using the drug. Thorne resigned because he had uncovered fragments of this phenomenon and understood that it could never be explained or prosecuted within institutional procedure.

The entity's motives are deliberately withheld. The case establishes only that it can enter a person's consciousness through their dreams. Whether it seeks chaos or is experimenting with human minds is left to the player's interpretation, and the case reveals nothing beyond that point.

The second layer is carried by a small set of materials: the police and clinical briefs on Somnoryl-μ (X2, N1), the vials that give access to the Dream Sequence (E15), the surveillance still of the slow-moving figure (E10), Thorne's note (TN), and Thorne's archive, including the Mirror Lake file (Case 19). Pursuing it is optional and does not change the available verdicts. Nor can it serve as evidence before Miller, whose institutional standard admits only what can be documented. Its function is to give the observant player an interpretive frame that connects the murder to something larger than either suspect.

## 

## 5.3 The Knowledge Structure

No character in the case holds the whole truth. Knowledge is distributed so that the investigation cannot be resolved through any single authoritative testimony.

### 5.3.1 Character Positions

Each character enters the investigation with an identity, motivations, relationships, and limitations that govern which actions and disclosures are dramatically plausible.

| |
| ----- |
| |
| *\[Figure X — Concept art of Captain Miller Turner (left) and Detective Julian Hammond Stoker (right).\]* |

**Detective Julian Hammond Stoker** is the player character (Figure X). A relatively junior homicide detective in the Major Crimes Unit, he was transferred to Oakhaven Central after solving a series of rural murders. He stands between two models of investigative work: strict institutional procedure and independent interpretation. Captain Miller is evaluating whether Stoker can handle a major homicide, so Stoker's professional standing is directly at stake.

**Captain Miller Turner** is the commanding officer of the Fourth District precinct and Stoker's superior and evaluator. He represents institutional procedure. For Miller, a successful investigation produces an identifiable suspect, defensible evidence, and a closed file. He disregards emotional complexity, psychological trauma, and broader social causes unless they can be translated into a prosecutable charge. He is the institutional standard against which the player's theory is tested.

**Elara Vance** is emotionally fragile, traumatized, and heavily dependent on Somnoryl-μ. Under questioning, she tries to speak truthfully about the fragments she remembers, but shame and a genuine memory gap restrict what she can give. Her loyalty to Kae shapes every answer. She knows his criminal history yet believes he is fundamentally gentle and incapable of murder, and she does not know that he lost his job and returned to robbery to pay for their drug supply.

**Kaelen "Kae" Ward** has one objective under interrogation: to protect Elara. Driven by guilt over bringing the firearm and the drug into their home, he lies, deflects, and is prepared to confess to a murder he did not commit if he believes it will keep her out of prison.

A small supporting cast completes the case. **Meredith Gable** is the only eyewitness; her statement is honest but limited to what she could see through a rain-streaked window at night. **Detective Elias "Dutch" Thorne** is present only through his incomplete file, his note, and his archive. **Officer J. "Buck" Buckley** recovered much of the physical evidence and is assigned to support Stoker with evidence handling and witness coordination. **Officer T. Ruiz** filed the incident report and took Arthur's August complaint. **Marco Rico**, Kae's dealer and creditor, enters the case only if the player pursues Kae's debt (L1).

### 5.3.2 Knowledge Distribution

| Character | Knows | Does not know or cannot establish | Attempts to protect |
| ----- | ----- | ----- | ----- |
| Detective Julian Hammond Stoker | The physical evidence collected and the statements given under questioning | The full relationship between the clues and the true sequence of events | His professional credibility and an independent theory of the case |
| Captain Miller Turner | Institutional procedure and the evidentiary standard required for prosecution | The emotional and subjective context of the suspects | Procedural efficiency and institutional closure |
| Elara Vance | Her relationship with Kae and scattered fragments of her dreams that night | How she reached the alley or what she did while impaired | Her relationship, her dignity, and her emotional stability |
| Kaelen "Kae" Ward | The firearm's origin, his own crimes, and Elara's condition when she returned | The exact sequence of Elara's actions and whether she intended them | Elara's freedom and her idealized view of him |
| Meredith Gable | The barefoot, hooded figure standing over the body | The figure's face, gender, or identity | Her distance from the neighborhood's criminal activity |
| Detective Elias Thorne | Fragments of a wider pattern around Somnoryl-μ and the closed missing-person file | How to establish the entity's involvement within institutional rules | His distance from a case he cannot resolve within those rules |

*Table X. Knowledge distribution across the characters.*

This distribution prevents any single testimony from settling the case. Elara cannot explain the crime because she cannot remember it. Kae deliberately distorts his testimony to shield her. Meredith saw only a figure without a face. Miller judges legal adequacy without access to the full truth. The player must construct a coherent theory by cross-checking these incomplete perspectives against the physical evidence.

### 5.3.3 Character as Constraint

Each character's identity and circumstances impose intrinsic limits on what they can say or do. Elara cannot produce a precise account of the shooting under pressure, because her impaired state genuinely prevented the memory from forming. Kae cannot calmly disclose every relevant fact while doing so threatens Elara's freedom. Miller cannot accept intuitive certainty in place of documented evidence, because his role requires prosecutable proof.

These are what Laurel (2014) calls intrinsic constraints: limits that belong to the mimetic world rather than to the system that presents it. They shape what the player is likely to try without announcing themselves as rules. They are also what gives the fictional world its internal coherence. Agency here does not come from removing these limits. It comes from letting the player act meaningfully within a world whose responses stay consistent with each character's motivations and constraints.

## 5.4 The Dramatic Structure

The investigation is a negotiation among characters trying to preserve their freedom, their relationship, their professional standing, or their understanding of themselves. Its dramatic structure is defined by three levels of conflict, five pressures, two independent suspect arcs, and a set of revelations that reshape the player's theory.

### 5.4.1 Three Levels of Conflict

The first is the **indexical conflict** over who killed Arthur Penhaligon. The physical evidence points in competing directions. Kae owned the firearm, has a criminal record, and may be linked to a documented prior attempt on Arthur. Elara was physically present at the scene while impaired by Somnoryl-μ. Several reports function as misleading leads for players who do not cross-check timelines and physical details (Section 5.4.6). Even when the physical clues align, they do not establish intention or awareness on their own.

The second is the **relational conflict** over what Elara and Kae will sacrifice to protect each other. Their relationship rests on mutual dependency entangled with concealment and protective deception. Questioning forces these hidden truths into the open and supplies the personal context that the forensic reports cannot.

The third is the **institutional conflict** over what counts as sufficient proof. Miller demands a clear, defensible accusation, not an exhaustive psychological truth. Stoker must translate an ambiguous human situation into a legally viable charge, knowing that meeting Miller's standard does not guarantee moral justice.

### 5.4.2 Dramatic Pressures

The dramatic situation is unstable before the player begins. The murder has occurred, the suspects are in custody, and Thorne has resigned and left an incomplete file. Miller's assignment of the case to Stoker establishes five pressures:

* **Narrative pressure.** The crime has already happened, so the player can only reconstruct it, never prevent it. 
* **Temporal pressure.** The investigation is bounded by an institutional deadline, so the player must decide which leads are worth the time they cost. Chapters 6 and 8 describe how each medium realized this deadline. 
* **Professional pressure.** Stoker's career depends on the outcome; an unsupported accusation ends in his dismissal. 
* **Epistemic pressure.** The evidence is incomplete and contradictory, so the player must commit to a theory under uncertainty. 
* **Moral pressure.** Neither suspect is a conventional villain, so the player must weigh intention, mental capacity, and consequence.

### 5.4.3 Dramatic Action

The player advances the investigation by examining physical evidence, reading and requesting reports, questioning both suspects, consulting Miller and asking him for further records, and, optionally, entering the Dream Sequence. The interaction systems that support these actions are described in Chapter 4, and their implementation in Chapter 8\.

### 5.4.4 Suspect Arcs

A suspect's reaction under questioning often reveals as much as their words. Each confrontation backed by evidence moves a suspect along an emotional arc, and the two arcs are authored to run independently.

**Kae's protective collapse.** Kae begins committed to denial and deflection, sustained by counter-accusations and appeals to the system's unfairness. Each confrontation that exposes what he is hiding, such as his unemployment, the illegal revolver, his drug debt, or his false alibi, wears that posture down. Once enough pressure has accumulated and he realizes that his denials leave Elara exposed to prosecution, he offers a calm, fabricated confession designed to absorb every charge.

The case never labels this confession as false. It tests whether careful players notice that it contradicts the forensic record, most clearly in his claim that Elara never left the apartment, which the witness statement, her injured feet, the trace analysis, and the toxicology timeline all contradict (E8R, E4R, E4-TRACE, E7R). Deciding whether to accept the confession as truth or recognize it as protective fabrication is one of the investigation's central interpretive acts. Once Kae confesses, he never returns to denial.

**Elara's gradual devastation.** Because Elara genuinely cannot remember the shooting, no amount of pressure can produce a confession from her. Instead, the player's questioning degrades her emotionally. She begins by defending Kae with earnest certainty. Evidence of Kae's deceptions fractures her understanding of their relationship, and relentless pressure with evidence of acts she cannot recall pushes her toward collapse. At the end of her arc she stops engaging, breaks down in tears, and withdraws from the interrogation. Reaching this point is not a failure state; it is an intended dramatic outcome of persistent questioning.

Because the arcs are independent, a player can drive Kae to confess without devastating Elara, devastate Elara without drawing a confession from Kae, do both, or do neither.

### 5.4.5 Revelations

As the investigation progresses, a set of revelations reshapes the player's developing theory (Table X).

| Revelation | Main sources | Effect on the player's theory |
| ----- | ----- | ----- |
| Kae's false alibi | Kae's doorway statement, Elara's employment record (E19R, E23R) | Elara was not scheduled to work, so Kae lied about the night; his credibility collapses |
| Kae's hidden crimes and debt | Criminal record, crime pattern analysis, Rico's statement (E11R, F1, L1) | Establishes financial motive, criminal means, and ongoing deception |
| The Wharf Street pattern | Arthur's August complaint, crime pattern analysis (E9R, F1) | Links Kae to the earlier attempt on Arthur, but shows that a fatal shooting breaks his non-lethal method |
| Elara's peak impairment | Toxicology and timing reports (E5R, E7R) | Places Elara at peak impairment during the whole time-of-death window, supporting diminished capacity |
| Elara's discontinued medication | Prescription analysis and medical brief (E13R, X4) | Adds a fragile mental state to her history and complicates readings of her behavior |
| Elara's memory gap | Interrogation, drug brief (X2) | Suggests her inability to recall the night stems from impairment rather than calculated evasion |
| The alley trace | Medical intake, foot-trace analysis, hoodie analysis (E4R, E4-TRACE, E3R) | Matches the debris on Elara's bare feet and the hoodie to the alley, placing her at the scene |
| Kae's false confession | Sustained interrogation, confession tape | Offers a coherent, prosecutable story that collapses when cross-checked against the evidence placing Elara at the scene |

*Table X. Key revelations and their effect on the player's theory.*

### 5.4.6 Misleading Evidence and Fairness

Whether a report is a red herring depends on how the player reads it. One player hears Kae's confession and convicts him because the story makes sense; another hears the same confession and immediately recognizes it as an attempt to save Elara. The corpus nonetheless contains three kinds of material designed to mislead or to cost time:

* **Accurate evidence that points the wrong way.** Kae's criminal record, the robbery pattern, Rico's statement, and Kae's medical intake reveal a real criminal life and pull suspicion toward Kae as the shooter (E11R, F1, L1, E12R). 
* **Material that tempts an alternative theory.** An anonymous call reporting "two shapes" in the alley and a set of degraded footprints of different sizes can support a theory that both suspects were present (E14R, E21R). 
* **Filler and confirmation.** Several reports consume time or restate details already present in the starter material, rewarding players who read closely and costing those who request before reading (for example E8-A, E13R, X4, E17R, E20R).

Each misleading lead is fair in the sense that a careful player can find the contradiction that undercuts it (Table X).

| Misleading lead | What it suggests | What undercuts it |
| ----- | ----- | ----- |
| Robbery pattern and criminal record (E11R, F1, L1) | Kae is a violent robber who finally killed | The series never involves a firearm or lethal force, and nothing was taken from Arthur (E17R) |
| Anonymous "two shapes" call (E14R) | Two people were present, so guilt is shared | The caller is anonymous and unverified, the timing is vague, and both the eyewitness and the surveillance still record a single figure (E8R, E10R) |
| Footprint impressions (E21R) | Kae was in the alley | The impressions cannot be dated, the tread class is common, and no conclusive match is made |
| Kae's confession | Kae fired the shot | It requires ignoring the barefoot witness account, Elara's feet and trace analysis, and the impairment timeline (E8R, E4R, E4-TRACE, E7R) |

*Table X. Misleading leads and the contradictions that undercut them.*

Misleading evidence can still produce a verdict that Miller accepts (Section 5.5.3). This is consistent with the institutional conflict: Miller evaluates defensibility, not truth.

## 5.5 The Resolution Structure

The case resolves into three legal verdicts and one institutional failure state. Investigative paths vary widely, but they converge on this bounded set of outcomes, each with emotional variants shaped by how the player treated the suspects.

### 5.5.1 Convergence Architecture

Rather than a single linear sequence or an unmanageable tree of independent branches, the narrative uses a convergent structure of the kind described in Section 2.5.3, in which variance in the middle of an experience matters more than the number of distinct endings (Worthen, 2019). It operates in three layers:

* **Investigative variation.** At the outset, players choose which reports to request, which objects to examine, and which lines of questioning to pursue. They may concentrate on Kae's criminal history and the firearm, or on Elara's physical condition and impairment. 
* **Interpretive convergence.** In the middle of the investigation, players weigh conflicting clues, judge the credibility of Kae's confession, and assemble a theory of responsibility. Player agency is concentrated here: the player decides which evidence is reliable and when the theory is ready to be committed. 
* **Resolution variation.** When the player presents the theory to Miller, a private interpretation becomes an institutional judgment. That judgment produces one of a small number of legal verdicts, together with distinct emotional outcomes for the suspects.

### 5.5.2 Verdicts, Variants, and Failure

Two players can reach the same verdict and still produce markedly different emotional consequences, depending on which truths they exposed along the way. Table X defines the canonical outcomes. Chapter 8 maps the digital prototype's ending paths onto these verdicts and records which variants the build implements.

| Outcome | Theory presented to Miller | Emotional variants |
| ----- | ----- | ----- |
| **Verdict 1\.** Kae convicted of murder; Elara released | The shooting is attributed to Kae on the grounds of weapon ownership, the prior attempt on Arthur, his concealment and, optionally, his confession. Three readings lead here: (a) Kae acted alone and Elara is not placed at the scene; (b) Elara was present but too impaired to be held responsible; (c) Kae is also tied to the Wharf Street robbery series. | Kae reacts with relief that Elara is free and accepts his fate. Elara cannot believe Kae did it and pleads for his release; if she has been confronted with his deceptions, she meets his conviction coldly instead. Miller notes that Kae may face execution. |
| **Verdict 2\.** Elara convicted of manslaughter; Kae convicted of obstruction | Elara fired the weapon while impaired by Somnoryl-μ, which reduces her charge to manslaughter. Kae is convicted for (a) concealing the firearm, lying to the police, or both, or (b) also being present at the scene. | Elara realizes what manslaughter means and can no longer tell memory from dream. Kae blames the detective and fears she will not survive prison. If Kae confessed, he is left shaken by the failure of his self-sacrifice. |
| **Verdict 3\.** Elara convicted of manslaughter; Kae convicted of gun and drug possession | Elara fired the weapon while impaired, but the player (a) cannot prove that Kae concealed the weapon or (b) chooses not to include him in the accusation. | Kae's cover-up stays partly hidden, so the emotional variation narrows: Elara absorbs the primary blame and both suspects are left estranged. |
| **Failure state.** Case dismissed; Stoker fired | The player commits to an accusation that does not meet Miller's standard, either by choice or because reckless conduct or an expired deadline forces the case before Miller prematurely. | The suspects remain in legal limbo and Stoker loses his position at Oakhaven Central. |

*Table X. Resolution outcomes and their emotional variants.*

The digital prototype adds one failure that is not institutional, a death in Thorne's archive, which belongs to the prototype rather than to the authored case and is described in Chapter 8\.

### 5.5.3 Catharsis

Because the characters remain bound by their established limits, no line of questioning can undo the past. Catharsis in this narrative is not a morally clean victory. It comes from recognizing that every resolution leaves vital questions unanswered.

Outcomes are determined by the accusation and the reasoning that supports it, so misleading evidence can produce an accepted verdict through an incorrect reconstruction. This follows from the institutional conflict: Miller evaluates defensibility, not truth. His response to a successful case is the same whichever suspect is convicted: "The DA will like this. Clean narrative, clear chain of evidence, no dangling suspects the defense can point at." He closes each accepted case by telling Stoker not to think too much about it.

That advice is the point of tension the resolution is built around. Convicting Elara means punishing someone whose conscious agency was compromised. Convicting Kae means imprisoning, and possibly condemning, a man who did not fire the weapon and lied out of protective loyalty. Even with Miller's approval secured, the player is left to ask whether institutional closure amounts to moral justice. The resolution is designed to send players back to the assumptions that guided their investigation: whether possession implies guilt, whether memory loss implies innocence, and whether a confession guarantees truth.

## 5.6 Chapter Synthesis

This chapter set out the designer-facing model of the case: the fabula of Arthur Penhaligon's death in two layers, the distribution of knowledge across the characters, the conflicts and arcs that structure the investigation, and the convergent set of outcomes in which it ends.

The model does not support agency through narrative branching. It supports it through the selection, combination, and interpretation of incomplete evidence. Interpretive paths converge on three legal verdicts and one institutional failure state, each paired with emotional consequences that depend on how the player confronted the suspects. Because Miller judges defensibility rather than truth, the burden of deciding what actually happened remains with the player.

The model is the stable reference for the rest of the thesis. Chapter 6 examines how it was first enacted in the design rehearsals, through printed evidence, a cardboard two-slot board, and facilitator-led role-play, and what those sessions revealed about how players read, combine, and contest the case.

# 

# 6\. Early Design Rehearsals

The rehearsals were an early test of the narrative and interaction design, run before any digital prototype existed. Evaluating a finished interface or establishing the effectiveness of the final game systems was outside their scope.

## 6.1 Protocol and Physical Materials

The design rehearsals were facilitator-led, low-fidelity role-playing sessions that tested the Two-Slot Epistemic Interaction System and the investigative experience built around it. They examined whether participants could read the case evidence, build provisional theories, and express investigative intentions by pairing one or two evidence items during questioning and confrontation. They also examined whether participants would use the Dream Sequence to form and revise a theory.

### 6.1.1 Session Protocol

Each rehearsal opened with a short briefing. Participants heard an overview of the case, took on the role of Detective Stoker, and learned that their goal was to prepare a well-supported accusation for Captain Miller. A verbal explanation introduced the Two-Slot Epistemic Interaction System; from S03 onward, a tutorial sheet setting out its rules accompanied the explanation (Appendix X; Section 6.4.3). Participants were encouraged to go beyond collecting documents and to pick one or two items tied to a specific question, contradiction, suspicion, or confrontation.

Participants began with a small set of starter reports and printed images (Figure X). Further documents could be requested through a simulated police evidence system (Section 6.2.3). Within the fiction, the investigation took place over a single afternoon shift, giving Stoker limited time to review files, question suspects, request reports, and prepare an accusation.

Role-play by the facilitator stood in for the parts of the system that would later be automated. The facilitator played every character: an evidence-locker assistant, "João", who acted as the police computer; Captain Miller; Officer Buckley; and both suspects. Within the fiction, the facilitator could supply additional details or interactions that fit the setting. Unavailable, premature, or out-of-scope requests were answered in character, and where appropriate the facilitator pointed participants toward a valid evidence channel or gave a plausible in-story reason for the refusal.

Once the rehearsal began, participants could ask to question either suspect. They formulated their own questions but had to ground each inquiry or confrontation in one or two evidence items. The facilitator answered from prepared profiles detailing what each character knew, believed, concealed, and was willing to share, so responses ranged from clarification, denial, and evasion to emotional resistance, partial disclosure, and new information.

Some reports arrived only after a delay (Section 6.2.5). As the session neared its end, Captain Miller reminded participants of the time remaining. A session closed when participants felt ready to present their case or when time ran out. They then laid out their theory to Miller, naming the responsible suspect or suspects and the evidence supporting the accusation. Outcomes depended on whether the case was coherent, grounded in evidence, and institutionally sufficient, not on whether it matched the authored truth.

Throughout each session, the facilitator recorded interactions in structured logs and observation notes, and participants were invited to complete an anonymous evaluation questionnaire afterward (Appendix X). Participants were informed verbally of how their data would be used and could decline or withdraw at any point; consent and data handling are described in Section 3.X. Sessions were conducted in English, Portuguese, or a mix of both, depending on the participants. The only requirement was the ability to read the English-language reports. Quotations from Portuguese responses were translated by the author.

### 6.1.2 Physical Materials and Tabletop Interface

Printed reports, photographs, object representations, evidence cards, department tapes, and a cardboard two-slot board gave physical form to the proposed system. Together they made the evidence economy, the flow of information, and the act of pairing evidence tangible in a simple tabletop setup (Figure X).

| |
| ----- |
| |
| *\[Figure X — The physical materials and tabletop interface.\]* |

Evidence reports were printed as separate police, forensic, medical, toxicological, and institutional documents. Objects and images, including the revolver, the projectile, and the hooded sweatshirt, supplied visual traces alongside the written records. Every item carried a title and an evidence identifier (for example, E1) for reference during requests and interrogations, and matching evidence cards helped the facilitator identify selected items quickly (Figure X).

The two-slot board was a cardboard base with two marked spaces. Participants placed one or two cards in those spaces to show their investigative intention in a given context.

| |
| ----- |
| |
| *\[Figure X — The two-slot board.\]* |

Participants also received blank paper, notebooks, sticky notes, clips, and pens. Given no fixed case-board layout, they built their own external systems by grouping, annotating, comparing, building chronologies, and taking notes. This kept their theory formation observable and avoided imposing pre-authored links between clues.

To build atmosphere, sessions played a noir-jazz soundtrack over rain ambience, and the facilitator changed voices for each character and wore a long-haired wig when playing Elara. Acting as a design probe for the digital prototype, the setup showed how participants retrieved evidence, externalized theories, selected items for dialogue, and managed a growing pile of documents.

## 6.2 Rehearsal Design and Elements

The rehearsals translated each of the five systems proposed in Chapter 4 into a tabletop rule that participants could enact. Table X maps each system to its physical form and to the subsection that describes it.

| Chapter 4 system | Rehearsal form | Section |
| ----- | ----- | ----- |
| Multi-Item Clue System (4.2.1) | Printed reports, visual traces, evidence cards, misleading reports | 6.2.2 |
| Two-Slot Epistemic Interaction System (4.2.2) | Cardboard two-slot board and department tapes | 6.2.3 |
| Dream Sequence (4.2.5) | Auto-injector and Somnoryl-μ vial; a narrated dream encounter | 6.2.4 |
| Window of Opportunity (4.2.4) | One-afternoon deadline, delayed reports, Miller's reminders | 6.2.5 |
| Patience System (4.2.3) | Role-played thresholds, Miller's intervention, forced confrontation | 6.2.6 |

*Table X. Translation of the Chapter 4 systems into the design rehearsals.*

### 6.2.1 Case Setting and Participant Role

The rehearsal was set in the Fourth District station of Oakhaven Central. Participants played Detective Julian Hammond Stoker (Section 5.3.1). Confining the case to a police station removed the need for open-world exploration while preserving the institutional workflow of requesting, classifying, interpreting, and acting on evidence.

| |
| ----- |
| |
| *\[Figure X — The four-room station layout.\]* |

Four connected spaces represented the station (Figure X). In the Evidence Room, participants used the simulated police computer to request reports and review files. The Interrogation Room held the questioning of Elara Vance and Kaelen "Kae" Ward. The Observation Room housed Captain Miller and Officer Buckley, an institutional channel for requests the evidence system could not handle. Buckley's role was minor: he brought suspects to the Interrogation Room and otherwise directed participants to Miller. The Corridor linked the rooms.

The facilitator worked from the authored case model (Section 5.2), which kept the role-play consistent while leaving interpretation open. Participants never saw that model. Their investigation drew only on the materials available to them: the starter dossier, requested reports, physical evidence, institutional memoranda, dialogue responses, dream material, and the results of their own decisions. The starter set matches the one later used in the digital prototype, except that the physical items were handed to participants at the start rather than placed in the room. Evidence identifiers were also the same; the "R" suffix that distinguishes a report from its image (E1R and E1) was introduced in the facilitator's notes during the rehearsals and carried into the build.

### 6.2.2 Evidence as Multi-Use Material

| |
| ----- |
| |
| *\[Figure X — Cards placed on both slots\]* |

In the rehearsals, the Multi-Item Clue System (Section 4.2.1) took the form of the printed corpus described in Section 6.1 (Appendix X). A single card could be read, compared with others, placed on the two-slot board (Figure X), presented to a suspect, or used to request another report, so the same item could serve several of the roles the system proposes. The misleading reports described in Section 5.4.6 were in the file from the start, so participants had to judge relevance, not only collect documents, before committing to a theory.

### 6.2.3 Evidence Corpus and Institutional Requests

Participants began with a limited case folder (Figure X) setting out the basic conditions of the investigation. It held the arrest reports for both suspects (ARK, ARE), the incident report (IR), the official police memorandum (MEMO), and Meredith Gable's witness statement (E8R). Participants also received physical and visual items: the firearm (E1), the fired projectile (E2), the wet hoodie (E3), the Somnoryl-μ vials (E15), Elara's prescription vial (E13), the victim's wallet (E17), the footwear impressions (E21), a crime-scene photograph (E18), a surveillance still (E10), the suspects' portraits (PK, PE), the victim's portrait (PA), and the previous detective's note (TN).

| |
| ----- |
| |
| *\[Figure X — Limited initial case folder \]* |

Due to the limitation of not being able to provide the actual physical objects for participants to interact with, they were instead printed as images with a white background to be visually distinct from the other image traces. This was done so the facilitator could explain briefly that the physical objects had different affordances compared to just a photographic evidence.

These materials pointed toward competing interpretations from the start. The firearm and Kae's history supported theories of weapon control, robbery, violence, or concealment. Elara's bare feet, wet clothing, and altered state suggested physical presence, intoxication, impaired agency, or unreliable memory. The witness testimony, footprints, surveillance gap, and crime-scene photograph raised questions about timing, visibility, and movement.

Four institutional channels supplied additional reports: the Forensics Laboratory (FL), the Medical Unit (MU), the Controlled Substances Unit (CSU), and Evidence and Custody (EC). Printed tapes stood in for these channels, each a physical marker of the department a participant wanted to consult.

| |
| ----- |
| |
| *\[Figure X — The two-slot board with a department tape paired with an evidence card.\]* |

To request a report, participants placed a department tape in one slot and a related evidence item in the other. Pairing the Forensics Laboratory tape (FL) or the Evidence and Custody tape (EC) with the hoodie (E3) requested forensic analysis of the garment. Pairing the Forensics Laboratory tape (FL) tape with Elara's portrait or arrest report allowed participants to gather her toxicology report (E5R). Pairing the Controlled Substances Unit tape with the Somnoryl-μ vial requested an analysis of the drug. *Appendix X* lists every evidence identifier, request pairing, and report.

### 6.2.4 Dream Sequence Materials

Two physical items gave access to the Dream Sequence: Stoker's auto-injector and a Somnoryl-μ vial. Placing both on the two-slot board allowed participants to take the substance (Figure X). Entering the dream was entirely optional; participants could investigate, question the suspects, request reports, and deliver an accusation without it. It thus offered an additional path to those who saw the drug, altered consciousness, or Elara's state as relevant to their emerging theory.

| |
| ----- |
| |
| *\[Figure X — The two-slot board with Stoker's auto-injector and the Somnoryl-μ vial.\]* |

Once the dream began, the facilitator described what Stoker saw. Participants could follow a light toward an entity that spoke cryptically about the truth. The scene offered a symbolic mode of interpretation that echoed Thorne's note and hinted at a wider mystery, while leaving direct proof of guilt to the waking records.

### 6.2.5 Time Constraint and Deferred Evidence

The briefing told participants that they had one afternoon to investigate, question the suspects, request reports, and submit an accusation. This deadline operationalized the Window of Opportunity (Section 4.2.4). Under it, the timing of each choice carried weight: participants had to decide whether to wait for a delayed report, pursue a particular theory, question a suspect before confronting them, or stop gathering and commit to a charge.

Some reports arrived immediately through their channel; others needed further processing. Delayed materials included the trace analysis of Elara's injuries (E4-TRACE) and the crime pattern analysis of the wider robbery series (F1). After requesting a delayed document, participants chose between waiting, investigating elsewhere, and moving forward with what they had.

This design addressed a core tension in ambiguous detective games. Players need room to explore competing theories, but unlimited time and open access to every file would remove any need to prioritize or act under uncertainty. Without a clock, players could keep requesting reports without reading closely the ones in front of them. The deadline made participants weigh the value of another lead against the readiness of their case.

Miller reminded participants of the time remaining at intervals. Near the end of a session, a more intense noir-jazz track conveyed urgency without changing the available evidence or imposing mechanical penalties.

### 6.2.6 Patience, Escalation, and Forced Confrontation

Alongside the deadline, the Patience System (Section 4.2.3) set social limits on interrogation. Each role-played character had a notional patience threshold, and either questioning mode, Inquiry or Confrontation (Section 4.2.2), worked when it was backed by relevant evidence and a clear link between the paired items.

At the table, patience dropped when participants pushed mismatched evidence, recycled irrelevant items after a dead end, or tried to force an admission without an evidential argument. Alternative and even mistaken theories cost nothing, as long as they were argued from evidence. As in the proposal, there was no meter: the facilitator played lost patience as defensiveness, evasion, frustration, distress or silence. In practice, the threshold was applied leniently, because the rehearsals' main purpose was to observe how participants built questions and chose evidence to back them. The characters' own limits did most of the work: Elara could not remember, and Kae would not tell the truth. Miller intervened on grounds of patience only once, in S08, when the participant kept pressing Elara after she had reached the end of her arc (Section 6.4.4).

Stronger escalation carried sharper consequences. Participants could cite the revolver as evidence, but using it to intimidate a suspect triggered an immediate forced confrontation with Miller. This rule prevented coercion from serving as a shortcut to information: the participant had to present the case on the spot with whatever evidence they had. Actions by bystanders in the room did not count and never triggered the penalty. Kae's profile also included the protective false confession described in Section 5.4.4, released when participants built a sustained confrontation that pinned responsibility on Elara.

## 6.3 Sessions and Participants

The design rehearsals comprised 13 sessions with 19 participants aged 20 to 26, held between February 21st and March 16th. Participants were recruited by convenience sampling through direct messages and informal conversation, and sessions were scheduled around their availability. No prior experience with detective games, tabletop role-play, or ambiguous fiction was required, so familiarity with investigative play varied widely.

Sessions took place in everyday locations, including university classrooms, participants' homes, and one bar. They were played solo, in pairs, and one in a group of three.

An unofficial pilot session on February 6th, held with the thesis advisors, tested whether the format could work at all. It used an earlier, incomplete version of the narrative and evidence corpus and did not follow the protocol, so it is excluded from the analysis. The first official session (S04) also served partly as a pilot, but it followed the protocol and its notes are included.


| Session | Date          | Participants | Format | Ages         | Duration (approx.)      | Outcome                                      |
| ------- | ------------- | ------------ | ------ | ------------ | ----------------------- | -------------------------------------------- |
| S01     | 28 Feb        | P1, P2, P3   | Trio   | 23 / 22 / 22 | 2 h 20                  | Incomplete                                   |
| S02     | 2 Mar         | P4           | Solo   | 22           | 5 h 00                  | Elara (manslaughter) / Kae (obstruction)     |
| S03     | 25 Feb        | P5           | Solo   | 22           | 5 h 00                  | Kae (murder) / Elara (released)              |
| S04     | 21 Feb        | P6           | Solo   | 22           | 2 h 22                  | Dismissed (insufficient case)                |
| S05     | 27 Feb        | P7, P8       | Duo    | 20 / 26      | 3 h 00                  | Incomplete                                   |
| S06     | 5 Mar         | P7           | Solo   | 20           | 4 h 00                  | Elara (manslaughter) / Kae (obstruction)     |
| S07     | 25 Feb        | P9, 10       | Duo    | 22 / 23      | 2 h 40                  | Elara (manslaughter) / Kae (gun possession)* |
| S08     | 12 and 16 Mar | P11          | Solo   | 25           | 7 h 17 (three sittings) | Kae (murder) / Elara (released)              |
| S09     | 23 Feb        | P12, P13     | Duo    | 22 / 22      | 5 h 47                  | Dismissed (insufficient case)                |
| S10     | 3 Mar         | P14          | Solo   | 22           | 5 h 24                  | Kae (murder) / Elara (released)              |
| S11     | 23 Feb        | P15, P16     | Duo    | 23 / 22      | 4 h 20                  | Elara (manslaughter) / Kae (obstruction)     |
| S12     | 24 Feb        | P17, P18     | Duo    | 23 / 24      | 5 h 00                  | Dismissed (insufficient case)                |
| S13     | 5 Mar         | P19, P6      | Duo    | 25 / 22      | 4 h 00                  | Elara (manslaughter) / Kae (gun possession)  |

*Table X. Rehearsal sessions, formats, durations, and institutional outcomes. In S07, the facilitator accepted the participants' sleepwalking theory without requiring full evidentiary support, so this outcome arguably represents a fourth dismissal (Section 6.4.3).*

Eleven of the thirteen sessions reached a conclusion: three dismissals, three convictions of Elara for manslaughter with Kae for obstruction, three convictions of Kae for murder, and two convictions of Elara for manslaughter with Kae for gun possession. Practical time limits cut short the other two sessions (S01 and S05). Even incomplete, they revealed a skim-and-question habit, in which participants relied on suspect dialogue to decide which reports to request before reading closely.

The outcomes are a descriptive record. They show participants weighing the same evidence differently, choosing distinct interrogation paths, and reaching varied institutional judgments from a single underlying case, with no simple split between right and wrong answers. They also show a pattern over time. All three dismissals occurred in the first four days ( February 21st-24th), before the dialogue rules were tightly defined (Section 6.4.3) and while the facilitator, as Miller, was still rejecting theories that later sessions accepted, such as both suspects having been present at the scene. From March 2nd onward, every session reached a verdict. Inconsistencies found in the materials were also corrected between sessions; these corrections are listed in Appendix X.

### 6.3.1 Limitations of the Rehearsal Setting

Several limits follow from the informal, exploratory setup. Group size, venue, duration, and prior familiarity with detective media varied freely. Not every participant completed the questionnaire, and anonymous forms could not always be matched to a session or a player.

The most important limit is the facilitator's role. Because the facilitator also operated the rules, some outcomes rested on live judgment rather than on the prepared materials alone. The facilitator explained the system whenever participants were unsure, helped them rephrase questions, pointed out affordances they might use, and corrected material errors as they arose. Role-play quality and the consistency of answers improved over the course of the study, and the final accusation was not run uniformly: some participants were asked to present supporting evidence item by item, while others were asked to explain their interpretation, which was accepted if it was grounded in evidence.

**The rehearsals were, therefore, a playground for the design.** Their purpose was to validate the two-slot logic, gather the questions and reasoning structures participants used in interrogation, expose inconsistencies in the reports, and confirm that the evidence and investigation design could produce the intended experience.. The findings below are qualitative design evidence about how participants met, interpreted, negotiated, and pushed back against the proposed systems. They make no claim to statistical generalizability.

## 6.4 Thematic Analysis

This section examines how participants engaged with the rehearsals and what their behavior implied for the digital prototype. Given the limits set out in Section 6.3, the themes serve as formative RtD insights for shaping the digital build.

### 6.4.1 Analytical Approach and Coding Process

The analysis tracked both the final verdicts and the paths participants took to reach them: how they approached the case, read the evidence, questioned the suspects, and dealt with the prototype's constraints. A participant who secured a favorable outcome might still have misunderstood a mechanic or relied on a narrow line of proof. Conversely, a participant whose session ended early could still show careful theory-building, deep engagement with the dream, or sharp critique of the system.

The analysis combined three qualitative data sources:

1. **Interaction logs** recorded during each session: evidence requests, department-tape pairings, report acquisitions, delayed requests and waiting decisions, dialogue actions, uses of the two-slot board, entry into the Dream Sequence, stated theories, responses to time reminders, final accusations, and outcomes. 
2. **Facilitator observation notes**: participant comments, moments of uncertainty, physical organization habits, emerging theories, emotional reactions, and moments when the prototype's limits shaped the session. 
3. **Ten anonymous post-session questionnaires** (Appendix X), covering system clarity, evidence use, perceived agency, dialogue, frustration, narrative immersion, satisfaction with the outcome, and suggested improvements.

The author coded all material, following a reflexive approach to thematic analysis in which a single researcher's sustained engagement with the data is the basis of interpretation rather than a limitation to be corrected (Braun & Clarke, 2006). AI assistance was used during the analysis on fully anonymized data, as declared in Section 3.X. The process of coding combined both deductive and inductive categories. Deductive ones came from the research questions and the rehearsed systems, giving initial groupings for system comprehension, evidence interpretation, engagement, temporal decisions, and resolution. Repeated reading of the logs, notes, and questionnaires added inductive codes for physical organization, out-of-scope requests, exploit attempts, environmental exploration, meta-level comments, and differences between solo and group reasoning. Narrower codes such as *Aha Moment*, *Missed Clue*, *Dead End*, and *Red Herring* helped unpack particular session dynamics without standing as themes of their own. Table X presents the principal code groups; Appendix X contains the complete codebook.

| Code group | Codes included | Purpose |
| ----- | ----- | ----- |
| System comprehension and use | System Understanding; System Confusion; Dialogue Strategy; Dead End | How participants understood the request system, evidence-based interaction, Inquiry, Confrontation, and feedback |
| Evidence interpretation and theory formation | Theory Building; Narrative Inference; Aha Moment; Red Herring; Missed Clue | How participants connected reports, developed hypotheses, followed misleading paths, or overlooked information |
| Engagement and affect | Enthusiasm; Frustration; Dream Engagement | Curiosity, enjoyment, resistance, confusion, disengagement, and responses to the dream |
| Material and spatial practices | Physical Organization; Environment Exploration | How participants used reports, tables, notes, props, and the room to externalize reasoning |
| Prototype boundaries and limitations | Out-of-Scope Request; Exploit Attempt; Meta Comment; Prototype Error | Expectation gaps, attempts to extend the interaction space, unintended strategies, and rehearsal-design flaws |
| Social and external resources | External Knowledge; Role Division; Cooperative Synergy; Cooperative Conflict | How prior knowledge, group format, collaboration, and disagreement shaped the investigation |
| Temporal decision-making | Temporal Pressure; Deferred Evidence Decision; Forced Commitment | How participants responded to limited time, weighed delayed evidence, prioritized actions, and committed under pressure |
| Resolution and institutional judgment | Ending Outcome | The final judgment and the theory presented to Miller |

*Table X. Analytical code groups, included codes, and purpose.*

Six themes emerged: *evidence as theory-building material* (6.4.2); *system legibility, friction, and investigative boundaries* (6.4.3); *dialogue as epistemic resistance* (6.4.4); *dream–awake interpretation and narrative immersion* (6.4.5); *collaborative and divergent practices* (6.4.6); and *kairos, uncertainty, and institutional judgment* (6.4.7).

### 6.4.2 Theme 1: Evidence as Theory-Building Material

Across the sessions, participants turned reports, images, and objects into building blocks for provisional theories. Evidence gained meaning when they compared documents, arranged items on the table, linked traces to testimony, or used them to back an inquiry or confrontation.

Several participants built their own systems for externalizing the investigation. They grouped related reports, wrote evidence codes on notes, sorted files by suspect or clue type, and sketched informal diagrams to compare explanations. These habits show participants managing a growing number of files by making the links between traces visible.

The request mechanic pushed participants to define a question before receiving new documents. Those who used the department tapes with clear intent started from a question or a hunch and paired a channel with an evidence item to pinpoint what needed closer inspection.

Questionnaire answers echoed this pattern. Participants repeatedly named the moments when scattered details came together as their favorite part of the session. They described how "simple and minor details" opened wider links across the case, and praised "the build up of the evidence but mostly receiving documents with more information" and "getting more information about previous reports" (Appendix X).

Not every participant wove the files into a coherent narrative. Some fixated on a single clue, such as the footprints or the firearm, without tying it to the wider case. Others followed misleading reports or looked for leads outside the rehearsal's scope (Theme 2).

The absence of a built-in case board never stopped participants from externalizing their reasoning; the physical table invited sorting, note-taking, sketching, and discussion. As such, or the digital prototype, the priority is to **keep the links between traces visible without imposing a single board layout or automating deduction**. Players need to revisit reports, compare clues side by side, see links they have already found, and ground dialogue directly in those pairings while still drawing their own conclusions.

### 6.4.3 Theme 2: System Legibility, Friction, and Investigative Boundaries

Themes 1, 3, 4, and 6 examine whether the underlying design propositions held. This theme examines something prior: whether the low-fidelity materials communicated those propositions clearly enough for them to be tested fairly.

Most participants grasped the basic premise of the Two-Slot Epistemic Interaction System: that paired evidence could request new files, frame an inquiry, or back a confrontation. Grasping the concept rarely guaranteed smooth execution. Participants often struggled to tell which items could be paired, which characters or channels were available, which questions the rules allowed, and why an attempt returned nothing useful.

Several participants learned the evidence channels quickly, matching department tapes to toxicology, medical, forensic, custody, and background requests. Failed pairings still left them guessing. Flat responses such as "None" or "Nope" did not distinguish an invalid department request from a duplicate file, an unrelated pairing, or locked information. Without clearer signals, failed attempts began to feel arbitrary.

The session exposed the gap between open-ended tabletop role-play and evidence-based questioning. The original proposal had allowed a wider range of moves, including bluffing, bribing, and threatening (Appendix X), but supporting them would have multiplied the prototype's complexity. After S12, the facilitator wrote the tutorial sheet described in Section 6.1 and set out the boundaries at the start of every session: participants could ask questions grounded in the evidence on the board and confront suspects with inconsistencies, through Inquiry or Confrontation. From S03 (25 February) onward, participants stayed closer to the intended mechanic, and the later sessions ran far more smoothly, although rejected prompts now created more noticeable friction. The session also led to the revision of the drug's effects described in Section 7.1.

Participants regularly made requests outside the rehearsal's scope. They asked to call Arthur Penhaligon's wife, dial phone numbers found in the victim's wallet, trace the gun's serial number, pull financial records, re-interview the witness, check outside police files, or order further forensic tests. Every request made sense from a detective's point of view, which shows participants generating plausible leads from their theories. These moments also exposed how little the tabletop prototype could simulate or signal its real boundaries.

Physical friction reduced legibility further. Some participants had to copy evidence codes onto sticky notes before taking items into an interrogation, and others forgot they could talk to Miller because he had no portrait card. Questionnaire comments confirmed these gaps. One participant (PX) wrote that *"the rules were understandable but with the amount of information some aspects might end up being forgotten",* adding that they *"forgot we could interact with the Captain as there was not a picture as the rest of the characters"* (Appendix X). PXAnother asked for *"more visual support to some features, such as the intractable \[sic\] characters, so we can always check what characters we can interact with"* (Appendix X). A third, PX, admitted that *"During most of the session, I completely forgot about the Inquiry and Confrontation features",* recommending *"Buttons displaying Inquiry and Confrontation so users always know there's two options of dialogue"* (Appendix X).

Errors in the materials and in facilitation blurred the line between intended ambiguity and accidental confusion. An early report wrongly implied that Elara worked at Arthur's workplace, which produced an unintended motive theory, and S03 contained an erroneous file stating that Arthur worked at the end of the week. Other sessions saw medical notes on Kae's injection marks clash with signs of active drug use, a wrong image handed out in place of a report, Thorne's note arriving late in S04, printed pages skipped in S01, and an unclear window of non-use for Elara's medication (E13) in S09. Three facilitation errors were especially consequential. In S12, Kae did not deliver his scripted confession during a valid confrontation. In S10, the facilitator nudged Lena toward Rico's statement (L1) after hearing her dealer theory. In S07, the facilitator accepted Kate and Chico's sleepwalking theory, built on the link between the dream and Thorne's note, without demanding full waking proof. These lapses reflect limits of content consistency and facilitation, not of participants' ability to handle ambiguity.

The theme separates *productive ambiguity* from *unproductive opacity*. Productive ambiguity occurred when reports supported several plausible theories and participants had to decide how to relate them. Unproductive opacity occurred when participants could not identify the actions available to them, understand why a request failed, distinguish Inquiry from Confrontation, or tell whether a contradiction belonged to the fiction or to an error in the materials. The first supported epistemic agency; the second risked turning reasoning into trial and error.

For the digital prototype, **the interface needs to make affordances and feedback explicit while keeping interpretation open**. Players should never have to memorize evidence codes, search for hidden characters, or guess why a pairing failed. The two-slot screen needs to distinguish available evidence, institutional channels, Inquiry, Confrontation, and the final accusation. It should also give clear failure feedback, for example distinguishing an invalid relation, a wrong department, or a report already obtained, along with signals of character availability and patience, without dictating what any clue means.

### 6.4.4 Theme 3: Dialogue as Epistemic Resistance

The rehearsals treated dialogue as a site of epistemic resistance. Participants made progress by grounding each question in one or two evidence items that expressed what the link between those traces implied, not by exhausting generic prompts. For instance, pairing Kae's initial police interview with Elara's employment verification led PX to accuse Kae of lying about Elara needing to work the next morning, a claim that came directly from comparing the two documents (E19R, E23R).

Participants found dialogue most rewarding when a character's reaction followed from their own reasoning. PX recalled confronting Kae over an inconsistency: *"Kae denied leaving his home, but showing a chain of evidence against it made him get more nervous. It felt satisfying"* (Appendix X). PX stated that *"Catching them in a lie was rewarding and satisfactory as it resulted from our work speculating and the gathered evidence"* (Appendix X). As S11 showed (Theme 1), participants could also cycle between reading and questioning when broad early prompts fell short.

Dialogue also tested whether a theory could hold up against a suspect's self-protective story. Kae could deny involvement, point toward Elara, hide his weapon history, or release partial truths. Elara could answer with uncertainty, disorientation, denial, broken recall, emotional distance, or admissions about her drug use and the dream. Each answer added material to interpret and left the participant to decide what it proved.

Opaque resistance quickly produced frustration. Participants were annoyed when seemingly damning evidence met a stone wall, as PX described: *"sometimes this feeling was immediately shut down when the answer to the caught lie was 'I don't know' or 'I don't remember'"* (Appendix X). Resistance feels meaningful only when players can tell why a character is pushing back.

Dialogue worked as an epistemic obstacle when three conditions hold: 1\) players formed and expressed a clear intention grounded in evidence; 2\) the character's reply registered that intention, by denying, deflecting, revealing, or reacting emotionally to the theory being pursued; 3\) and feedback was clear enough to distinguish a deliberate narrative block from a system failure. When these conditions held, dialogue helped participants test and revise theories; when they failed, participants repeated cards, chased out-of-scope leads, or disengaged.

Kae's false confession shows how complex this interpretive structure became. Built as an epistemic trap around loyalty, manipulation, and institutional storytelling (Section 5.4.4), the confession offered a tempting but misleading lead. It was obtained in five sessions (S02, S03, S08, S10, and S11). In a sixth, S12, the conditions for it were met, but the facilitator failed to deliver it (Theme 2). Of the five sessions that obtained it, three went on to convict Kae (S03, S08, and S10), while the participants in S02 and S11 saw past it and held Elara responsible for manslaughter. The trap frequently complicated institutional judgment.

In the digital prototype, **dialogue should keep responding to the relation between paired items while making the link between player intent, character resistance, and new disclosures more legible**. Careful Inquiry should yield partial clarifications or new contradictions, while Confrontation should carry visible social risk and require stronger evidential backing.

### 6.4.5 Theme 4: Dream–Awake Interpretation and Narrative Immersion

The Dream Sequence extended the investigation beyond institutional documents and testimony, adding a parallel mode of inquiry grounded in symbolic association, altered memory, and uncertainty about consciousness. Because entering it was voluntary (Section 6.2.4), the rehearsals could observe whether participants treated it as an investigative opportunity, an act of curiosity, an emotional risk, or an unnecessary diversion.

Engagement with the dream varied widely. Some participants entered it after pursuing the pharmacological material on Somnoryl-μ; others entered when Elara, in dialogue, challenged Stoker to experience the substance himself. In these cases, the dream became part of an ongoing theory about Elara's memory, physical condition, and possible dissociation.

Questionnaire responses suggest the dream was often memorable. Participants described their most satisfying moments as *"when I realized the game was more complex than a simple investigation, for example \[sic\] when i \[sic\] tried the drug"* (PX)*,* *"taking the drug and confirming my theory that the girl was out of her mind during the murder"* (PX)*,* and the moment *"the girl talked about the use of the drugs" (PX),* which felt *"like a strong lead"* (Appendix X).

This variety fits the intended role of the Dream Sequence. Guaranteeing a better outcome for entering it would turn symbolic inquiry into a mandatory gate. As an optional interpretive lens, its value depended on how participants connected symbolic traces back to the waking files. The rehearsals also exposed a gap between narrative immersion and investigative legibility: without clear routes back to waking actions, dream material risked feeling vivid but detached from the core mechanics.

The digital prototype should, thus, **keep the dream symbolic while preserving the line between poetic suggestion and institutional proof**. Dream encounters should open new, non-conclusive lines of waking inquiry. Imagery of dissociation or lost bodily control, for example, could prompt players to revisit Elara's toxicology, medical intake, and foot-trace reports, opening new questions about memory and awareness without confirming sleepwalking or removing guilt. When waking evidence prompts dream inquiry and dream imagery complicates the waking files, players return to reports and dialogue with revised theories, supporting both immersion and epistemic agency.

### 6.4.6 Theme 5: Collaborative and Divergent Investigative Practices

Although the rehearsals focused on testing evidence and dialogue, the contrast between solo, duo and trio sessions revealed distinct play habits. Group sessions shared the cognitive work and produced joint insights, but they also brought disagreement, clashing strategies, and less individual autonomy.

Questionnaire answers show that teamwork could also constrain exploration. One participant (PX) remarked *"I don't see the point of having two people play at the same time. I felt like i \[sic\] couldn't explore my ideas before justifying them to the other person (and them agreeing to try them)"* (Appendix X). Playing together spreads the reading and debate, but waiting for consensus can stifle tentative ideas or let one player dominate.

In the digital prototype, **the core investigation must remain fully playable and clear for a single person**. One player needs to request reports, review dialogue history, sort traces, track open questions, and deliver an accusation without help. As side-by-side discussion can enrich interpretation, **the game and interface should also be adaptable screen should also stay legible for a two-player session**, allowing the second person to follow the contradictions without requiring their agreement before the player acts.

### 6.4.7 Theme 6: Kairos, Uncertainty, and Institutional Judgment

The final theme examines how participants turned incomplete and uncertain theories into an institutional accusation under time pressure. Presenting to Miller demanded an epistemic commitment, not a quiz answer. Participants had to decide which clues they trusted, which doubts they could live with, and whether their case would hold up institutionally despite lingering contradictions. Working from the same files, they distributed blame differently: to Kae for his access to the gun and his lies, to Elara for her physical traces and impaired state, or to both, pairing manslaughter with obstruction or a weapons charge.

Because the single-afternoon deadline operationalized the Window of Opportunity (Sections 4.2.4 and 6.2.5), investigative actions carried opportunity costs. Reports such as the trace analysis (E4-TRACE) and the robbery pattern analysis (F1) involved processing delays, so participants had to decide whether waiting was worthwhile, whether to investigate elsewhere in the meantime, or whether to proceed with what they had.

Time pressure could also cause frustration. Reflecting on lingering questions about the barefoot figure and the footprints, one participant (PX) stated that *"With maybe some more time these doubts could be explained. Could also be me overthinking a simple crime, thinking it's some complex plot twist"* (Appendix X). PX named their lowest moment as *"Não conseguir ter uma resposta definitiva no fim e ter de encontrar mais relatórios em pânico"* (*"not being able to reach a definitive answer at the end and having to find more reports in a panic"*) (Appendix X).

Judgment under uncertainty also carried an ethical edge. Doubts about Elara's awareness and capacity, Kae's concealment and protective lies, and the gap between physical action and legal guilt made every accusation an act of institutional responsibility.

For the digital prototype, **the Window of Opportunity should work as a transparent structure for prioritization rather than an opaque timer**. Diegetic cues, such as institutional reminders, character availability, processing status, and changes in the ambient audio, should show players which reports are pending, which routes remain open, and when an action may close off future options.

## 6.5 Summary of Results

The rehearsals showed that the core proposition was workable on the table: participants built, tested, and revised theories from the same corpus and reached different, defensible verdicts. They also mapped the conditions under which the systems supported that work and the points at which they broke down. Table X lists each theme's main finding and its implication for the digital prototype.

| Theme | Main finding | Design insight for the digital prototype |
| :---: | :---: | :---: |
| 1\. Evidence as theory-building material | Participants organized, compared, and revised evidence into provisional theories, and reached different verdicts from the same corpus. | Keep the relations between evidence visible and revisitable, without automating deduction. |
| 2\. System legibility and boundaries | The concept was understood, but unclear affordances, undefined early dialogue limits, and undifferentiated failure feedback turned some reasoning into trial and error. | Distinguish kinds of failure, and show which characters and actions are available. |
| 3\. Dialogue as epistemic resistance | Resistance satisfied when its cause was legible and frustrated when it was not; coercion led to consequences rather than shortcuts; Kae's false confession frequently worked as an epistemic trap. | Keep a consistent link between evidence, question, and response, and keep Confrontation riskier than Inquiry. |
| 4\. Dream–awake interpretation | The dream was memorable and sometimes reframed the case, but participants often lacked a route back to the waking evidence. | Let dream material open new, non-conclusive questions in the waking investigation. |
| 5\. Collaborative and divergent practices | Pairs shared cognitive work and sometimes produced unique insights, but also conflict and reduced individual autonomy. | Keep the game fully playable alone, with reasoning visible enough to support discussion with an onlooker. |
| 6\. Kairos and institutional judgment | Deadlines forced commitment under doubt, at times leading participants to convict Kae despite suspecting Elara, which felt meaningful when the options were clear. | Make pending reports, remaining routes, and the consequences of delay legible through diegetic cues. |

*Table X. Thematic findings and their implications for the digital prototype.*

The findings pointed to four linked goals for revision: 1\) a more internally consistent evidence corpus; 2\) clearer links between evidence, department requests, dialogue, and player intent; 3\) a wider narrative and spatial context in which to find clues; 4\) and stronger tools for externalizing, revising and communicating theories.

The rehearsals functioned as a formative stage of the RtD process. They exposed successful interactions and surfaced design flaws before those flaws could harden inside a digital build, whose design we are going to present next. Chapter 7 documents how the narrative, the system architecture, and the interface were planned in response to these findings, and Chapter 8 records what the digital prototype implemented for each of them.

# 

# 7\. System Design Architecture

The design rehearsals did not produce a validated system. They produced a set of design problems, constraints, and interaction patterns that any digital implementation would have to address (Section 6.5). This chapter documents how the rehearsed, facilitator-led experience was planned as a digital prototype: what had to change in the case material, how the game's logic was modeled, how the dialogue system was conceived, and how the interface was expected to look and behave.

The revised design is not presented as a final or fully validated version of the game. It is the next RtD iteration: a more coherent and testable digital articulation of the systems rehearsed on the table. The objectives of this chapter are therefore objectives of the design process. They take the implications of Chapter 6 as inputs, rather than restating them as requirements. The planning followed four connected objectives, each documented in one section:

1. **Revise the narrative material** (Section 7.1): correct contradictions in the evidence corpus, add the documents the rehearsals showed were missing, and plan a spatial layout that could carry part of the investigation.
2. **Model the game's logic** (Section 7.2): define the states, conditions, and transitions of the prototype in a notation precise enough to guide implementation, including the accusation sequence and the Dream Sequence.
3. **Conceive the dialogue system** (Section 7.3): turn the rehearsed practice of grounding questions in one or two evidence items into a scalable system that can recognize an investigative intention and respond within the authored case.
4. **Plan the interface and presentation** (Section 7.4): decide how the investigation would look and feel, and how players would express intentions, organize evidence, and sense the passage of time.

These activities did not happen in strict sequence. Table X sets out the actual chronology. The first version of the dialogue engine, including the first logic chains and the first implementation of the two-slot interaction, was prototyped in Unity alongside the later rehearsals, from 8 March. The game's architecture was then formalized as a Petri net between 22 April and 12 May, while work on the 3D precinct began, and converted into a state-machine reference on 15 May that guided the implementation of the core architecture. This overlap is part of the method: implementation exposed questions that the planning then had to answer, and the planning constrained what was implemented next.

| Period | Activity |
| ----- | ----- |
| 6–18 February | First evidence corpus revision, after the pilot session; seven documents added |
| 21 February – 16 March | Design rehearsals; inconsistencies corrected between sessions |
| 2 and 18 March | First and second mind maps of the digital prototype |
| 8 March – 20 April | Unity, phase 1: first dialogue engine, custom node-graph authoring tool, first logic chains and two-slot iterations, move from legacy OnGUI to UI Toolkit panels |
| 27 March – 15 May | Thematic analysis of the rehearsals (first and second versions) |
| 22 April – 12 May | Petri net of the game's architecture (two versions) |
| 24 April – 18 May | Unity, phase 2: 3D precinct, world objects, computer terminal, evidence inspection |
| 15 May | State-machine reference derived from the Petri net |
| 12–23 May | Interface design and web prototype of the interface |

*Table X. Chronology of the planning and early implementation work. Dates are from 2026\.*

## 7.1 Narrative Revisions

The narrative revisions had one aim: to make sure that the theories players form rest on the case's intended ambiguity rather than on errors in the material. That meant correcting the evidence corpus, adding documents where the rehearsals exposed gaps, and expanding the precinct into a space that could carry part of the investigation.

### 7.1.1 Evidence Corpus Revision

The rehearsals exposed inconsistencies that could distort participants' reasoning (Section 6.4.3). Because the project depends on players building theories from incomplete and ambiguous information, an unintended contradiction is not a minor flaw: a player can construct a theory that seems reasonable but rests on a material error rather than on interpretive openness. Most inconsistencies were corrected between sessions as they were found, and the corpus was fully revised before development of the digital prototype began. The revision distinguished intended ambiguity, which should remain open to interpretation, from unintended inconsistency, which had to be corrected (Appendix X). Four corrections illustrate the process:

* **The captain's name.** The captain was originally called Miller Vance, which led some participants to assume he was related to Elara Vance. He was renamed Miller Turner to close that unintended line of inquiry.
* **The firearm's serial number.** The firearm record originally included a serial number, which made the weapon feel credible. In S12, participants asked to trace it, since Kae, as a felon, could not have bought it legally. The record now states that the serial number was ground off and cannot be recovered (E1R).
* **Dates of the requestable reports.** Reports the player obtains through Miller, such as the trace analysis, the timing correlation, the crime pattern analysis, and Rico's statement, were redated to 26 October, the day Stoker takes over the case.
* **The drug's effects.** The original reports gave Somnoryl-μ side effects close to those of heroin, which created a narrative dissonance: suspects in withdrawal should have been behaving desperately, and participants in S12 built interrogation tactics around that expectation. The drug's physical withdrawal was made milder, and its effects now center on the dreams it produces (X2, N1).

The corpus also grew in two stages. During the first revision, between 6 and 18 February, after the pilot session, seven documents were written to fill gaps in the initial draft: the victim's background profile (E22R), Elara's employment verification (E23R), the crime pattern analysis (F1), Rico's statement (L1), a photograph of Elara's feet (E4-C), a second surveillance still (E10-B), and the brief on Elara's medication (X4). All seven were part of the corpus from the first official rehearsal onward. The documents that are new to the digital prototype are the 911 call transcript (E8-A), the victim's toxicology (E20R), the map of the alley (MAP), the keys to the Locked Room (KEYS), the Locked Room door note (LDN), and Thorne's archive, including the Mirror Lake missing-person file (Case 19).

Several additions exist to ground speculation that the original material left unsupported. The questions raised by the starter folder decide which paper trail players pursue. In the initial draft, nothing described Arthur as an ordinary man with no enemies or debts, which left open a search for a motive in the victim's life, a path the case was never designed to support; the background profile (E22R) was written before the official rehearsals to close it. Similarly, some participants grew suspicious of Meredith Gable and her statement. Because there was no paper trail to follow and no way to question the witness, the wording of her statement was adjusted and the 911 transcript added, so that speculation would stay within paths the case can answer. The aim is that the questions players are likely to ask are covered by the case, even when their interpretations differ.

Some rehearsal requests were deliberately left unsatisfied. Participants repeatedly asked to call phone numbers found in the reports, which would have extended the case beyond its designed scope. In the digital prototype, Miller answers such requests in character, saying that the report would take days to process or that the call would lead nowhere, and points the player back to the available reports. Letting players dial the numbers they find is a plausible extension for future work.

The corpus is not considered final. Further playtesting may reveal recurring questions the case does not answer, or deductions it does not cover, and those would call for new reports or changed details.

### 7.1.2 Revised Spatial Narrative

The tabletop format confined the rehearsals to four abstract rooms, yet several participants tried to inspect the precinct, open doors, or enter rooms that were not represented. A navigable 3D precinct would make such exploration an explicit affordance. The digital prototype therefore expands the precinct to a limited set of explorable rooms, each with a narrative and epistemic function, while keeping the scope manageable (Figure X). Chapter 8 describes each room as implemented.

| |
| ----- |
| |
| *\[Figure X — Planned layout of the digital precinct.\]* |

Two rooms were added, and with them a small addition to the authored case. The Dream Sequence requires Stoker to inject himself with Somnoryl-μ, which raised a question of plausibility: why would a detective carry an auto-injector? The answer was to give Stoker a mold and dust allergy, which justifies an auto-injector and an adrenaline vial. The allergy is specific to the digital prototype; it was not part of the rehearsals, in which participants were simply handed the auto-injector.

* **The Bathroom** gives the player a private place to take the drug. Its isolation matters: the plan was that taking the drug in a public room would have institutional consequences, while taking it in private would not.
* **The Locked Room** is Thorne's neglected archive, holding the paper trail he gathered before his resignation, including the Mirror Lake file. Its dust triggers Stoker's allergy, so entering it forces the player to combine the auto-injector with the adrenaline vial under time pressure. The room serves several purposes at once: it holds the second layer's material, it justifies the adrenaline vial, it teaches that combining two items is a meaningful action, and it suggests that the auto-injector could also be used with the Somnoryl-μ vials.

The function of each room was first set out in the base architecture (Section 7.2) and then implemented in the prototype (Section 8.3).

## 7.2 Base Architecture: A Petri Net–Inspired State Machine

The game's logic was modeled as a Petri net adapted to video-game states, then converted into a tabular state-machine reference that guided the first implementation. The model had to support a non-linear investigation that players could explore in any order, remain open to later revision, converge on an ending, and return every system to its starting state when a run was over.

### 7.2.1 The Architectural Problem

The prototype needed an architectural layer to coordinate several interdependent systems. Acquiring evidence determines which dialogue options are available. Dialogue outcomes set narrative flags. Flags gate access to rooms, and access to rooms produces new evidence. A global time limit constrains the whole process. In the rehearsals, the facilitator resolved these dependencies live; a digital prototype cannot rely on improvised resolution, so the architecture had to make the conditions of every interaction explicit and enforceable.

Conventional scripting does not provide the legibility this requires. When a system contains many interdependent conditions, imperative code hides the relationships between them: a failure may originate in any of several systems, and the designer has to reconstruct the causal chain by reading many scripts. A Petri net treats state as an explicit marking and each transition as an explicitly gated event, so the conditions of progression are visible rather than implicit.

The net served as a conceptual model of the major systems, their entry and exit conditions, the flags through which they communicate, and the main paths of progression from the introduction through the investigation to the ending. It was not an exhaustive specification that the implementation followed to the letter. It should be read in two registers: as the model that gave the prototype a coherent structure, and as a working reference that was continually reconciled with the implementation. For the evaluation, this means it is a map of the intended design rather than a one-to-one description of the build.

### 7.2.2 Petri Nets and Their Adaptation

A Petri net is a modeling language for concurrent systems. It consists of *places* (conditions or states), *transitions* (events or actions), and *arcs* connecting them. A transition can fire only when all of its input places are marked; when it fires, it consumes tokens from its input places and produces tokens in its output places. Complex systems can therefore be modeled without scripting every combination of conditions and outcomes, because the current marking determines what can fire at any moment. The adaptation follows Araújo and Roque (2009), who use Petri nets to represent game systems and game flow through places, transitions, and tokens. Their approach suits interactions whose outcomes depend on several conditions and systems in which several processes develop at once.

| |
| ----- |
| |
| *\[Figure X — Mind Map of the System Architecture\]* |

| |
| ----- |
| |
| *\[Figure X — Mind Map of the Player's Actions\]* |

The notation was chosen after an earlier attempt failed. Two mind maps of the digital prototype (Figure X, Figure X), drawn in March, captured its intended features but offered no way to express state, preconditions, or transitions, and so could not model narrative states, flag dependencies, or parallel progression. The project then turned to Petri nets, which fitted the problem better than the common alternatives:

* **Flowcharts and decision trees** are inherently sequential. A detective game is not: the clock, the player's location, the inventory, and the active dialogue flags all change in parallel, and a flowchart cannot cleanly show two independent conditions that must both hold before a transition can occur.
* **Statecharts** handle transitions well but grow rapidly when many interdependent variables must be represented. Petri nets represent conditions as marked places, so the diagram stays legible without drawing every combination of states (Araújo & Roque, 2009).
* **Machinations** is designed for game economies: resource flows, feedback loops, and probabilities. The prototype is not an economic system but an epistemic one, built from discrete, condition-gated events and flag dependencies.

The model was drawn first on paper (Figure X) and then in draw.io (Figure X). Places represent progression conditions, interaction prerequisites, and exploration states. A condition is marked when it holds and unmarked when it does not. Transitions become enabled when their conditions are satisfied and fire when the corresponding player action or system event occurs; their consequences establish, preserve, or remove conditions that affect later interactions. The diagram distinguishes three project-specific kinds of place: preconditions, output places, and global room states.

| |
| ----- |
| |
| \[Figure X — Paper draft of the Petri net.\] |

| |
| ----- |
| |
| \[Figure X — Final Petri net in draw.io (full diagram in Appendix X).\] |

The net went through two versions that were later merged. The first covered the rooms: the states and interactions available in each, the movement between them, the computer terminal, and the planned interactions of the Bathroom, the Locked Room and the Dream Sequence (Figure X). The second expanded everything the player could do with Miller: every evidence request, the sequence for presenting the case, the suspects' reactions depending on which states held, and Miller's angry sequence, a consequence for wasting the available time or taking the drug outside the Bathroom that forces the player to present the case or be dismissed. The final net joined the two, connecting the interactions with Miller to the room model.

| |
| ----- |
| |
| \[Figure X — Petri-Net Diagram of the Rooms and Sequences\] |

| |
| ----- |
| |
| \[Figure X — Petri-Net Diagram of Interactions with Miller\] |

The net was a design notation, not an object of formal analysis. Its purpose was to think through the conceptual logic of every sequence and interaction in advance, so that unreachable states, contradictory flags, and soft-locks could be anticipated before implementation. Compared with the finished prototype, it is incomplete. Implementing and testing the mechanics revealed missing cases, and the build contains many more fallbacks and safeguards than the net anticipated. The net also deliberately leaves out the inventory system and the dialogue engine, apart from a few linear dialogue sequences. Those systems were designed separately (Section 7.3), and the development time was better spent building them than diagramming them.

### 7.2.3 The State-Machine Reference

Once drawn, the net was converted into a reference document that translates the graph into tables of states, transitions, and acquisition logic (Appendix X). The document has six sections:

1. **Game flow states** list every room state and persistent game state, answering where the player can be and what each location exposes. For example, the Evidence Room exposes the case folder, the computer, the Locked Room door, the corridor door, and the window.
2. **System-level state flags** list every persistent systemic condition, such as the completion of the introduction, the activation of the inventory, the start of the clock, and whether the dream has been experienced. These describe the operational state of the prototype as well as its narrative state.
3. **Linear sequence events** trace the introduction step by step, from the first briefing with Miller to the activation of free movement.
4. **The interaction logic table** lists every clickable object, dialogue trigger, computer submission, and countdown, with its preconditions and its resulting state or flag. It was the main debugging reference, because any failed interaction could be traced to a specific unmet precondition.
5. **Inventory and evidence acquisition** lists every transition that produces an item, by acquisition method: starter files, reports from the computer, items obtained through Miller, items obtained through events, and consumable items. It makes the evidence economy explicit, including which items require a department tape, which are delayed, and which are consumed on use.
6. **Ending and outcome logic** describes the entry gate of the accusation, its reaction and outcome phases, the conviction flags it can set, and the terminal states that can end the game.

The reference guided the first implementation of the architecture in Unity. It was not kept up to date afterward: once the base architecture existed in Unity, changes were made directly in the build, and the document became a record of the planned design.

### 7.2.4 A Concrete Trace

The following trace, from the opening briefing to the first interrogation, shows how the architecture coordinates evidence, dialogue, space, and time. It describes the planned version of the net; some values were later changed in the build, notably the length of the investigation (from 36 to 24 hours) and the processing time of the trace analysis (from 4 to 8 hours), as well as the mechanic of acquiring the requested evidence that is instead acquired automatically once the countdown is finished (Section 8.1.6).

| |
| ----- |
| |
| *\[Figure X —Petri-Net Diagram of the Initial Linear Sequence\]* |

The game begins with GameStarts, which sets *INITIAL\_SEQUENCE\_STARTED* and fires Miller's first briefing, *MILLER\_BRIEF\_00*. When it completes, *POST\_BRIEF\_00* is set, the case folder is acquired *(CASE\_FOLDER\_ACQUIRED)*, and the second briefing, *MILLER\_BRIEF\_01*, plays. *INITIAL\_SEQUENCE\_COMPLETE* is then set, the screen fades into gameplay, *SLOTS\_INVENTORY\_ENABLED* is set, and the player enters *STATE\_EXPLORING\_EVIDENCE\_ROOM. INTERNAL\_CLOCK\_STARTS* begins the countdown (Figure X).

| |
| ----- |
| |
| *\[Figure X — Petri-Net Diagram of Equipping PE in Slot B \]* |

| |
| ----- |
| |
| *\[Figure X — Petri-Net Diagram of the computer terminal \]* |

The player then click on the inventory icon ClickOn.Inventory.Icon \[OR\] Trigger.Key.E, that sets the states of *DISPLAY\_INVENTORY\_WINDOW and DISPLAY\_ALL\_CLUES* click on the Elara's Portrait (PE) card *ClickOn\_PE*, that sets *PE.SELECTED* , and clicks to equip on Slot B *Equip.SlotB* , setting Elara's Portrait (PE) state to equipped *PE\_EQUIPPED*.

The player clicks the computer, which sets *DISPLAY\_COMPUTER\_WINDOW*, and equips the Medical Unit Tape (MU) with Elara's Portrait (PE). The ´*CHECKING\_REQUIREMENTS\`* node evaluates the combination, the acquisition transition for the Elara’s Barefoot Condition report fires, and *E4R\_ACQUIRED* is set. The same is done to set Elara's Feet Condition (Photo Print) (E4-C) to *E4-C\_ACQUIRED* using newly acquired Barefoot Condition report (E4R) with the same Medical Unit Tape (MU). (Figure X).

| |
| ----- |
| |
| *\[Figure X — Petri-Net Diagram of the Observation Room and Inquiry for E4-TRACE \]* |

The player then walks through the corridor to the Observation Room, approaches Miller, and equips Elara's medical record (E4R). Miller's inquiry dialogue fires and starts the countdown for the trace analysis (E4-TRACE) (Figure X).

| |
| ----- |
| |
| *\[Figure X — Petri-Net Diagram of the Interrogation Room Locked \]* |

| |
| ----- |
| |
| *\[Figure X — Petri-Net Diagram of Requesting to bring in Elara for Interrogation \]* |

| |
| ----- |
| |
| *\[Figure X — Petri-Net Diagram of the Interrogation Room with Elara \]* |

At the Interrogation Room door, *CHECKING\_INTERROGATION\_ROOM\_STATUS* evaluates whether a suspect is ready. Because the player has not yet asked Miller to bring a suspect in, using either suspect's portrait (PE or PK), the flag is not set: entry is denied, and Stoker remarks that he should call a suspect first (Figure X).

The player returns to Miller and equips Elara's portrait. *ELARA\_IN\_IR* is set, the player can enter the Interrogation Room, and Elara can now be questioned with the two-slot system (Figure X).

| |
| ----- |
| |
| *\[Figure X — Petri-Net Diagram of the Advancing the time 4h \]* |

| |
| ----- |
| |
| *\[Figure X — Petri-Net Diagram of going back to get the Trace Report \]* |

After Interrogating Elara, the player can then go back to Evidence Room, click on the chair *ClickOn.Chair,* and select the option with a slider to advance 4h. When the trace countdown completes, the player returns to Miller, his trace dialogue plays, and the trace analysis is acquired (Figure X).

| |
| ----- |
| |
| *\[Figure X — Full Petri-Net Diagram of the Trace \]* |

The trace shows each system operating independently while staying coordinated with the others through a shared set of flags.

### **7.2.5 Planning the Accusation Sequence**

The accusation is where the risk of automating deduction is greatest. An interface that checked the accusation before it was delivered would perform the interpretation the whole system is meant to leave to the player. The accusation therefore had to be a commitment, not a submission for marking: the player selects the suspect and the evidence that supports the accusation, and the story answers. This section describes the accusation as it was planned in the net; Chapter 8 describes the version that was built.

| |
| ----- |
| |
| *\[Figure X — The outcome sequence in the Petri net\]* |

In the rehearsals, the accusation was an open conversation with Miller. To keep the digital version within an achievable scope, it was planned as a sequence of rounds in which Miller questions the detective and the detective answers with evidence. At this stage, the net fixed the structure of the sequence but not its content. It reserved the rounds of questioning and the conviction flags they could set, without specifying what Miller would ask. The questions were written later, once the dialogue system and its logic chains had been developed (Section 7.3), and they are described with the version that was built (Section 8.2.2). What the net did specify was how the player enters the sequence, what happens when they fail it, and how the ending follows from the verdict.

The sequence was planned with an entry gate. When the player chooses to present the case, a requirements check evaluates whether enough evidence has been assembled. If it has, the first round of Miller's questions begins; if not, Miller sends the player back to the investigation. Conviction flags are set across the rounds of questioning, according to the evidence equipped in each.

Exhausting Miller's patience during the accusation was planned to have two outcomes. In an ordinary accusation, the panel closes and the player returns to the Observation Room. If the accusation was forced by Miller's angry sequence, exhausting his patience ends with Stoker's dismissal.

| |
| ----- |
| |
| *\[Figure X — The accusation sequence in the Petri net: the entry gate, and the regular sequence path (right), the rounds of questioning, and the two outcomes of exhausting Miller's patience (left).\]* |

After a successful accusation, the plan divided the ending into a reaction phase followed by an outcome phase, presented as a sequence of illustrated panels. The net tracked separate conviction flags for each suspect (Elara free, Elara as murderer, Elara as accomplice; Kae as murderer, Kae as accomplice, Kae convicted of gun possession), together with flags recording whether the player had shown the confession tape or the trace analysis. In the reaction phase, each suspect reacted to the verdict: a released Elara defended Kae or asked about him, depending on whether she had seen his confession, and Kae had four variants depending on the confession, the trace evidence, and Elara's fate. In the outcome phase, a panel showed each suspect's fate: Elara reunited with her parents or crying in a cell, and Kae either emotionally devastated or calm and accepting. In this plan, a conviction of Elara as an accomplice put her in a cell, which differs from the authored model, in which Elara is released whenever Kae is convicted (Section 5.5.2). The full reaction and outcome tables are given in Appendix X.

The panel sequence was later replaced by a playable scene in the precinct's cells. Once the dialogue engine existed, variations in the reactions could be authored as dialogue far more cheaply than as painted panels, and the cells gave the player a final space to walk through (Section 8.3). Throughout, the principle stayed the same: the sequence never tells the player whether the accusation is correct. It presents only Miller's response to the evidence offered, and the endings reflect the case Miller accepted.

### **7.2.6 Planning the Dream Sequence**

The Dream Sequence was planned branch of the net (Figure X). The player triggers it by equipping the auto-injector together with the Somnoryl-μ vials and acting on Stoker himself. Where the drug is taken matters. Inside the Bathroom, Stoker returns from the dream and the investigation continues. Anywhere else, his return sets the flag that starts Miller's angry sequence, which forces a confrontation that can end in dismissal.

| |
| ----- |
| |
| *\[Figure X — Dream Sequence and the different ways to trigger the sequence : 1\. Dream Sequence; 2\. Inside the Bathroom; 3\. Anywhere else \]* |

Inside the dream, the player follows a light toward the entity, whose words are given in Section 5.2.9. The player can answer with one of two questions, "Who are you?" or "What is the meaning of all this?", and both lead to the same reply. The entity ends the encounter, and Stoker wakes.

The net mapped the prototype's states and interactions in detail, but it was not the right tool for every line of reasoning a player might pursue in conversation. Modeling each possible line of interrogation as places and transitions would have been neither feasible nor useful at this stage. The dialogue system was therefore designed separately, as a connected system that reads and writes the same flags.

## 7.3 Dialogue Narrative System

The dialogue system was conceived as a state-dependent engine organized around **logic chains**: authored lines of investigative reasoning that the player builds by presenting evidence. Unlike the Petri net, it was designed as a general system that could serve any narrative built on the Two-Slot Epistemic Interaction System, not only this case.

### 7.3.1 Design Objectives

The rehearsals had already shown that players naturally connect investigative questions to case evidence. Reviewing how participants paired items and phrased their inquiries also revealed recurring question patterns and lines of reasoning that the author would not have anticipated alone. The challenge was to build a scalable, non-linear dialogue system that could recognize a player's investigative intent from the evidence in the two slots within a given narrative context. Four objectives guided the design.

An alternative to automated deduction**.** The first objective was to address automated deduction directly. In many detective games, the player collects clues while the game performs the reasoning, or each clue acts as a key to a single predetermined lock, so that investigation becomes a sequence of mechanical unlocks rather than active reasoning (Larsen & Schoenau-Fog, 2020; Ingold, 2019). The system had to leave the interpretation to the player.

Authorial control without rigid branching**.** Three established approaches were considered and set aside:

* **Generative language models.** Generating questions and suspect responses with a language model at runtime would accommodate open-ended phrasing, but it would put narrative and character consistency at risk. In an investigation where every detail shapes the player's interpretation, an invented detail or an unscripted concession could undermine the case. Even when improvising as facilitator, the author had kept every answer within each character's constraints; giving up that control in a digital build would invite unpredictable failures of logic.
* **Branching dialogue trees and deduction engines.** The dominant approach in detective games relies on branching trees or inference systems that pre-compute a fixed solution path, so the player chooses among pre-authored branches whose evidential meaning is decided in advance. Scaling a tree across many narrative flags also creates a combinatorial burden, because whole conversations must be duplicated for every change of state.
* **Existing dialogue tools.** Tools such as Ink, Yarn Spinner, and commercial dialogue assets are built around that branching model: conversations authored as sequences of nodes and choices. None of them natively evaluates a proposal made of two evidence items against a character's history and the current story state, so adapting them would have meant rebuilding the core evaluation anyway, in addition to licensing costs for the commercial options. A custom engine built for the two-slot system was the more direct path.

**A balance between material and formal constraints.** The design aims at the balance that the neo-Aristotelian model of interactive drama identifies as the source of dramatic agency (Mateas & Stern, 2004; Laurel, 2014):

* **Material constraints from below** are provided by the Two-Slot Epistemic Interaction System, the evidence in the inventory, the Inquiry and Confrontation modes, and the suspects' inferable motivations. They give the player clear affordances for assembling an argument.
* **Formal constraints from above** are provided by dramatic probability, global narrative flags, threshold rules, and suspect resistance. As the player builds argumentative pressure, these rules narrow the space of dramatic probability toward a crisis, whether in a suspect's arc or in the final verdict.

**Authorability within scope.** The thesis is a solo project with a bounded development window. A solution requiring an AI reasoning engine, a real-time drama manager, or authoring that grows exponentially with the narrative's branches would not have been achievable.

The logic chain was the author's own response to these objectives. It addressed two problems at once: the combinatorial explosion of possible evidence pairings, and the friction of exact evidence matching in games such as *Ace Attorney*, *Danganronpa*, and *L.A. Noire*, where a sound deduction fails because the player presented a different, equally relevant item. A logic chain lets a range of evidence serve the same argument, while still allowing an exact match to be required where the context demands it, and it can be extended as playtesting reveals lines of reasoning the author missed.

### 7.3.2 System Overview

The system can be understood through four groups of concepts: what the player brings to a conversation, what the author prepares, what the system remembers about each suspect, and which rules decide when the story reacts. The definitions here are conceptual; Chapter 8 describes how they were implemented and where the implementation expanded on this plan.

| |
| ----- |
| |
| *\[Figure X — System Overview Diagram\]* |

#### What the player brings

* **Evidence.** The documents, reports, recordings, and other material collected during the case form the player's vocabulary in an interrogation. The player never names a topic; they decide which items belong together.
* **The two slots.** The player equips up to two items, in Slot A and Slot B, and the same item cannot occupy both. The questions available depend on this choice: one item opens one set of questions, and the same item paired with another can open different ones. The player decides what to put on the table, and the system surfaces the questions that choice makes possible.
* **Inquiry and Confrontation.** These are two ways of approaching the same evidence. Inquiry is soft probing: asking what an item means and gathering the suspect's account. Confrontation is accusatory pressure: pointing at a contradiction. Every step of a line of reasoning belongs to one mode, so moving an argument forward may require switching modes partway through it.
* **The conversational proposal.** This is the unit the system evaluates each time the player acts: the equipped evidence, the chosen mode, and the suspect addressed, read against that suspect's history and the current story state.

#### What the author prepares

* **Logic chains.** Authored lines of investigative reasoning, such as "prove the suspect was at the scene." A chain is an ordered set of steps that the player builds across one or more conversations; it is not a rigid conversation tree. Each suspect has several chains, and the evidence the player presents decides which one opens. Once the player is inside a chain, the others are set aside until it ends or breaks. A chain can also stay unavailable until a story flag is set or earlier steps have been visited.
* **Dialogue nodes.** Each node is one step in a chain's argument. It defines its mode, the evidence that advances it, the wider set of evidence related to it, and the questions and responses attached to it. The first time a question is asked, the suspect gives a base response; on later visits, a variation.
* **Evidential fit.** For any node, the equipped evidence falls into one of three categories. *Advancing evidence* matches what the step requires and surfaces its main question; two items authored to work together rank above either item alone, so the more specific the proposal, the higher its priority. *Related evidence* is relevant to the same line of reasoning; it surfaces additional questions and keeps the argument alive. *Out-of-range evidence* matches nothing: outside a chain it produces no question, and inside a chain the suspect deflects, which costs patience.
* **Evidence interactions.** Baseline reactions to an item or a pair that exist outside any chain. They are always available, never cost patience, and are hidden when a chain question already covers the same evidence. They can also start delayed outcomes, such as an item that returns from processing hours later.
* **Slip events.** Moments when a suspect's cover story cracks or a meaningful fact is established. They are attached to specific questions and normally fire once per suspect. A slip can hand the player new evidence and set narrative flags, so it is the main way a conversation changes the rest of the game.

#### What the system remembers

* **Suspect memory.** Each suspect remembers which steps and questions have been used, which chain the conversation is in, and a bookmark of where each chain stopped. The bookmark lets the player resume a line of questioning, and this memory is what lets a cover story persist across several interrogations.
* **Patience.** A suspect's social willingness to endure questioning. It falls when the player, in the middle of an argument, presents evidence that does not fit. The first misstep gets a diminished response, and a second consecutive misstep breaks the chain. At zero, the suspect stops engaging and a cooldown measured in in-game time begins, after which patience is restored. Repeated depletions escalate: first a warning, then, at the limit, the story intervenes.
* **Strength.** A suspect's accumulated argumentative pressure. It grows when the player's questions advance a chain: by default, each Confrontation question adds one point and Inquiry questions add none, unless the author specifies otherwise. Each question counts once, and strength is never reset.
* **Narrative flags.** Global facts about the story state, each either true or false. Slip events, evidence acquisition, and patience events set them; chains, questions, suppression rules, narrative rules, and endings read them.

#### What the system decides

* **Threshold-based narrative rules.** High-priority background evaluators that run whenever a flag or a strength value changes. A rule's conditions can require flags to be set or unset and a named suspect's strength to reach a threshold. When the conditions pass, the highest-priority rule plays a scripted sequence, once if so authored. Timing is deliberately cautious: a rule driven by strength waits for the current answer to finish, and any rule waits while another panel is open.
* **Scripted narrative sequences.** Authored, linear pages of dialogue that the system plays rather than the player prompting them, used for rule triggers, patience warnings, cooldown lines, and briefings.
* **Suppression and reset.** Two safeguards keep authoring manageable. Suppression retires chains and interactions once a flag shows they are obsolete, for example after a suspect has already reacted to an item. After certain events resetting certain flags, interactions and chains so the player can revisit or retry a certain sequence or event. Both switch existing content on and off by state, so conversations do not have to be duplicated for every change of state while also allowing mechanisms to prevent narrative dissonance.

#### The player interaction loop

The loop has five moments, repeated for as long as the investigation continues:

| |
| ----- |
| |
| *\[Figure X — The player interaction loop diagram\]* |

1. **Frame a proposal.** The player approaches a suspect, chooses Inquiry or Confrontation, and equips zero, one, or two items. If the suspect has run out of patience, the conversation does not open, and only a short fallback line plays.
2. **The system reads the proposal.** It compares the evidence and mode with the suspect's chains, memory, and the current flags, and builds the list of questions the proposal supports, from the most specific to the most generic. A resumable line of questioning and paired items come first, single items and baseline reactions follow, and the deflecting weak question comes last. Nothing the proposal does not support appears.
3. **Commit to a hypothesis.** The player chooses one of the questions. This is where the player's interpretive work lies: deciding which evidence to pair and which question to press.
4. **The suspect responds.** If the question advances a chain, the suspect answers, the chain moves on, memory is updated, and strength may rise. If the question triggers a slip, new evidence or flags enter the game. If the evidence was out of range, patience drops and the suspect deflects.
5. **The world reacts.** Flags gate or suppress other chains, and counters cross thresholds, so patience warnings fire and narrative rules interrupt with scripted sequences. The player returns to the first step facing a changed suspect, possibly with new evidence.

In terms of the neo-Aristotelian model, the first three moments are where the material constraints operate, because they are what the interface lets the player express. The last two are where the formal constraints operate, because they decide how the story answers. The system never declares a hypothesis correct; it only lets the suspect yield or resist. The same principle must hold at the end of the investigation, in the accusation sequence, where the player commits to a theory and the resolution follows from it (Section 7.2.5).

### 7.3.3 Trade-Offs Accepted

The design accepts five trade-offs, stated here so that the evaluation can test them.

* **Authored content over emergent content.** The player cannot ask questions the author did not anticipate, which constrains the range of investigative expression. The system does not try to cover every possible question. It rewards the player with knowledge based on the evidence and flags they have established, guides them toward better lines of reasoning, and uses the characters' responses to answer, at least partly, questions the player could not ask.
* **Legibility over mystery.** The system communicates which evidence unlocks which questions, but not what the evidence means. This separation between the legibility of the rules and the openness of interpretation was central to the rehearsal findings (Section 6.4.3).
* **Evidence-bound reasoning over free-form reasoning.** The player's expression is limited to the evidence they have acquired. This is the price of progression gated by evidence.
* **Intent inferred from evidence over intent expressed in words.** The system recognizes what the player means from the evidence and mode, not from how they would phrase it. This makes recognition reliable and keeps the suspects' answers under authorial control, which was the reason for rejecting generative models. It also means that two players with different intentions who equip the same items in the same mode receive the same questions.
* **Graded outcomes over binary success.** The system never declares a hypothesis correct or incorrect. Responses vary in degree: a suspect answers, resists with a diminished response, or slips and concedes something. Strength accumulates, flags combine, and the investigation ends in one of several outcomes rather than a single solved state. Failure is rarely final within a conversation, because patience recovers and chains can be resumed; it becomes consequential only as its cost accumulates, for example when repeated depletions bring Miller to intervene.

Two conditions follow from these trade-offs. Because the system is not generative, its success depends on the quality of its writing: questions and responses must be meaningful enough to guide players toward a more solid theory than the one they started with. And because no author can anticipate every line of reasoning, the chains require continuous playtesting to find and cover the ways players try to express themselves. These trade-offs are not weaknesses to be hidden. They are the conditions under which the prototype operates, and Chapter 9 examines whether players experienced them as acceptable constraints on investigative agency or as limitations that undermined it.

## 7.4 Interface and Presentation Planning

The last part of the planning settled how the investigation should look and feel, and how the player would act within it. These decisions had to be made before development because they constrained the project's scope, its asset pipeline, and the usability of the dialogue system. This section documents the design intent, the interaction problems identified in the rehearsals, and the two iterations that led to the implemented interface. It describes planning, not the build: the concrete behavior of each panel, including drag rules, hover states, timings, and final layouts, is specified in Chapter 8\. The figures pair early sketches with later layouts, and these pairs are part of the RtD evidence for this chapter.

### 7.4.1 The Feel of the Game

The first decision concerned perspective. The original proposal had imagined navigation in an isometric 3D view (Section 5.2.1), and the planning kept it, because the investigation designed in the previous sections depends on space. The precinct is not a backdrop: rooms gate access to documents, clues are placed at the stations where the institution would keep them, suspects are met in different rooms as the case develops, and every move between leads takes time. An elevated three-quarter view shows a room, its doors, and the objects in it at once, so the layout of the precinct can carry part of the investigation (Section 7.1.2). Six further reasons supported the choice:

* **It supports exploration.** The rehearsals had shown participants' interest in exploring the precinct: they tested doors and asked about spaces that had not yet been modeled (Section 7.1.2). A navigable view lets the player move freely, find documents where they are kept, and see who is in which room.
* **It can grow.** A single modular 3D environment can be extended room by room, and the same character models and animations serve every room and every state of the case.
* **It fits the development window.** Free 3D models, animations, and characters could be used as placeholders and replaced if the project continued, so that production time could go to the systems the research evaluates.
* **It allows a hybrid 2.5D pipeline.** Because the camera angle does not change, every surface is seen from a known direction. The lighting can therefore be planned and largely baked in advance, keeping dynamic lights for the moments that benefit from them and saving performance. The same fixed view would later for future improvements allow hand-painted textures to serve as the base color of the 3D meshes, with Unity's lighting adding light and shadow on top, which keeps open the hand-painted look of the original proposal.
* **It works as a stage.** The camera keeps a respectful distance from the action, so each room is framed as a stage on which suggestion does much of the work. Characters do not need detailed geometry or complex animation to convey the intended experience: placement and light carry the scene, while what the characters think and say is communicated through text, allowing also the descriptions and some interactions, environments and scenes to be suggested through text using the built Dialogue Narrative System (Section 7.3).
* **It puts atmosphere before simulation.** Stepping away from photorealistic simulation lets the limited time go into other aspects such as lighting, painterly environments, writing, mood, music, sound effects etc. in order to communicate the desired experience.

The asset production and camera framing that followed from this decision are described in Chapter 8\. The perspective settled how the player would move through the case; the interface had to settle how they would reason within it, by turning the two slots rehearsed on the table into something the player could see and use on screen.

### 7.4.2 Interaction Design Problems

In the rehearsals, the two slots had become the middle ground between the system recognizing the player's intention and the player presenting the evidence they wanted to show in a given context. The interface therefore had to support three things at once: expressing an investigative intention through Inquiry or Confrontation, organizing the case, and feeling the persistent pressure of the clock, which was planned to remain visible at all times. Within that brief, the planning centered on three problems.

| |
| ----- |
| |
| *\[Figure X — Evidence Cards.\]* |

First, evidence cards had to be distinct yet recognizable. There were many items, most of them reports in similar formats, and in the rehearsals the facilitator often had to help participants find the document they wanted to present. Each card therefore had to signal quickly which report or object it stood for, without the player reading the full title each time (Figure X). The cards were designed around images. Each object card shows a hand-painted representation of the object, and each report card shows the report behind the image of the object it concerns, so that a revolver card and its firearm record read as a pair. The card layouts were designed in Figma and the artwork painted in Photoshop.

Second, equipping evidence had to be quick but not frictionless. It had to be fast enough to express an intention during a conversation, but not so effortless that players could test combinations endlessly to see whether something new appeared. The plan was to equip evidence by dragging it into a slot, mirroring how participants had moved cards on the table.

Third, players had to be able to organize evidence their own way. Participants had sorted evidence by suspect, by theory, and by timeline. The interface needed tools that would support this sorting without performing any deduction for the player.

### 7.4.3 First Iteration: Side-by-Side Dialogue and Case Folder

The first iteration divided the screen into two parts (Figure X). The left side held the dialogue and the two slots, and the right side held the inventory and the clock. Influenced by the layout of *Disco Elysium*, the arrangement kept dialogue from blocking the view of the scene while letting the player read and drag evidence into the slots (Figure X).

| |
| ----- |
| |
| *\[Figure X — First Iteration Layout Design: Left side \- dialogue and the two slots; Right side inventory and the clock\]* |

| |
| ----- |
| |
| *\[Figure X — First Iteration Layout Design: Inventory Folder Layout\]* |

| |
| ----- |
| |
| *\[Figure X — First Iteration Layout Design: Inspection panel. \]* |

Dialogue appeared in a single column, with questions and responses logged together. Because the dialogue system had not yet been designed, the options were simply the evidence chosen and the intention pursued: Inquiry, Confrontation, or end conversation. This first concept was abandoned because it was too limited and obscured the player's choice in the dialogue.

The inventory was designed to resemble a police case folder (Figure X). It let the player consult the case while keeping the dialogue in view, and drag evidence from the folder into the slots in a way that mimicked the tabletop. An inspection panel let the player zoom and pan around a document and organize evidence into folders, as participants had done on the table (Figure X).

### 7.4.4 Second Iteration: Centering the Investigative Act

The second iteration moved the player's action to the center of the screen and is close to the interface described in Chapter 8\.

| |
| ----- |
| |
| *\[Figure X — Second Iteration Layout Design: Main Dialogue/Interaction panel\]* |

The dialogue affordances became part of the main panel. The player could switch between Inquiry and Confrontation within it, and the questions shown depended on the equipped evidence, following the logic of Section 7.3. The player could also scroll back through the conversation. A quick menu let evidence be dragged into the slots from either the inventory or the player's chosen folder, and a conversation archive let the player revisit earlier exchanges and see which evidence had prompted each one (Figure X). The archive was meant to support reflection: it lets players reconstruct their own line of reasoning without the system interpreting it for them.

| |
| ----- |
| |
| *\[Figure X — Second Iteration Layout Design: Conversation Archive\]* |

The inventory became the detective's case file. It could open to the full list of evidence or to the player's chosen folder, and it covered the whole screen when open (Figure X). The important change was that players could organize folders and equip evidence without closing the inventory, so sorting and arguing became one workflow. A compact display in the top-left corner held the clock and the icons that open the inventory and folders.

| |
| ----- |
| |
| *\[Figure X — Second Iteration Layout Design: Inventory\]* |

| |
| ----- |
| |
| *\[Figure X — Second Iteration Layout Design: Inventory Folder\]* |

| |
| ----- |
| |
| *\[Figure X — Second Iteration Layout Design: Inspect Mode\]* |

| |
| ----- |
| |
| *\[Figure X — Second Iteration Layout Design: Read Mode\]* |

Inspecting and reading were planned as a close-up mode for evidence, with note-taking, page navigation, and controls for equipping. Their concrete layout belongs to Chapter 8; the principle that matters here is that inspecting evidence should feel like handling a document, not like opening a database entry.

### 7.4.5 Design Principles Carried into Implementation

The planning produced five principles that constrain the implementation described in Chapter 8:

1. Evidence must be legible at a glance, because choosing which evidence to put forward is the player's main expressive act.
2. Equipping should involve deliberate friction, by dragging rather than instant selection, so that the player commits to a proposal rather than testing combinations passively.
3. Organization tools should help the player sort and retrieve evidence without performing deduction for them.
4. The dialogue context and the clock should remain available while the player works with evidence.
5. The interface should never confirm an interpretation in advance; it should let the player commit to a hypothesis and let the story answer.

| |
| ----- |
| |
| *\[Figure X — Second Iteration Layout Design: Dialogue Panel HTML, CSS, JavaScript adaptation\]* |

| |
| ----- |
| |
| *\[Figure X — Second Iteration Layout Design: Inventory UI HTML, CSS, JavaScript adaptation\]* |

Because Unity's UI Toolkit follows a logic similar to HTML and CSS, the layout and behavior of the interface were first prototyped as a simplified web page in HTML, CSS, and JavaScript, then adapted to UI Toolkit (Figure X). The web prototype mainly established the layout and the organization of the elements; Chapter 8 notes what changed in the adaptation.

## 7.5 Summary

This chapter documented how the rehearsed experience was planned as a digital prototype, across four objectives.

* **Narrative.** The evidence corpus was corrected and extended so that players' theories would rest on intended ambiguity rather than material errors, and the precinct was expanded to six rooms, with the Bathroom and the Locked Room carrying the Dream Sequence and Thorne's archive.
* **Architecture.** The game's logic was modeled as a Petri net–inspired state machine and converted into a state-machine reference. It served as a conceptual map of states, conditions, and flags and was continually reconciled with the implementation, not followed as a rigid specification. The accusation sequence and the Dream Sequence were planned within it.
* **Dialogue.** A state-dependent dialogue engine built on logic chains was designed to recognize investigative intent from the evidence in the two slots, balancing the material affordances of the interface against the formal constraints of the narrative, and accepting stated trade-offs in exchange for authorial control.
* **Interface.** An isometric 3D presentation and a centered interaction panel were chosen, guided by five principles: legible evidence, deliberate friction, organization without deduction, persistent context, and no confirmation of interpretation.

Planning and implementation overlapped throughout, and that overlap shaped both. Chapter 8 describes the digital prototype as built: how these plans were realized, where the implementation departed from them, and what the evaluated build contains.

# \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \- \-

# 8\. Playtesting

# 9\. Results

# 10\. Discussion and Implications

# 11\. Conclusion

# Bibliography {#bibliography}

Aarseth, E. (2012). A narrative theory of games. In *Proceedings of the International Conference on the Foundations of Digital Games*.

Aarseth, E. J. (1997). *Cybertext: Perspectives on ergodic literature*. Johns Hopkins University Press.

Adventuregamesfan. (2011, January 21). *Blade Runner walkthrough part 10a \- Crystal* \[Video\]. YouTube. [https\://www\.youtube.com/watch?v=ncKKqWNVpUE](https://www.youtube.com/watch?v=ncKKqWNVpUE)

Alborov, B. (2015, March). *Illusion of choice is better than choice: Choices and illusions as narrative mechanics*.

Blade Runner \[Video game\]. (1997). *MobyGames*. [https\://www\.mobygames.com/game/341/blade-runner/](https://www.mobygames.com/game/341/blade-runner/)

Blade Runner. (n.d.). *LPArchive*. [https\://lparchive.org/Blade-Runner/](https://lparchive.org/Blade-Runner/)

Blade Runner (1997 video game). (n.d.). *Blade Runner Wiki*. [https\://bladerunner.fandom.com/wiki/Blade\_Runner\_(1997\_video\_game)](https://bladerunner.fandom.com/wiki/Blade_Runner_\(1997_video_game\))

Bommarito, C., & Dunlap, K. (2014). Dream lucidity: Yume Nikki and learning the empathy dreamscape. *International Journal of Gaming and Computer-Mediated Simulations, 6*(3), 35-49. [https\://doi.org/10.4018/ijgcms.2014070103](https://doi.org/10.4018/ijgcms.2014070103)

Bosman, F. (2014). *To dream a game: Dreams as interactive narrative devices in digital games*.

Cepek, R. (2014). *Stages of belief: The nature of audience response in medieval and early modern drama* \[Doctoral dissertation, Duquesne University\]. Duquesne Scholarship Collection.

Chen, L., Dowling, D., & Goetz, C. (2012). At the nexus of ludology and narratology: Advances in reality-based story-driven games. In *Proceedings of the International Conference on the Foundations of Digital Games*.

Ciobanu, E. (2016). Noah's wife in the flood plays: The body of argument. *Medieval Drama Studies, 6*, 256-261.

Crogan, P. (2002). Blade runners: Speculations on narrative and interactivity. *The South Atlantic Quarterly, 101*(3), 639-657.

Dechering, A., & Bakkes, S. (2018). Moral engagement in interactive narrative games: An exploratory study on ethical agency in The Walking Dead and Life is Strange. In *Proceedings of Foundations of Digital Games (FDG)* (pp. 1-10).

Donnelly, M. (2015). *We live inside a dream*.

Eco, U., & Sebeok, T. A. (Eds.). (1983). *The sign of three: Dupin, Holmes, Peirce \- Advances in semiotics*. Indiana University Press.

Fernández-Vara, C. (2009). Shaping player experience in adventure games: History of the adventure game interface. In *Breaking new ground: Innovation in games, play, practice and theory. Proceedings of DiGRA 2009 Conference* (pp. 210-226).

Fernández-Vara, C. (2011). Game spaces speak volumes: Indexical storytelling. In *Proceedings of DiGRA 2011 Conference: Think Design Play*. Digital Games Research Association.

Fernández-Vara, C. (2016). The inescapable intertextuality of Blade Runner: The video game. In C. Duret & C.-M. Pons (Eds.), *Contemporary research on intertextuality in video games* (pp. 17-34). IGI Global. [https\://doi.org/10.4018/978-1-5225-0477-1.ch002](https://doi.org/10.4018/978-1-5225-0477-1.ch002)

Fernández-Vara, C. (2018). Game narrative through the detective lens. In *Proceedings of DiGRA 2018*. Digital Games Research Association.

Frasca, G. (1999). *Ludology meets narratology: Similitude and differences between (video)games and narrative*. [http\://www\.ludology.org/articles/ludology.htm](http://www.ludology.org/articles/ludology.htm)

Frasca, G. (2009). Introduction to ludology. In B. Perron & M. J. P. Wolf (Eds.), *The video game theory reader 2* (pp. 35-44). Routledge.

Holmes, D. (2012). *A mind forever voyaging: A history of storytelling in video games*. CreateSpace.

IGN. (2010, June 8). *Blade Runner complete endings guide*. [https\://www\.ign.com/articles/2010/06/08/blade-runner-complete-endings-guide-1095108](https://www.ign.com/articles/2010/06/08/blade-runner-complete-endings-guide-1095108)

Infocom. (n.d.). *Invisiclues hints for Deadline* \[Adapted from original hint books\].

Ingold, J. (2019). *The burden of proof: Narrative deduction mechanics for detective games* \[Conference presentation\]. Game Developers Conference. [https\://www\.youtube.com/watch?v=--3meejDM-U](https://www.youtube.com/watch?v=--3meejDM-U)

Jenkins, H. (2004). Game design as narrative architecture. In N. Wardrip-Fruin & P. Harrigan (Eds.), *First person: New media as story, performance, and game* (pp. 118-130). MIT Press.

Jenkins, K. M. (2014). *Choose your own adventure: Interactive narratives and attitude change* \[Master's thesis, Ohio State University\].

Juul, J. (2001). Games telling stories? A brief note on games and narratives. *Game Studies, 1*(1). [http\://www\.gamestudies.org/0101/juul-gts/](http://www.gamestudies.org/0101/juul-gts/)

Juul, J. (2005). *Half-real: Video games between real rules and fictional worlds*. MIT Press.

Kappler, E., & Mellqvist, S. Z. (2022). *Meaningful choices: A closer look at the choice design of Detroit: Become Human* \[Degree project, Uppsala University\].

Karhulahti, V.-M. (2012). Feelies: The lost art of immersing the narrative. In *Proceedings of DiGRA Nordic 2012 Conference: Local and Global – Games in Culture and Society*.

Kretzschmar, M., & Raffel, S. (2019). *The history and allure of interactive visual novels: Dōjin game production from Japan*. McFarland & Company.

Larsen, B. A., & Schoenau-Fog, H. (2020). Making the player the detective. In *Proceedings of the International Conference on the Foundations of Digital Games (FDG '20)* (pp. 1-8). ACM.

Laurel, B. (2014). *Computers as theatre* (2nd ed.). Addison-Wesley.

Leitch, T. (2020). The many pasts of detective fiction. *Crime Fiction Studies, 1*(2), 147-162.

MandaloreGaming. (2018, December 20). *Blade Runner (1997) \- Retrospective review* \[Video\]. YouTube. [https\://www\.youtube.com/watch?v=3bvaYGcPjPM](https://www.youtube.com/watch?v=3bvaYGcPjPM)

Mateas, M., & Stern, A. (2004). Façade: Interaction and narrative. In N. Wardrip-Fruin & P. Harrigan (Eds.), *First person: New media as story, performance, and game*. MIT Press.

Mateas, M., & Stern, A. (2005). Façade: Build it to understand it: Ludology meets narratology in game design space. In *Proceedings of DiGRA 2005 Conference: Changing Views – Worlds in Play*.

McCoy, J., Treanor, M., Samuel, B., Reed, A. A., Mateas, M., & Wardrip-Fruin, N. (2013). Prom Week: Designing past the game/story dilemma. In *Proceedings of the 8th International Conference on the Foundations of Digital Games*.

Montfort, N. (2003). *Twisty little passages: An approach to interactive fiction*. MIT Press.

Murray, J. H. (1997). *Hamlet on the holodeck: The future of narrative in cyberspace*. Free Press.

Nguyen, C. T. (2020). *Games: Agency as art*. Oxford University Press.

Norman, D. A. (2013). *The design of everyday things* (Rev. and expanded ed.). Basic Books.

Palmour, R. (2021). *Video games are where the detective story has always belonged: The progression of detective stories into video games* \[Master's thesis, Georgia College\].

Rennick, S., & Roberts, S. (2024). Improving optionality in video game dialogue with trope-informed design. *Game Studies, 11*(2).

Rittenhouse, B., Gasque, T. M., Tang, K. X., & Murray, J. (2023). Structures of interaction for creating dramatic agency in epistemic narratives: Return of the Obra Dinn and Telling Lies as design exemplars. *Entertainment Computing, 44*, 100520\.

Ryan, M.-L. (2013). Interactive narrative, plot types, and interpersonal relations. *Intersemiose Revista Digital, II*(4), 23-26.

Sajnani, N., Mayor, C., & Boal, J. (2020). Theatre of the oppressed. In D. R. Johnson & R. Emunah (Eds.), *Current approaches in drama therapy* (3rd ed., pp. 567-580). Charles C Thomas Publisher.

Sarian, A. A. (2023). ChoiceScript and developer-mediated self-curation. *Journal of Gaming & Virtual Worlds, 15*(1), 3-20.

Schmitt, N. C. (2004). Commedia dell'arte: Characters, scenarios, and rhetoric. *Text and Performance Quarterly, 24*(1), 55-73.

Siliconera. (2023, May 29). *The Portopia Serial Murder Case deserved so much better than what it got in 2023*. [https\://www\.siliconera.com/the-portopia-serial-murder-case-deserved-so-much-better-than-what-it-got-in-2023/](https://www.siliconera.com/the-portopia-serial-murder-case-deserved-so-much-better-than-what-it-got-in-2023/)

Stang, S. (2013). This action will have consequences: Interactivity and player agency. *Game Studies, 13*(2).

Sweeting, J. (2013). Illusions of choice in digital narratives. *Game Studies, 13*(2).

The Digital Antiquarian. (2012, March). *Deadline*. [https\://www\.filfre.net/2012/03/deadline/](https://www.filfre.net/2012/03/deadline/)

Tiippana, T. (2017). *The future of interactive literature* \[Bachelor's thesis, Kymenlaakso University of Applied Sciences\].

Tosca, S. (2000). Playing for the plot: Blade Runner as a paradigm of the graphic adventure game. *Dichtung-Digital, 1*.

Various artists. (n.d.). *Blade Runner (1997) \- Soundtrack* \[Video\]. YouTube. [https\://www\.youtube.com/watch?v=PUCm0LjN304](https://www.youtube.com/watch?v=PUCm0LjN304)

Worthen, J. R. (2019, March). *Disco Elysium and narrative superposition*.