# 1. Introduction

Imagine examining a photograph recovered from a crime scene. In one detective game, the player decides how to investigate it. They might compare it with another photograph, request laboratory analysis to understand its technical details, or present it to a suspect during questioning to gather their perspective. Each approach reveals different information and opens possibilities for further investigation. The photograph does not have a single predetermined function; its significance emerges through the player's decisions and reasoning.

Now imagine a different detective game. You collect the same photograph, but the game has already decided what it means. You must find it, present it, and hope you do so at the correct moment. If you have not discovered the expected piece of evidence or presented it in the correct order, you might fail to progress, even when your reasoning about the case is sound. The investigation becomes less about forming and testing hypotheses and more about discovering the sequence of actions anticipated by the designer.

The difference between these experiences lies in where the investigative work takes place. In the first, the player is responsible for interpreting the available information and deciding what to do with it. In the second, much of that interpretive work has already been performed by the game. The player is left to discover and execute the intended conclusions rather than construct their own.

This thesis explores an alternative approach to detective game design, one that treats interpretation as a central component of gameplay rather than simply a step towards a predetermined narrative outcome. Instead of relying primarily on branching narratives or fixed sequences of clues, it investigates how players can construct, test, and defend their own interpretations of incomplete evidence, with those interpretations carrying consequences within the story. The central question is: can we design detective games where players experience investigation as genuine thinking, where solutions emerge from their own reasoning rather than from following hidden, designer-intended paths?

## 1.1 Project Frame and Motivation

In a novel or a film, the detective is someone we observe. We may try to solve the mystery before the protagonist does, but the resolution will eventually be revealed regardless of our reasoning. Videogames offer the possibility of a different relationship with detective fiction, since they place the player in the detective's position and allow them to participate directly in the investigation. However, this participation does not necessarily mean that the player is responsible for the reasoning itself.

Some detective games allow the player to perform investigative actions while the protagonist automatically interprets the information and advances the investigation (Larsen & Schoenau-Fog, 2020). Others leave more of the reasoning to the player but only recognize the particular combinations of evidence or answers anticipated by the designer. Ingold (2022) compares this latter approach to a combination lock, in which the player must discover the exact input expected by the game to proceed. In both situations, the player performs the actions associated with investigation, while much of the interpretation remains outside their responsibility.

This thesis uses the term _automated deduction_ to describe a design approach in which the game performs most of the cognitive work involved in interpreting evidence and drawing conclusions, rather than leaving that work to the player.

Tabletop roleplaying games such as _Dungeons & Dragons_ provide a useful contrast. When players propose an unexpected interpretation or action, the person running the game can ask them to explain their intentions, assess whether their reasoning is plausible, and respond accordingly. The experience can accommodate ideas that were not explicitly anticipated when the adventure was written. Digital games do not have this human facilitator and must instead translate their authored content and rules into a system capable of recognizing and responding to player intentions (Stang, 2019).

The challenge, therefore, is not simply to give players more choices or remove constraints from the investigation. It is to design systems that accommodate meaningful interpretation while maintaining a coherent fictional world and a sufficiently structured narrative experience. Player agency should emerge from the ability to investigate, relate information, challenge testimony, revise assumptions and eventually commit to a defensible account of events.

This approach also considers the relationship between investigative reasoning and dramatic consequences. Solving a mystery is not only about discovering what happened; it can also involve deciding whom to hold responsible, understanding the circumstances behind their actions and accepting the consequences of an accusation. The player's interpretation should therefore matter beyond the moment of discovery, influencing how characters respond and how the investigation concludes.

## 1.2 _Moonlight_: Project and Scope

The design exploration developed into _Moonlight_, a single-player detective game centred on a homicide investigation. Arthur Penhaligon has been shot in an alley, two suspects are in custody, and the previous detective has resigned, leaving the investigation unfinished. The player takes the role of Detective Julian Hammond Stoker, who is assigned to review the case, gather additional information and determine whether a defensible accusation can be made.

