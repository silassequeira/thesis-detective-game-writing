# 4. Design Proposal

## 4.1 Concept Overview

This chapter proposes a detective game in which player agency lies in constructing, testing, and revising interpretations of a case, and in the consequences those interpretations carry for the characters and the verdict, rather than in choosing between branching narrative paths. The proposal was developed into a prototype titled *Moonlight*, after the street name of the drug at the center of its case.

### 4.1.1 Conceptual Origins

The proposal grew from an interest in mysteries where an ordinary surface conceals a stranger layer that only some details reveal. *Twin Peaks* provided the model of a surreal layer beneath a realist investigation, communicated through dreams that hint at what cannot be stated directly. The first season of *Gravity Falls* showed how small, hidden details can point toward a larger mystery that is revealed only later. Among games, *Ace Attorney* and *L.A. Noire* each put evidence into action during dialogue, presenting it to characters to test what they say, which is the practice the Two-Slot Epistemic Interaction System builds on. *Disco Elysium* showed that a game centered on reading dialogue can be engaging, and contributed both its isometric presentation and the idea that the items a detective carries can open new options in conversation.

These influences led to a design question: how might an interactive investigation treat interpretation itself as a playable activity, and let the story answer to the interpretation the player commits to? Detective games commonly ask players to search environments, collect evidence, question characters, and reconstruct events. Dream sequences are often used to communicate psychological states, memories, or surreal information. The project explores what happens when both are brought into one investigative structure: factual, indexical evidence in the waking world, alongside symbolic and affective material in a dream.

### 4.1.2 The Design Problem: Automated Deduction

The design problem the project addresses is **automated deduction**: the player performs the actions associated with investigation, while the game performs most of the interpretive work that turns information into knowledge. The problem is identified in the literature reviewed in Chapter 2: that many detective games ask the player only to trigger the next step while the detective solves the case (Larsen & Schoenau-Fog, 2020); that they rely on "combination lock" designs in which the player must find the one input the game expects (Ingold, 2019); and that even ambitious games can remove deduction as a meaningful action, leaving the mystery unsolvable until the narrative allows it (Alborov, 2015; Section 2.5.4).

The problem appears when clues have predetermined meanings, when the protagonist explains their significance automatically, when progression depends on selecting an expected dialogue option, or when the structure of the game reveals the correct interpretation before the player has formed one. Under these conditions, a player can take part in an investigation without ever being responsible for building and testing a theory.

The proposal therefore moves investigative agency toward interpretation. The player must decide which information is relevant, which pieces of evidence can be meaningfully related, which questions those relations support, when more information is worth pursuing, and when a theory is supported well enough to justify an accusation. Agency is distributed across a sequence of investigative decisions rather than concentrated in explicit narrative branches.

### 4.1.3 Epistemic and Dramatic Agency

The proposal combines two kinds of agency. **Epistemic agency** is the player's capacity to perform nontrivial cognitive work: discovering, selecting, pairing, and interpreting evidence to build and test provisional hypotheses. **Dramatic agency** is the experience of taking action within a story and perceiving that action as meaningful, intelligible, and consequential (Laurel, 2014; Murray, 1997; Section 2.1). Here it covers what the player's conclusions do to the story: how the suspects respond under questioning, how far each one's arc develops, and the verdict that decides their fates.

The knowledge-based detective games discussed in Section 2.6.2 concentrate on the first. In *Return of the Obra Dinn*, *Her Story*, *Telling Lies*, and *Outer Wilds*, the player transforms their own knowledge, but the story they uncover is largely complete before they arrive, and understanding it does not change it. Games built on branching choices offer the opposite: the player changes the course of the story, but by selecting among options rather than by arguing for a conclusion. This proposal couples the two. In Ryan's (2013) terms, it joins an epistemic narrative, centered on the transformation of the player's knowledge, to an ontic one, centered on the transformation of characters and their world. The story of the crime remains fixed, but the story of the investigation responds to the player (Section 2.6), and its consequences can be reached only through epistemic work. A suspect yields because the player pressed the right contradiction with the right evidence; a verdict is delivered because the player built and defended the case behind it. Dramatic agency is earned through epistemic agency rather than offered beside it.

The player's freedom is allocated across four dimensions. Evidential and temporal freedom are exercised mainly over knowledge; interrogative and interpretive freedom are where knowledge turns into dramatic consequence:

1. **Evidential freedom:** choosing which documents, objects, and reports to examine and request.
2. **Interrogative freedom:** choosing which evidence to present, and in which mode, to test a hypothesis against a suspect's resistance. Pressing a suspect far enough can also make them yield, which changes their arc and what the rest of the case can draw on.
3. **Temporal freedom:** choosing when an investigation is sufficient and when to commit to an accusation under limited time.
4. **Interpretive freedom:** choosing which defensible theory to present, and with it whom to convict: one suspect, the other, or both. The theory the player commits to is also the verdict the story carries out, so the choice carries both epistemic and moral weight.

The design restricts the player in equally deliberate ways. The past events of the crime are fixed, the lines of questioning are limited to authored lines of reasoning, and accusations unsupported by evidence are rejected. Agency is therefore neither branching choice nor unconstrained freedom: the player cannot reach any conclusion at all, because the interaction space is bounded by an authored corpus of evidence and the logic of the arguments it can support (Section 4.1.4).

### 4.1.4 A Bounded Interaction Model

The proposal does not attempt to simulate unrestricted human reasoning or to remove authorial control. It proposes a bounded model with three concrete boundaries:

- **The corpus boundary.** The investigation draws on a finite, authored pool of evidence, not an open database. What each item yields depends on how the player reads it, but no evidence exists beyond what the case provides.
- **The interaction boundary.** The player neither types freely nor clicks a generic "ask about the crime" button. Every interaction is framed by one or two items in the slots, within the context of the line of argument the player is pursuing.
- **The institutional boundary.** The final accusation is bounded by what the evidence can support. The captain who hears the case will not accept an accusation the player cannot back with evidence.

Within these boundaries, the system never declares a hypothesis correct or incorrect. Because the captain accepts any accusation the evidence can defend while leaving room for competing interpretations, the moral and epistemic weight of the verdict rests on the player, who must commit to the interpretation they are able to live with.

### 4.1.5 The Neo-Aristotelian Frame

The proposal adopts the neo-Aristotelian model of interactive drama introduced in Section 2.1, in which dramatic agency arises from a balance between formal constraints from above and material constraints from below (Laurel, 2014; Mateas & Stern, 2004). In this project, the balance is reconfigured for an epistemic narrative:

- **Material affordances (from below):** the Two-Slot Epistemic Interaction System and the evidence corpus give the player the means to build conversational hypotheses by selecting and presenting pairs of evidence.
- **Formal constraints (from above):** character patience, the cost of time, and the rules of each line of argument govern how suspects yield or resist, narrowing the space of dramatic probability toward a resolution without the system ever revealing an objective truth.

Because the player's conclusions shape the suspects' arcs and the verdict, the player also becomes a partial source of formal causation, as Laurel (2014) describes for interactive drama: the plot the story resolves into is the case the player made. The formal constraints keep that resolution dramatically probable; they do not decide it in advance.

### 4.1.6 Research Questions

The proposal addresses the three research questions set out in Chapter 1:

- **RQ1.** How can an interactive detective game shift player agency from discovering pre-authored deductions toward actively constructing, testing, and committing to an interpretation of incomplete evidence, and let that commitment carry consequences for the characters and the outcome of the story?
- **RQ2.** How can a symbolic dream space be connected to indexical waking investigation, and what conditions determine whether players use it for theory-building rather than treating it as an atmospheric interlude?
- **RQ3.** How do social friction (character patience) and temporal constraint (the Window of Opportunity) influence investigative strategy and force commitment to an interpretation under uncertainty?

## 4.2 Core Design Systems

Five interconnected systems operationalize epistemic agency and connect it to dramatic consequence: the Multi-Item Clue System, the Two-Slot Epistemic Interaction System, the Patience System, the Window of Opportunity, and the Dream Sequence. Rather than locating agency in dialogue choices, they distribute it across discovering, selecting, combining, presenting, delaying, and reinterpreting information. The aim is not an infinite number of paths, but an investigation the player experiences as an active process of interpretation: considering what a clue means, how it relates to other information, when and to whom it should be presented, and whether a current interpretation is well enough supported. The systems move the player from someone who retrieves information to someone who constructs provisional knowledge and acts on it.