The investigation is structured around an authored body of evidence that includes police reports, forensic analyses, photographs, physical objects and character testimonies. Rather than assigning each item a single predetermined use, the design allows evidence to be examined, compared and presented in different investigative contexts.

A central component is the _Two-Slot Epistemic Interaction System_, through which players select one or two pieces of evidence to communicate an investigative intention. The same evidence can support different questions, comparisons or confrontations depending on the context in which it is used. The system recognizes authored relationships between evidence items without attempting to determine whether the player's overall interpretation of the case is objectively correct. Its interactions remain bounded by the authored content, but the synthesis of the evidence and the construction of a theory are intended to remain the player's responsibility.

This interaction is supported by other systems that shape the investigation. The organization of evidence into folders and notes gives players ways to manage the information they collect. The Patience System introduces social resistance, making the suspects' willingness to cooperate dependent on the player's approach. The Window of Opportunity introduces temporal constraints, requiring players to consider how much time to spend pursuing particular leads and when to commit to an accusation. Finally, the proposed Dream Sequence introduces a symbolic investigative space, intended to complement the factual evidence gathered in the waking investigation through a different form of interpretation.

The design operates within deliberate boundaries. The evidence corpus and the events surrounding the crime are authored, and the system only recognizes a finite set of investigative interactions. However, the player's interpretation is not required to match a single designer-intended solution. Instead, the final accusation is assessed according to whether it can be defended using the available evidence. This allows different interpretations to lead to different verdicts and narrative consequences without requiring an unrestricted branching narrative.

Not every element of the proposed design was fully implemented in the evaluated digital prototype; Chapter 8 documents its implementation and limitations.

## 1.3 Methodology Overview

This thesis follows a _Research through Design_ (RtD) methodology, using the process of designing, building and evaluating a playable system as a means of investigating how detective games can support player interpretation (Frayling, 1993). Following the theoretical review and initial design proposal, the project developed an authored case and conducted thirteen facilitator-led tabletop design rehearsals, using printed evidence and roleplaying to explore the proposed interactions. Their findings informed the revision of the narrative and the planning and implementation of a digital prototype in Unity. The prototype was subsequently examined through exploratory playtests and two main evaluation phases, comprising seven sessions with ten participants. Interaction logs, observation notes, questionnaires and post-session debriefs provided the material for analysing how players investigated the case, constructed interpretations and responded to the systems. Chapter 3 presents the research questions and objectives, explains the methodological framework and documents the research process in greater detail.

## 1.4 Thesis Structure

**Chapter 2** reviews the theoretical foundations of participation in narrative, from dramatic performance and ergodic literature to interactive fiction and narrative videogames, examining how different approaches to player agency and investigative deduction inform the design proposal.

**Chapter 3** presents the research questions and objectives, the Research through Design methodology, the research process, the work plan and the relevant methodological and ethical considerations.

**Chapter 4** introduces the design problem of automated deduction and presents the proposed approach to investigative agency, its five interconnected systems, expected contributions and evaluation criteria.

**Chapter 5** presents the authored case independently of its implementation, describing the crime, characters, evidence corpus, knowledge distribution and possible interpretations.

**Chapter 6** documents the facilitator-led tabletop design rehearsals, their materials and procedures, and the thematic analysis of the sessions and the design implications derived from them.

**Chapter 7** explains how the rehearsal findings informed the digital design, including the narrative revisions, system architecture, dialogue model and interface.

**Chapter 8** documents the implementation of the digital prototype in Unity, describing its systems, technical architecture and the extent to which the authored case and proposed design were realized.

**Chapter 9** presents the playtesting procedures, collected data and evaluation of the digital prototype, examining player behaviour and the results against the criteria established in Chapter 4.

**Chapter 10** discusses the findings in relation to the research questions and expected contributions, comparing the facilitator-led rehearsals with the digital implementation and deriving implications for investigative game design.

**Chapter 11** concludes the thesis by answering the research questions, reflecting on the research process and identifying future development and research opportunities.