The systems depend on one another (Figure X). Evidence is the material every other system works with. The two slots are the single gesture through which that material is put to use. Patience and the Window of Opportunity attach social and temporal costs to the gesture, and the Dream Sequence offers a different kind of material that can change how the waking evidence is read.

*\[Figure X — How the five systems depend on one another.\]*

### 4.2.1 Multi-Item Clue System

Evidence in this proposal is not only an inventory object or a single-use key that unlocks the next predetermined event. A clue is an epistemic object: something that can be collected, read, inspected, organized, compared, presented in dialogue, or used to obtain further information, depending on the context. It can play four roles at once:

- a **physical item** that can be carried, handled, and used as a tool;
- **dialogue evidence** presented to characters to draw out a response;
- a **conceptual clue** that contributes to building a theory;
- a **social lever** that changes a character's behavior, opens access, or creates an opportunity.

The vials of Somnoryl-μ in the case show all four. They are a physical object that can be handled and, paired with the right tool, used to force a door open. They can be presented to either suspect to inquire about the drug or to confront them with it. Read closely, they are a conceptual clue: one vial holds about twice as much of the substance as the other, which bears on who took the larger dose. And they are a lever, because they open the possibility of entering the Dream Sequence.

The system is informed by indexical storytelling, in which evidence is a trace that points toward an absent event rather than revealing its meaning (Fernández-Vara, 2011; Section 2.6.1). A report, an object, an image, or a testimony does not tell the player what happened. It invites the player to ask what it implies, which other traces it relates to, and which interpretation it supports. The meaning of a clue is not fixed when it is acquired; it emerges from the relations the player builds around it. The system makes the move from trace to hypothesis part of play.

### 4.2.2 Two-Slot Epistemic Interaction System

The Two-Slot Epistemic Interaction System is the main structure through which the player expresses an investigative interpretation. Before questioning or confronting a character, or using certain investigative systems, the player equips one or two pieces of evidence. The selection communicates what the player considers relevant at that moment.

The two slots are a small, accessible language of evidential relation rather than an inventory-management feature. One item expresses a direct inquiry about a clue; two items can express a comparison, contradiction, association, suspicion, or possible causal relation. A player might, for example, present a testimony alongside a forensic report to ask whether the two accounts can both be true.

**Why two slots.** The number follows the physical act it represents. In an interrogation, a detective holds a report or a photograph in one hand and perhaps another in the other hand, and puts them on the table. Slot A is the left hand and Slot B the right. Two items are enough to express a relation, and the limit is easy to understand without explanation. It is what Laurel (2014) calls an intrinsic constraint: like a character who can carry only what two hands allow, it belongs to the fiction rather than announcing itself as a rule (Section 2.5.1).

**How it differs from existing mechanics.** The system builds on the contradiction mechanics discussed in Sections 2.6.3 and 2.6.4 but departs from them in two ways:

- In *Ace Attorney*, the player presents a single item against a single line of testimony during cross-examination, a reactive, one-to-one lock-and-key structure. The two-slot system is proactive and relational: the player frames a proposal from up to two items before engaging a character, and the proposal can open several lines of reasoning.
- In *Ace Attorney Investigations: Miles Edgeworth*, the Logic mechanic asks the player to connect two thoughts in an internal menu, and a valid connection produces a new, confirmed fact. The two-slot system moves pairing out of the detective's head and into the world. A pair surfaces questions that must be tested against a suspect's resistance, and nothing confirms whether the inference behind it is true.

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

- ***Yume Nikki*** strips away dialogue and explicit plot, so that navigating a space becomes the act of reading its symbolic motifs.
- ***Alan Wake*** uses recurring motifs and environmental symbolism that follow dream logic rather than forensic logic, opening lines of inquiry without resolving them.
- ***Max Payne*** uses drug-induced nightmares that distort the space and the player's control to convey a psychological state; the Dream Sequence similarly frames Somnoryl-μ as a substance whose altered state hints at an unconscious, symbolic layer of the case.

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
