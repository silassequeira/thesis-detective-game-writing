# 7. System Design Architecture

The workshop did not produce a validated system. It produced a set of design problems, constraints, and interaction patterns that any digital implementation would need to address. This chapter describes the design process of translating the workshop role-playing detective experience to a digital prototype.

In order to adapt the workshop I had to reconstruct the evidence corpus, interaction logic, and narrative space so that the digital prototype could more reliably support epistemic agency. The revised narrative should therefore be understood as a direct response to the workshop findings. It is not presented as a final or fully validated version of the game. Instead, it represents the next Research-through-Design iteration: a more coherent and testable digital articulation of the systems rehearsed through the tabletop sessions.

The revision followed five connected design objectives:

1. Narrative Revisions such as correcting contradictions and inconsistencies in the evidence corpus, planning a revised spatial narrative that would be part of the system architecture.
2. Planning and solidifying how the evidence requests, investigative intentions, inquiries, confrontations, and final accusations, could be adapted to a digital playable prototype.
3. Translating the low-fidelity interaction model into a scalable narrative system that allows players to interrogate suspects.


**7 (chapter intro)**
7.01 ★ ® The intro says "five connected design objectives" but lists three. What are all of them? — Open; settle together with 6.17

> Ok, I need to explicitly state that the design objectives from chapter 6 are different from the design objectives from chapter 7, as explained in the answer for the question 6.17. Considering that, this list is incomplete and needs better structure to actually align with the sections that are being explored in this chapter. 

7.02 ® Will the thesis use first person ("I") throughout, or only in Ch7? Chapters 4–6 and 8 are impersonal. — ◆ Decision

> This is a writing issue that needs to be addressed, since the tone needs to be consistent through out, and aligned with was the examiners expect from a written thesis document. This is an issue present in this chapter, because I started writing it with the same voice and tone, to the one I used to answer these types of questions. 

7.03 ® When did the Ch7 work happen relative to the rehearsals and the Unity build (months)? — Open; feeds the Methodology chronology (G07)

> Ok, to clear out the timeline for later rework of the methodology chapter in the Timeline File.

``` 
#### Creating the Fabula Idea- NARRATIVE DESIGN THE AUTHORED MODEL 

Narrative Creation Idea - **January 22** to **February 01**

Complete Narrative Idea Draft - **January 31**

Initial Reports Draft Iteration - **February 01** to **February 06**

#### First Unofficial Design Rehearsal and Initial Evidence Corpus Revision

> First Unofficial Design Rehearsal - **February 06** (3:10 PM – 7:25 PM) 𖠋

> Evidence Corpus Revision - **February 06** to **February 18** (*Based on when the documents were printed*)

#### Official Design Rehearsals Phase

~4.5-hour completion window

First -  **February 21** 

Last - **March 16**

> S04 - **February 21** (11:23 PM – 1:45 AM) ☛ 𐀪 𖨆𖨆
> S09 - **February 23** (3:00 PM – 8:47 PM) ☛ 𐀪
> S11 - **February 23** (9:00 PM – 1:20 AM) 𖠋 ☊
> S12 - **February 24** (4:30 PM – 9:30 PM) ☛ 𖠋 𖨆𖨆
> S03 - **February 25** (Time: 3:00 PM – 8:00 PM) 𐀪 𝐅
> S07 - **February 25** (Time: 10:00 PM – 12:40 AM) 𖠋 ♠
> S05 - **February 27** (Time: 4:00 PM – 7:00 PM) ✗
> S01 - **February 28** (Time: 9:20 PM – 11:40 PM) ✗
> S02 - **March 2** (Time: 4:00 PM – 9:00 PM) 𖠋 ☊ 𖨆𖨆
> S10 - **March 3** (3:00 PM to 8:24 PM) 𐀪 𝐅
> S06 - **March 5** (Time: 12:00 Midnight – 4:00 AM) 𖠋 ☊
> S13 - **March 5** (Time: 11:00 PM – 3:00 AM) 𖠋 ♠
> S08 - **March 12** (Time: 10:00 AM – 12:15 Noon & ‏‎5:28 PM –  ‏7:30 PM) **March 16** (Time: 5:00 PM – 8:00 PM) 𐀪 𝐅

##### Small Analysis

Elara (𖠋) = 6 (~54.5%)

Kae (𐀪) = 5 (~45.5%)

Elara Killer + Kae Obstruction (𖠋 ☊) = 3 (avg duration = 4h 27m)

Elara Killer + Kae Gun Possession (𖠋 ♠) = 2 (avg duration = 5h 54m)

Kae Killer + Elara Free (𐀪 𝐅) = 3 (avg duration = 3h 20m)

Fired Ending (`☛`) = 3 (avg duration = 4h 23m) *Getting "fired" only happened early in the testing timeline (Feb 21–24)*

(`𖨆𖨆`) = 3

###### Timeline & Pacing Shifts

Early failure vs. late completion: All Fired (☛) outcomes occurred in the opening stretch (Feb 21–24), and both Incomplete (✗) runs happened mid-way (Feb 27–28). From March 2 onward, 100% of sessions were completed without anyone getting fired.

Session length & outliers: Standard sessions lasted roughly 2.3 to 5.8 hours, with two extreme outliers: S06 (16 hours, 12:00 PM – 4:00 AM) and S08 (split across March 12 and March 16 for ~21.8 total hours).



---
#### Thematic Analysis Phase

Thematic Analysis V1 - **March 27**

Thematic Analysis V2 - **April ‎21** to ‎**May ‎15**

Thematic Analysis V3 - **August ‎28**

---
#### Digital Prototype Planning Phase

First Mind Map - **March 2**

Second Mind Map - **March 18**

First Version of Petri Net (Draw.io) - **April ‎22** to ‎**May ‎8**

Second Version of the Petri Net - **May ‎12**

`state_machine_reference` - ‎**May ‎15**

UI Design Idea - **May ‎12** to **May ‎20**

Web System UI -  **May ‎20** to ‎**May ‎23**


---
#### Unity Implementation Phase

##### Phase 1: Foundation, Custom Graph Tooling & Case Data (March 8 to April 20)

(March 2026) - *Focus: Establishing the Unity URP architecture, custom visual node-based dialogue authoring tools, and initial narrative case assets. (First ever Logic Chain and Two Slot Epistemic System Iterations)* 

(April 2026) - *Focus: Overhauling dialogue evaluation logic and transitioning from legacy OnGUI prototypes to modern UI Toolkit panels.*
``` 

7.32 ★ ® What did the architecture have to support: progression in any order, shared state, conditional dialogue, suspect memory, delayed evidence, timed events, scripted interruptions, several endings, a reset to the starting state? A short requirements table, derived from 6.17. — ◐ Partly: 7.2 intro and 7.2.1 (the chain of dependencies)

---
## 7.1 Narrative Revisions

### Evidence Corpus Revision

A central outcome of the workshop was the identification of inconsistencies that could distort participant reasoning. These inconsistencies were especially important because the project depends on allowing players to construct theories from incomplete and ambiguous information. While most of the narrative inconsistencies were adjusted between sessions when those inconsistencies were identified, the evidence corpus was fully revised before beginning the development of the digital prototype. Since the reports contain unintended contradictions, players may develop theories that appear reasonable but are based on material errors rather than interpretive openness. The revision therefore distinguished between intended ambiguity, which should remain available for player interpretation, and unintended inconsistency, which needed correction (Appendix X).

The revised corpus further expands the available material through new reports, maps, environmental documents, and archival case material. These additions were made to address the multiple requests that participants made during the workshop sessions, that fit within the overall narrative, or serve to close off possible narrative inconsistencies. They connect the central homicide investigation to specific navigable locations in the precinct, the history of the previous detective, the wider anomaly surrounding Somnoryl-μ, and the player’s ability to decide which investigative routes are worth pursuing. 

### Revised Spatial Narrative

The low-fidelity workshop was spatially constrained by its tabletop format, but participant behavior showed continued interest in environmental exploration. While only some of the participants attempted to inspect the precinct, open doors, investigate unavailable rooms, since the provided layout of the precinct was very limited, adapting the layout to a 3D environment would only naturally reveal the explorations affordances that weren't previously clear.

The digital prototype therefore expands the precinct into a limited set of explorable locations (Image X). Its purpose is to give environmental interaction a narrative and epistemic function while maintaining a manageable prototype scope. The function of each room was first theorized in the base architecture and implemented for the digital prototype, so the explanation of each room's purpose will be later explained.


 **7.1 Narrative Revisions**

7.04 (R) Give two or three examples of inconsistencies you corrected in the corpus. — *◐ Partly: 6.4.3 lists the errors found (Elara's workplace, the S03 file, Kae's injection marks, E13)*

> One of the most clear changes, was changing Miller's name from "Captain Miller Vance" to "Captain Miller Turner", since I've noticed that in some participants it suggested they might be related which isn't that case, so It was simple change to not lead the players that way. 
> 
> Another thing was changing the E1R, the firearm record, that originally was meant to have a Serial Number, since at first, I thought it was a nice detail to have that made the firearm feel believable a real within the narrative, but I changed it so that the game now says that the serial number is scrapped and not recoverable, because it would lead player during in one of the rehearsals (S12), where they would ask if they could have more information related to it, since Kae is restrained from being able to have a gun in the first place, buying it legally and being tracible led them to ask if they could follow on that trail. 
> 
> Another thing was changing the reports that the player could request the captain such as E4-TRACE, E7R, F1, L1, MEMO, to have the date match the date where that Stoker starts which is on the 26th, of the same month. 
> 
> Another big thing also, was changing the drug to have milder effects compared to the ones from the original reports were the side effects were similar to the ones from caused from Heroin consumption, that led to a narrative dissonance, where the suspects should be acting desperately since they weren't consuming the drug. So based on that, I changed the drugs side effects to have milder side effects, and retain the focus on the dream aspects that it produces instead. 
> 
> But one thing to know, is that the paper trail isn't complete, and suffered a lot of changes since the beginning, a lot more reports were added based on the requests from the design rehearsals sessions, and even now, there are some evidence papers that could be apart of the evidence corpus, and be tied to the request mechanic in the digital prototype, where they are not essential and are a decisions that the player needs to make, it provides a lot more affordances and paths for the players to investigate. Some of the reports that were added for the Digital Prototype were reports such as E20R, and the Locked Room Case 19.

7.05 ★ (R) Which new documents answer which out-of-scope rehearsal requests (calling Arthur's wife, the serial number, financial records…)? A two-column table would do. — *Open*

> The new reports that were added since the initial evidence corpus list, consist of the following evidence numbers : E8-A; E20R; E22R; E23R; F1; L1; E4-C; E10-B; MAP; X4; 
> 
> The later ones were E8-A; E20R; MAP
> 
> The earlier ones that I found they were missing and would be essential for later, were : E22R; E23R; F1; L1; E4-C; E10-B; X4
> 
> The justification was simple, some of the reports here such as E22R, E23R served to essentially limit ground the player's speculation from limited evidence that were initially given, the initial questions that the initial reports form the initial case folder, are the ones that are going to lead which direction of paper trail the players are going to go after, not having a report stating that Arthur was a really normal guy with nothing to suspect over, leads the player to not go on that direction, and focus on the suspects. Same for some of the evidences such as E8-A and E8R with some of the details having to be adjusted based on the player's interpretation of what they were reading, because initially people were suspicious about Meredith and her statement, but it's a path I don't want players to speculate about because at the time, I didn't have a paper trail for them to go after or allow them to talk with the witness, since it missed the point of the narrative design entirely and could lead to later frustration. So each document had to be fixed to guarantee that the speculation, and questions that the player might have are covered by the game, even if players might have different interpretations, so far, those interpretations fall under the scope I had designed to begin with, but since it's not a fixed process, based on future playtesting sessions if I start to notice a pattern of questions that the game isn't answering and lead to player creating deductions that the game doesn't cover, I might need to add further reports or change certain details, but so far, the rehearsal sessions served to confirm that people could have the design experience, and still have their own interpretation. 


7.06 (R) Which rehearsal requests did you deliberately not satisfy, and how did you decide? — *Open*

> The ones I did not satisfy, were the ones related to wanting to call certain numbers that they were finding through out the reports since they expanded on the designed scope of the case, some solutions to some of these requests were added, such as Miller stating that the specific report request would take days to be processed and to instead focus on the available reports or request other ones, with the phone call one, I basically said with Miller that it wouldn't lead anywhere. 
> 
> But this is valid narrative request that I intend to add in the future, since it's a pretty common request that makes narrative sense, that the game currently isn't offering, and would allow players to type in the phone numbers that they would see through out reports, and get feedback from them. 
> 
> Again, the game isn't in a finished state, but it's enough for people to have the experience that I was hoping to validate in my thesis.  

7.07 (R) Why were the Bathroom and Locked Room added? — *↪ Answered: 8.3.1 (room list) and Ch8 Q35 (Locked Room rationale); 7.1 should point there

# 7.2 Base Architecture: A Petri net-inspired state machine for Video game Logic

In order to translate the workshop experience to a digital prototype, a lot of the mechanics, system and logic had to be well planned before even attempting to build anything in Unity. Since the design question still lingered on how could I build a video game architecture that could support a non-linear narrative and exploration while also being scalable enough for later revisions and future developments, considering that at this point, I wasn't sure how the dialogue would work, how to support different interpretations and integrating all this in ways that allowed the player to converge to the point where they were able to finish the case, and reset everything once the game was over to its original state.

## 7.2.1 The Architectural Problem

The prototype required an architectural layer capable of coordinating several systems whose behavior depends on one another. Evidence acquisition determines which dialogue options are available; dialogue outcomes set narrative flags; those flags gate spatial access; spatial access produces new evidence; and a global time limit constrains the entire process. A digital prototype cannot rely on improvised resolution to keep these systems consistent, so the architecture had to make the conditions of every interaction explicit and enforceable.

The approach taken was to adapt Petri net formalism into a custom state-machine notation focused on videogame logic. The result is a set of connected nodes, such as transitions, preconditions, output places, check nodes, and global room states, that together form the executable logic of the prototype.

The architecture was adopted because conventional scripting does not provide the legibility the prototype requires. When a system contains many interdependent conditions, imperative code obscures the relationships between them: a failure may originate in any of several systems, and the designer must reconstruct the causal chain by reading multiple scripts. A Petri net treats state as an explicit marking and transitions as explicitly gated events, so the conditions of progression are visible rather than implicit.

It is important to clarify the role this architecture actually played in the prototype's development. The Petri net diagram of the prototype was a suggestion of how I could define the major systems, their entry and exit conditions, the flag space through which they communicate, and the primary progression paths from the intro sequence through investigation to the ending. They were not, however, an exhaustive specification that the implementation followed to the letter.

The architecture should therefore be understood in two registers simultaneously: as the conceptual model that gave the prototype its coherent structure, and as a living reference that was continually reconciled with the implementation rather than enforced as a rigid specification. This distinction matters for the evaluation, because it means that the reference is best read as a map of the system's intended design rather than as a one-to-one description of its implementation.

## 7.2.2 Petri Nets and Their Adaptation

A Petri net is a modelling language for distributed systems. It consists of _places_ (conditions or states), _transitions_ (events or actions), and _arcs_ connecting them. A transition may fire only when all of its input places are marked. When it fires, it consumes tokens from its input places and produces tokens in its output places. This allows complex systems to be modelled without scripting every combination of conditions and outcomes, because the marking of places determines what can fire at any moment.

Its theoretical foundation is the approach proposed by Araújo and Roque (2009), who describe Petri nets as a means of representing game systems and game flow through places, transitions, and tokens. Their approach is particularly relevant to interactions whose outcomes depend on several conditions and to systems in which multiple processes may develop concurrently.

The resulting model was created first in a paper format (Figure X), and the final diagram (Figure X) was developed in draw.io using the Petri-net modelling approach discussed by Araújo and Roque (2009) as its conceptual foundation. Following this approach, game behavior was organised through places representing conditions, transitions representing actions or events, and directed connections representing their dependencies. This provided a way to describe the adaptation in terms of what the player could do, under which conditions, and with which consequences.

Places were used to represent progression conditions, interaction prerequisites, and exploration states. A condition is interpreted as marked when it holds and unmarked when it does not. Transitions become enabled when their required conditions are satisfied and fire when the corresponding player action or system event occurs. Their consequences establish, preserve, or remove conditions that influence subsequent interactions.

The diagram distinguishes preconditions, output places, and global room states to make their roles easier to identify. These are project-specific categories within the condition-based representation. 

## 7.2.3 The State Machine Reference

Once the architecture was authored, it was converted into a reference document that translates the graph into tables of states, transitions, and acquisition logic. The reference is structured into six sections.

**Game Flow States** lists every `GLOBAL_ROOM_STATE` and `OUTPUT_PLACE` node that represents a persistent room or game state. This section answers: _where can the player be, and what does each location expose?_ For example, `STATE_EXPLORING_EVIDENCE_ROOM` exposes the case folder, the computer, the locked room door, the corridor door, and the window. `STATE_EXPLORING_CORRIDOR_ROOM` exposes the bathroom, the observation room, the interrogation room, the evidence room, and the stairs.

**System-Level State Flags** lists every flag that represents a persistent systemic condition, the initial sequence, the case folder, the clock, the dream sequence, the ending sequence. Flags such as `INITIAL_SEQUENCE_COMPLETE`, `SLOTS_INVENTORY_ENABLED`, `INTERNAL_CLOCK_STARTS`, and `DREAM_EXPERIENCED` describe not only narrative conditions but the operational state of the prototype.

**Linear Sequence Events** describes the step-by-step progression from `GameStarts` to `EnableFreeRoam`. It traces the intro chain from the first Miller briefing through case folder acquisition, the second briefing, the fade into gameplay, and the activation of free-roam controls.

**Interaction Logic Table** lists every clickable object, dialogue trigger, computer submission, and countdown completion, together with its preconditions and its resulting state or flag. This is the primary reference for debugging, because it allows any failed interaction to be traced to a specific unmet precondition.

**Inventory & Evidence Acquisition** lists every transition that produces an acquired item, organized by acquisition method: starter files, computer-acquired reports, Miller-mediated acquisitions, event-acquired items, and consumable rules. It makes the evidence economy explicit, including the distinction between evidence acquired automatically, evidence requiring a tape combination, evidence delayed by a countdown, and evidence consumed on use.

**Ending & Outcome Logic** describes the ending entry gate, the reaction phase, the outcome phase, and the final ending flow. It lists the conviction flags that can be set during the confrontation, the branches that open depending on those flags, and the terminal states that can conclude the game.

## 7.2.4 A Concrete Trace

To make the architecture concrete, consider the sequence that leads from the initial briefing to the first suspect interrogation. 

The game begins with `GameStarts`, which sets `INITIAL_SEQUENCE_STARTED` and fires `MILLER_BRIEF_00`. On completion, `POST_BRIEF_00` is set. `Acquire.CaseFolder` fires, setting `CASE_FOLDER_ACQUIRED`. `MILLER_BRIEF_01` plays, setting `POST_BRIEF_01`. `INITIAL_SEQUENCE_COMPLETE` is set, and `FadeInGameplay` transitions to `EnableFreeRoam`. `SLOTS_INVENTORY_ENABLED` is set, and the player enters `STATE_EXPLORING_EVIDENCE_ROOM`. `INTERNAL_CLOCK_STARTS` begins the 36-hour countdown (Figure X).

The player clicks the computer, setting `DISPLAY_COMPUTER_WINDOW`. They equip the Forensics Laboratory tape and `E2`. The `CHECKING_REQUIREMENTS` node evaluates the combination, and `Aquire.E2R` fires, setting `E2R_ACQUIRED`. The tape is ejected (Figure X).

The player returns to the corridor and clicks the observation room door, entering `STATE_EXPLORING_OBSERVATION_ROOM`. They approach Miller and equip `E4R`. Miller's inquiry dialogue fires, and `INITIATE_4H_COUNTDOWN_E4-TRACE` is set. The countdown begins (Figure X).

The player continues to the interrogation room door. `CHECKING_INTERROGATION_ROOM_STATUS` evaluates `SUSPECT_READY_FOR_INTERROGATION`. Because the player has not yet inquired with Miller using `PE` or `PK`, the flag is not set, so `InterrogationRoom.DenyEntry` fires and the player receives `JULIAN_IR_DENIED_00` (Figure X).

The player returns to Miller and equips `PE`. `ELARA_IN_IR` is set, and the player can now enter the interrogation room. `STATE_EXPLORING_INTERROGATION_ROOM` is entered, and the player can interact with Elara using the two-slot system (Figure X).

Four in-game hours later, `4H_COUNTDOWN_E4-TRACE_COMPLETE` fires. The player returns to Miller, and `MILLER_TRACE_00` plays, producing `E4-TRACE_ACQUIRED`(Figure X).

The trace demonstrates how the architecture connects evidence, dialogue, space, time, and narrative consequence of a shared flag space, allowing each system to operate independently while remaining coordinated with the others. 


**7.2 Base Architecture (Petri net)**

 **7.08 ★** (R/L) Why Petri nets rather than flowcharts, statecharts or Machinations? Add the full Araújo & Roque (2009) citation. — *◐ Partly: 7.2.1 gives the legibility argument*

> First, I went with a mind map type of diagram, but it was limiting and It didn't allow me to explore the logical approach that I needed to have for building the game's architecture, so my thesis guidance teacher suggested I read his article and taught me the value of using the a Petri-Net version adapted to videogame architectures. I didn't look into the others, because this one allowed me to have a clearer view on the states and mindset that I needed to have for structuring the game's narrative states and allow for a open ended, non-linear format of story telling and allowed me to have a strong base to later integrate the dialogue engine that I wanted to create. 

 > Mind Maps (Initial Attempt)
 > Limitation: Mind maps are purely visual and hierarchical. They lack formal execution semantics, state transition logic, or precondition checks.
 > Why it failed: They cannot model dynamic narrative states, flag synchronization, or parallel progression.

  >Flowcharts & Decision Trees
 > Limitation: Flowcharts are inherently single-threaded and sequential.
 > Why Petri Nets win: Detective games are non-sequential. A flowchart quickly explodes in complexity or becomes misleading when trying to represent concurrent states running in parallel (e.g., global clock tick + room location + evidence inventory + active dialogue flags). Flowcharts cannot cleanly represent two independent preconditions co-existing simultaneously to unlock a transition.

  >UML Statecharts
 > Limitation: While statecharts handle state transitions, they suffer from severe state-space explosion when dealing with many interdependent, non-linear variables.
 > Why Petri Nets win: As Araújo & Roque (2009) highlight, Petri nets offer a much more economical representation as system complexity grows. They treat states explicitly as places and conditions as tokens, keeping the diagram legible without needing to draw every possible combinatorial state explicitly.

  >Machinations (Dormans)
 > Limitation: Machinations is explicitly designed for modeling game economies, resource flows, and feedback loops (e.g., currency, health, ammo, probability pools).
 > Why Petri Nets win: Your prototype is not an economic resource game; it is an epistemic detective narrative. Petri nets excel at modeling discrete, condition-gated events, flag dependencies, and non-linear narrative progression.
 
 >APA In-Text Citation: (Araújo & Roque, 2009)
> Full Reference List Entry:
> Araújo, M., & Roque, L. (2009). Modeling games with Petri nets. In Proceedings of the 2009 DiGRA International Conference: Breaking New Ground: Innovation in Games, Play, Practice and Theory (Vol. 5). Digital Games Research Association (DiGRA).
 
 **7.09** (R) How many versions of the net were there, and what did each add or drop? — *◐ Partly: Ch8 Q29 ("there were previous ones")*

> There were different mind maps at first that covered a lot more of the original affordances I wanted to add originally. 

> The petri-nets instead had two versions that were later joined together for the final one, analyzed in this chapter. The first one covered the different interactions and states of each room, where the bathroom and locked room interactions were first planned out, it also had the computer interactions, and the moving around each room and what would the player be able to interact with at a very surface level. The second one was instead an expanded version of what would the player be able to do when interacting with Miller, it covered all of the evidence request reports, and the presenting the case sequence, as well as the suspects reactions based on whether certain states were true or not. As well as the the Miller Angry Sequence, as a consequence to player's actions of wasting all of the time available, injecting the Moon drug outside of the bathroom, and connecting them to the same ending sequence but now the path were if it came from the Miller Angry Sequence, it the player failed to present a case, it would result in the player getting fired. Once these two areas of the petri net were finished, I basically made a huge one that had everything, and added other things such as the dream sequence itself, and connected the second petri net one and the first one together as an expansion of the interaction with Miller. Other details are covered in other questions. (NOTE THAT I'M ABLE TO PROVIDE ALL OF THE PRETRI NET DIAGRAMS AND MIND MAPS IF NEEDED) 
 
**7.10** (R/V) Was the net purely notation, or did you analyse it formally? Either way, how did you find unreachable states, contradictory flags or soft-locks? — *◐ Partly: 8.1.4 (validator, in-game diagnostics, extractors) and the save-system workarounds in the 8.3.2 note*

> No, the net served as a way to have a base for the game that I could check later as I implemented, and also to be converted into the state machine reference, to provide enough context for the LLM to help me build it. The whole point of the Petri net, was to solidify and think about those unreachable states and cover any possible flags and have a thought out process to prevent soft-lock later on, since it helped me map out all of the necessary conceptual logic of the little things I had to keep in mind for any sequence or interaction that the player could possibly do. Of course the petri-net compared to the finished prototype, look really incomplete, with the digital prototype, having a lot more fallbacks and safeguards to more interactions that I could cover from the planning it out on the petri-net, since actually testing the game and the mechanics as the game's development goes on, naturally I would be able to realize what's missing and what to change based on the actual implementation challenges. The best example is the main interaction, the petri-net most considers that the interactions would be point and click, but due to an issue that I had related to the camera and not detecting the mouse hoovering certain objects, I changed the interactions with the world objects to be key based instead, while the other remaining mouse driven. Another thing is that the petri net doesn't cover, and doesn't need to cover every system, there's nothing there related to the Inventory system, or the dialogue engine, besides some linear sequences of dialogue, since those system would be an expansion on this base, and the effort and time naturally should be instead allocated to building them in Unity. 

**7.11** (R) Will the state-machine reference document go in the appendix, and was it kept up to date? — *↪ Answered: Ch8 Q6 (not updated after moving to Unity)*

> Yes, the state-machine-reference document will go in the appendix section, but It was not kept up to date, it served to have a reference in early development, but was then abandoned once the base architecture was implemented in Unity. 

**7.12** (V) The 7.2.4 trace uses a 36 h clock and the PE/PK gate. Label it as an earlier version? — *↪ Answered: 8.1.6 (changed to 24 h) and Ch8 Q31 (gate still in the build, simplified)*

**7.13** (A) Should the large flag tables in 7.2.5 move to an appendix, keeping only the design logic here? — *◆ Decision*

> This section 7.2.5 needs a full rework since the tables were taken directly from the state-machine-reference, the section needs to explain how the ending sequence was planned out, and make the concrete distinction, that it's different in some part in the actual digital prototype, but then again, it helped with having base to start with and expand upon dor the later prototype.

## 7.2.5 The Accusation Sequence

This sequence was conceptualized during in the Petri-net diagram, and expanded with the possible narrative configuration that the logic chains allowed in this specific sequence (Figure X), this is just one of the iterations of the RTD process, chapter 8 explores the final iteration. 

The workshop ended with a final accusation, and the design question is how to let the player commit to one without the interface confirming it in advance. This is the point where the static detective risk is greatest: an interface that checks the accusation before it is delivered would perform the interpretation the whole system is built to leave to the player.

The accusation must be a commitment, not a submission for marking. The player selects the suspect and the evidence that supports the accusation, and the story answers. 

In order for the game to be validated within a achievable scope, the planning that was done in order to implement the accusation sequence revolved around Miller asking the questions and the detective answering them. The hardest part was establishing the questions that would need to be made so that a player that made his case could answer Miller with their interpretation, and punish an unprepared player that could attempt to cheese their way into finishing the game, or one that didn't even investigate enough to have a case in the first place.

Ending Entry Gate (Figure X)

The ending sequence is gated by the `CHECKING_REQUIREMENTS` (CHECK_NODE) during the Miller Confrontation. Only when sufficient evidence is assembled does `MILLER_CONFRONTATION_00` fire. Insufficient evidence routes to the `MILLER_CONFRONTATION_NOT_ENOUGH_EVIDENCE_01` path.

**Conviction flags** are set during the Confrontation chain (steps `MILLER_CONFRONTATION_00` through `_04`). The specific conviction depends on which evidence items are equipped (`$_EQUIPPED`) during each confrontation round.

If a player exhausts the patience of Miller during the accusation sequence as planned in the petri-net, will lead to two different outcomes depending on the state that they're in. 

In the first scenario (Figure X), the player the dialogue panel closes and the player returns to the observation room. 

In the second scenario (Figure X), happens if the player is in a forced confrontation after the "MILLER_ANGRY_SEQUENCE_INITIALIZED" is set. This outcome will then result in the detective getting fired. 

If the player was able to present the evidence without depleating Miller's patience it then triggers the following sequence (Figure X).

### (Reaction Phase)

In the petri-net iteration phase for the ending phase, consisted of showing a slide show of the character's reactions, where some of the narrative decisions were different. 

**Rule:** `TRIGGERENDING_1` always strictly precedes `TRIGGERENDING_2`.

Entry point: `TRIGGER_ENDING_SEQUENCE_00` fires upon confrontation completion.

Simultaneous effects:

- `POST_TRIGGER_ENDING_SEQUENCE_00` is set.
- `ENABLE_CUTSCENE_CONTROLS` is set.
- `DESABLE_PLAYER_CONTROLS` is set.

From `POST_TRIGGER_ENDING_SEQUENCE_00`, the system fans out to the Elara Reaction branches and then the Kae Reaction branches in sequence.

#### Elara Reaction Branches (`TRIGGER_ENDING_1_ELARA_$`)

|Variant|Precondition(s)|Behaviour|
|---|---|---|
|`TRIGGER_ENDING_1_ELARA_$` (Free)|`ELARA_FREE`|If `SHOWN_CONFESSION_TAPE` = true → Elara defends Kae's innocence emotionally. If `SHOWN_CONFESSION_TAPE` = false → Elara is confused, asks about Kae.|
|`TRIGGER_ENDING_1_ELARA_$` (Arrested)|`ELARA_MURDER` [OR] `ELARA_ACCOMPLICE`|Elara is being charged. Reaction varies by conviction.|

All Elara reaction branches converge at `POST_TRIGGER_ENDING_1_ELARA_$` → `POST_TRIGGER_ENDING_SEQUENCE_01`.

#### Kae Reaction Branches (`TRIGGER_ENDING_1_KAE_$`)

|Variant|Precondition(s)|Behaviour|
|---|---|---|
|`TRIGGER_ENDING_1_KAE_02`|`KAE_ACCOMPLICE [OR] ELARA_ACCMPLICE [OR] ELARA_MURDER`|Kae reaction for accomplice/shared-guilt conviction.|
|`TRIGGER_ENDING_1_KAE_03` (variant A)|`NO_CONFESSION_TAPE` AND `KAE_MURDER`|Standard guilty reaction, no confession exists.|
|`TRIGGER_ENDING_1_KAE_03` (variant B)|`CONFESSION_TAPE` AND `KAE_MURDER`|Kae being arrested with confession; begs for Elara's release.|
|`TRIGGER_ENDING_1_KAE_03` (variant C)|`SHOWN_E4-TRACE` AND `KAE_MURDER`|Trace evidence variant; Kae confronted with barefoot mud trace.|
|`TRIGGER_ENDING_1_KAE_03` (variant D)|`ELARA_FREE` AND `KAE_MURDER`|Kae accepts fate while Elara goes free.|

All Kae reaction branches converge at `POST_TRIGGER_ENDING_1_KAE_$`.

Flow after Kae reactions → `TRIGGER_ENDING_SEQUENCE_02` → `POST_TRIGGER_ENDING_SEQUENCE_02` → fans out to the Outcome Phase.

---

### (Outcome Phase)

Entry: `POST_TRIGGER_ENDING_SEQUENCE_02` → fans to multiple `TRIGGER_ENDING_2_$` branches based on conviction flags.

#### Elara Outcomes (`TRIGGER_ENDING_2_ELARA_$`)

|Conviction Flag|Outcome Scene|
|---|---|
|`ELARA_FREE`|Scene of Elara reuniting with her parents.|
|`ELARA_MURDER`|Scene of Elara crying in a jail cell bed.|
|`ELARA_ACCOMPLICE`|Scene of Elara crying in a jail cell bed.|

All Elara outcome branches converge at `POST_TRIGGER_ENDING_2_ELARA_$`.

#### Kae Outcomes (`TRIGGER_ENDING_2_KAE_$`)

|Precondition(s)|Variant|Outcome Scene|
|---|---|---|
|`KAE_GUN_POSSESSION [OR] KAE_ACCOMPLICE [OR] ELARA_ACCOMPLICE [OR] ELARA_MURDER`|`TRIGGER_ENDING_2_KAE_00`|Kae emotionally devastated, screaming through bars.|
|`KAE_MURDER`|`TRIGGER_ENDING_2_KAE_01`|Kae calm, accepting look.|

All Kae outcome branches converge at `POST_TRIGGER_ENDING_2_KAE_$`.


It does not tell the player whether the accusation is correct before or during submission, it only provides the Captain's reaction to the evidence and option that is being presented, this is all done so that the ending outcome with the character's reactions and ending panels reflect the player's decisions for the case that Miller accepts.


**7.2.5 Accusation Sequence**

**7.14 ★** (R) How did you choose Miller's three questions (shooter, motive, involvement of the other suspect)? — *◐ Partly: Ch8 Q23 gives the structure, not the reasoning*

> I chose Miller's three questions as an initial solution to the problem of how could the player present their case in the first place ? 
> 
> The first question "Who killed Arthur Penhaligon, and how do you know?”, seems a little vague at first, but the idea is that the player is able to present evidence that tells right from the start who they thought was the one that killed Arthur, with the player being able to present evidence related to each one of the suspects, that covers the means or opportunity related to them. This was hard thing to establish, since the means related to Elara seems a bit hard to prove at first, since she wasn't aware of the gun in the first place. With the stronger evidence that the player has against her being leaning on presence/opportunity + physical trace (witness observation E8R, barefoot/trace evidence E4R/E4-TRACE, hoodie E3R, and timing E7R), rather than firearm/ballistics links. While for Kae, the player is able to provide evidence that relate to both the means and opportunity, even if the opportunity related evidence being a little weak either relating to the footprint or his confession, with the means route being the easiest answer since he was the one that owned both the gun and the bullet that killed Arthur. 
> 
> Step 2 is specifically focused on motive/state/pattern asking "Why would Elara/Kae murder the victim ?", here the player is able to justify Elara's motive with the options framing impaired/unconscious states (Moon drug saturation, blackout, sleepwalking via E5R, E15R, X2, N1, E7R and related flags) as justifications to why she acted without awareness/intent. As for Kae's motive the options frame robbery/financial pressure/escalation (CONF_TAPE, F1, L1, E11R, E9R, ARK, plus August-incident or financial flags). 
> 
> Step 3 tests whether the other suspect was physically present, had a conflicting alibi/physical state, or was uninvolved, using scene/alibi/medical/forensic evidence (E4R, E5R, E7R, E14R for Elara; E1R, E3R, E6R, E11R, E12R, E14R, E19R, E21R, E23R for Kae) having the simpler option to just say "not involved" not having to provide evidence. 

> This structure is not fully ideal, but I chose this alternative, because it serves the job of allowing the player to communicate their theory and trigger the relevant flags related to such theory that allow the different outcomes and variants of the endings. 

> This way of structuring also works, in filtering out players that aren't prepared or just want to try and see if they can finish the game on an incomplete theory. Since the digital prototype relies on evidence to communicate their idea, and having evidence such as the E4-TRACE for Elara or the CONF_TAPE for Kae, helps a lot in establishing the evidence to answer each question, as it will later be analyzed in chapter 9, is that the players who want to convict Elara already know the evidence that they could present for each step, using her presence to say that she was the one who killed Arthur, and establishing her impairments for the motive. For Kae it's a little bit harder, since a player who doesn't have his confession tape, and didn't get the F1 evidence, and didn't establish that Kae was the culprit in the August Incident, they might be able to say that Kae was the one who shot Kae, but then have a hard time establishing the why he did it.
> 
> This section is also really fragile in the digital prototype, it's possible to end and present the theory, but it's currently laking ranged options to cover the different possible evidences and paths that players want to use in each step, requiring at this current state, my presence during the playtesting sessions, to understand their intentions and present the right combination that reflects their line of of thought, but it will be expanded on chapter 9 the critearia for this kind of assistance.  

**7.15** (R) What did the slideshow ending look like, and why was it replaced by the cell scene? — *◐ Partly: Ch8 Q24 (flag mapping) and the 8.3 Ending note (cells)

> It's very similar to the system implemented now, but instead of the cell scene, it would show other panels to reflect the suspects reactions. It was replaced by the cell scene, because it made sense for the player to explore the Jail Cell environment, and since I had the dialogue engine figured out, it would allow me to implement outcome and reaction variations much easily. Where if I went with the decision to go with slideshow, it would require me to paint and have serviceable art panels to provide the same outcomes. Currently it still has a slide, but they're more of a placeholder for later actual outcome panels to suggest the outcome of both after their reactions. Currently it just provides different art panels with the portraits of each one with the background color of being different to differentiate the different endings. The illustrations are very simple and were made to fit the overall aesthetic, and explore artistically through semiotics of color the tone of those outcome, with the possibility of having different color Palettes: The first one being "The Terracotta / Rust / Dark Crimson + Teal / Cyan Palette" the Burnt Orange / Terracotta / Deep Blood-Red color aims to signal grief, heat, guilt, danger, blood, anger, or inescapable weight, with the contrasting Teal / Turquoise / Ice-Blue aiming to signal the cold reality of their sentence. The second one being "The Magenta / Violet + Acid Green Palette", the Magenta / Violet / Deep Plum colors aiming to explored the altered perception, surrealist 

## 7.2.6 The Dream Sequence

This sequence can be seen here (Figure X). The way that the player can trigger this sequence, can be either in the bathroom, or anywhere else, with different outcomes depending on where the player decided to consume the Moon Drug, by equipping the AI + E15 in the slots and clicking on the detective player model. 

ClickOn.LightPerson.Object

→ `DISPLAY_DIALOGUE_WINDOW` → `LIGHT_PERSON_DREAM_00` → options `TRIGGER_OPTION_00` / `TRIGGER_OPTION_01` → `LIGHT_PERSON_DREAM_01` → `POST_DETECTIVE_DREAM_01` → connects forward to `TRIGGER_OPTION_00` or `TRIGGER_OPTION_01` _(per Missing Links rule: `POST_LIGHT_PERSON_DREAM_00` connects to either `TRIGGER_OPTION_00` or `TRIGGER_OPTION_01`)

If the player decided to trigger the sequence during inside the bathroom, he then returns back and can continue the investigation, if he triggerend anywhere else it will set "MILLER_ANGRY_SEQUENCE_INITIALIZED" and force the ending confrontation that can lead to the player getting fired. 


While modelling the game's systems using petri nets was extremely useful to map out practically all the interactions and states for the digital prototype, a different but connected conceptualization for how the dialogue system would work. This distinction was made since it wouldn't be valuable in this stage to fully mapping out each possible line of logic that would be possible to explore within the digital prototype. 

**7.2.6 Dream Sequence**

**7.16** (R) What does the Light Person say, what are the two dialogue options, and does either change anything afterwards? — *Open; the consequence part is answered at 4.20 (G05)*

> What the light Person says is briefly addressed in chapter 5, I don't think it's appropriate to mention in this this chapter since it's always been part of the narrative, but it goes something like:
>  "You wanted the truth, but as you can see, its nothing but pure darkness. We are just merely vessels for our minds and our senses to perceive something, an illusion, because it's so paradoxical to be existing here, that we try our hardest to be anywhere but here. Ironically you desire truth, but you still can't and refuse to comprehend it, even seeing it directly with your own eyes" and the player then has two options to either ask "Who are you ?" or "What is the meaning of all this" both will result in the same answer "I'm nothing, that yet exists, the deepest desire you can't and won't fulfill. All you can really do is wait, just like all of us, until you start perceiving something that you can actually comprehend and accept. It was nice talking to you, you'll be seeing me anytime you dare to look". 

**7.17** (V) Taking the drug outside the Bathroom triggers Miller's angry sequence. — *↪ Answered: Ch8 Q30
## 7.3 Dialogue Narrative System

The dialogue narrative system unlike the modelling the architecture using petri-net diagram, was created as a separate scalable system that would work on any narrative that followed the *Two-Slot Epistemic Interaction System*. 

## 7.3.1 Design Objectives

Before implementing the full interconnected game architecture in Unity, I needed to establish how the dialogue system would operate in practice. The tabletop workshop had already confirmed that players could naturally connect investigative questions to case evidence. The central design challenge was building a scalable, non-linear dialogue system capable of recognizing a player's investigative intent based on the evidence equipped in the two slots within a given narrative context. Reviewing how workshop participants paired items and phrased their inquiries also revealed recurring question patterns and lines of reasoning that I would not have anticipated by myself.

The fist design objective was to build a dialogue engine that explored a different solution to the  problem with the automated deduction trees, building directly upon Clara Fernández-Vara’s critique of the traditional detective game. In conventional detective games, the player's interpretive role is minimized because the software performs the critical reasoning, reducing gameplay to collecting clues that trigger predetermined deductions.

To create this system for a playable digital prototype, I evaluated two established approaches before designing a custom solution.

- **Generative language models.** Using an LLM to generate questions and suspect responses dynamically would accommodate open-ended player phrasing, but it introduced major risks regarding narrative and character consistency. In an epistemic investigation where every detail shapes the player's interpretation, hallucinations or unscripted concessions could undermine the case. Even during the live workshop sessions, where I improvised responses as a facilitator, I strictly bounded every character's answers to respect their narrative constraints and guide players toward the authored evidence traces. Giving up that authorial control in a digital build would create unpredictable logic failures.
    
- **Branching dialogue trees and automated deduction.** The commercially dominant approach in detective games relies on branching dialogue trees or inference engines that pre-compute a fixed solution path. In those models, the player selects from pre-authored branches whose evidential meaning is already decided in advance. As Fernández-Vara observes in her critique of static detective puzzles, treating each clue as a key to a single predetermined lock reduces investigation to a sequence of mechanical unlocks rather than active reasoning. Furthermore, scaling a branching tree across multiple narrative flags creates a combinatorial authoring burden, requiring entire conversations to be duplicated for every state change.

To avoid both unscripted generation and rigid branching trees, I designed a state-dependent dialogue engine organized around **Logic Chains** that can be best described as units of investigative reasoning . This system means to treat the interrogation room as an open epistemic space. Equipping evidence in the Two-Slot Epistemic Interface does not automatically solve the case. Instead, it allows the player to construct a conversational hypothesis and test it against a suspect's epistemic resistance. The burden of interpretation remains on the player, making critical exegesis the core gameplay activity.

This architecture intends to align with Mateas and Stern's neo-Aristotelian model of interactive drama, which builds on Laurel's adaptation of Aristotle's poetics. Mateas and Stern argue that genuine **dramatic agency** emerges when there is a structural balance between top-down **formal constraints** (authorial plot necessity and dramatic probability) and bottom-up **material constraints** (the affordances provided by the interface and character state).

- **Material constraints from below.** Provided through the **Two-Slot Epistemic Interface**, inventory reports, interview modes (_Inquiry_ and _Confrontation_), and the suspect's inferable motivations. The interface offers clear material affordances that allow the player to assemble logical arguments.
    
- **Formal constraints from above.** Governed by dramatic probability, global narrative flags, threshold rules, and suspect resistance. As the player builds argumentative pressure, formal rules narrow the space of dramatic probability, guiding the interrogation toward a necessary dramatic crisis, with the suspects internal arcs or in the final verdicts.

By balancing material affordances with formal narrative constraints, the system intends to explore a different approach in solving the tension between interactive agency and authorial design, in order to evaluate if the player choices lead to coherent, emotionally resonant narrative resolutions with actions that intend to feel consequential.

The last design objective is that the system must be authorable within prototype scope. The thesis is a solo project with a bounded development window. A solution that requires an AI reasoning engine, a real-time drama manager, or exponential authoring across narrative branches would not be achievable.

In order to understand how this dialogue narrative system attempts to reach that goal, it would be better understood with a system overview explaining how those concepts were put into practice. 

### 7.3.2 System Overview

The system can be understood through four groups of concepts: what the player brings to a conversation, what the author prepares in advance, what the system remembers about each suspect, and which rules decide when the story reacts. The definitions stay at the conceptual level. The implementation is covered in the next chapter.

#### What the player brings

- **Evidence.** The documents, reports, recordings and other material the player collects during the case. Evidence is the player’s main vocabulary in an interrogation. The player never names a topic. They decide which items belong together.
    
- **The Two-Slot Epistemic Interface.** The primary material interface through which the player formulates investigative hypotheses. The player equips up to two items (Slot A and Slot B), and the same item cannot occupy both. The questions available to the player depend on this choice. One item on its own opens one set of questions, and the same item paired with a second can open different ones. The player decides what to place on the table, and the system surfaces the questions that choice makes possible.
    
- **Interview Modes: Inquiry and Confrontation.** Two ways of approaching the same evidence. _Inquiry_ is soft probing: asking what an item means and gathering the suspect’s account. _Confrontation_ is accusatory pressure: pointing at a contradiction. Every dialogue node belongs to one mode, so the mode determines which step of a line of reasoning the suspect can answer. Moving a line of reasoning forward may therefore require switching between modes mid-conversation.
    
- **Conversational Proposal.** The unit the system evaluates each time the player acts. It combines the equipped evidence, the chosen mode and the suspect being addressed, read against that suspect’s history and the current story state.

#### What the author prepares

> The idea to how the trigger evidence IDs were configured is that it allows different trigger evidence configurations such as (ex. E8R, E4R, E4-C, E4-TRACE), in this case the Require All triggers (AND) is set meaning that the possible combinations for this question to appear are (E8R, E4R);  (E8R, E4-C); (E8R, E4-TRACE); But if the "Require All triggers (AND)" is not set (ex. E8R, E4R, E4-C, E4-TRACE), this means that any of this evidence equipped will allow the question to be displayed. 

> There is specific way the dialogue was designed. A primary question is meant to be main one, or the most relevant option basically displays over a ranged question with a combination in the slots.  

> Writing this "[Show {evidence}]" on the detective question field, basically displays the evidence names on the question, meaning [Show {evidence}] for the (ex. E8R, E4R, E4-C, E4-TRACE), will display all of the name combinations depending on how it's configured.

> A Variation response field if configured allows the author to contextualize the player more quickly if he decides to return to a chain later, or just provide a variation response to a question that does not advance the chain.

> The weak questions configuration can have varied functions depending on the context. First it serves to guide the player through the chain by providing a vague context question that can hint to the logic it expects the player to continue showing in order to progress:  (NOTE: this is specific node that is conditioned by the player first needing to establish the connection of the witness and Elara's feet condition)  (ex. [Show {evidence}] "This report here proves that you were at the scene. Explain how it got there."), in this example for the weak question, it allows the player to equip the evidence that actually proves she was present at the scene, (E4-TRACE), punishing the player by reducing the character's patience. Second function if the author notices that players are equipping evidence without thinking about them first within that context, is to write a vague follow up within the context using primary question or ranged (ex. "[Shows {evidence}]" This was why you stopped taking you medication ?") with the necessary required evidence to cover the intended combination the player wants to use in that specific scenario, and then write for the weak question the same detective question. The third function is to provide diegetic feedback that a certain combination does not fit that node or wasn't covered, while also forcing the player out of the interrogation (without breaking the character's patience if not exhausted), aiming to make the player rethink the evidence that they are equipping within that context, or to look for more that are a better fit. 

> The author can also condition the dialogue in different ways that would allow for a even more complex dialogue intention, by writing {FLAG_ELARA_MOON_ADDICTION} for the detective question. First it can have the function to condition a certain question until a certain flag is established first (Ex."{FLAG_KAE_RESPOSIBLE_AUGUST_INCIDENT} Arthur was already targeted in August. The pattern shows Kae escalating. He came back to finish what he started.”). Another function would be condition a certain question based on what what previously established to create a more complex detective question/confrontation for a certain trigger combination : Trigger evidence: E7R, E4R, E4-TRACE (ex. {FLAG_ELARA_BLACKOUT} “The temporal report puts Elara at peak Moon effect from 21:00 to 01:00—covering the entire TOD. Her soles are cut with fresh alley asphalt. She wasn’t asleep at home; she was in that alley, impaired.”), since each node is registered, the authors can create conditions that can cover any valuable intention with the act of playing essentially being a way of the player showing what they know and having the possibility to reward that knowledge by providing a dialogue specific to that established narrative flag. 

> This narrative system was created to allow inquiries and confrontations to be configurable in a way that can cover and reward the player's investigative questions and provide enough narrative tension and consequence to reward the player deductions.  

- **Logic Chains**. Authored lines of investigative reasoning, such as “prove the suspect was at the scene”. A chain is an ordered set of steps that the player builds up across one or more conversations, and it is not a rigid conversation tree. Each suspect has several chains, and the evidence the player brings decides which one opens. Once the player is inside a chain, the other chains are set aside until it ends or breaks. A chain can also stay unavailable until a story flag is set or earlier steps have been visited.
    
- **Dialogue Nodes** (`nodeID`). One step in a chain’s argument. A node defines its mode and the evidence that advances it (`requiredEvidenceIDs`). It also defines the evidence related to it (`logicRangeEvidenceIDs`) and the questions and responses attached to it. The first time a question is asked, the suspect gives a base response. If the player repeats it, the suspect gives a variation.
    
- **Evidential Fit.** For any node, the equipped evidence falls into one of three categories:
    - _Advancing evidence_ matches what the step requires and surfaces its main question. Two items authored to work together rank above either item alone. The more specific the proposal, the higher its priority.
    - _Related evidence_ is relevant to the same line of reasoning. It surfaces additional questions on the step and keeps the argument alive.
    - _Out-of-range evidence_ matches nothing. Outside a chain it simply produces no question. Inside a chain the suspect deflects, which costs patience (see below).
    
- **Evidence Interactions.** Baseline reactions to an item or pair that exist outside any chain. They are always available and never cost patience. They are hidden when a chain question already covers the same evidence. Allow to configure delayed outcomes, such as an item that comes back from processing hours later. 
    
- **Slip Events**. Moments when a suspect’s cover story cracks, or establishes a meaningful flag within the narrative. They are attached to specific questions and normally fire once per suspect. A slip can hand the player new evidence and can set narrative flags, so it is the main way a conversation changes the rest of the game.

#### What the system remembers

- **Suspect Memory.** Each suspect individually remembers which steps and questions have been used, which chain they are inside, and a bookmark of where each chain stopped. The bookmark lets the player later resume a line of questioning. This memory is what lets a cover story persist across several interrogations.
    
- **State Counters (Patience and Strength).**
    - _Patience_ is a suspect’s social willingness to endure questioning. It drops when the player, in the middle of an argument, presents evidence that doesn’t fit. The first misstep gets a diminished response. A second consecutive misstep breaks the chain. At zero the suspect stops engaging and enters a cooldown measured in in-game time, after which patience is restored. Repeated depletions escalate: first a warning beat, then, at the limit, the story intervenes.
        
    - _Strength_ (`strengthCharacterID`) is a suspect’s accumulated argumentative pressure. It grows when the player’s questions advance a chain. By default each Confrontation question adds one point and Inquiry questions add none, unless the author says otherwise. Each question counts once and strength is never reset.
    
- **Narrative Flags.** Global yes/no facts about the story state. Slips, evidence acquisition and patience events set them. Chains, questions, suppression rules, narrative rules and endings read them.

#### What the system decides

- **Threshold-Based Narrative Rules**. High-priority background evaluators. They run whenever a flag or a strength value changes. A rule’s conditions can require flags to be set or unset, and can require a named suspect’s strength to reach a threshold. When conditions pass, the highest-priority rule plays its Scripted Narrative Sequence, once if so authored. Timing is deliberately cautious. A rule driven by strength waits for the current answer to finish, and any rule waits while another panel is open.
    
- **Scripted Narrative Sequences.** Authored, linear pages of dialogue that the system plays rather than the player prompting them. They are used for rule triggers, patience warnings, cooldown lines and briefings.
    
- **Narrative Suppression and Chain Reset.** Two safeguards that keep authoring manageable. Suppression retires chains and interactions once a flag shows they are obsolete, for example after a suspect has already reacted to an item. After a patience cooldown, a reset package can reactivate chains and clear flags so the player can revisit them. These rules switch existing content on and off by state, so conversations don’t have to be duplicated for every state change.

#### The Player Interaction Loop

The loop has five moments, repeated for as long as the investigation continues.

1. **Frame a proposal.** The player approaches a suspect, chooses Inquiry or Confrontation, and equips zero, one or two items. If the suspect has run out of patience, the conversation does not open. Only a short fallback line plays.
2. **The system reads the proposal.** It compares the evidence and mode against the suspect’s chains, memory and the current flags. It builds the list of questions the proposal supports, ordered from most specific to most generic. A resumable line of questioning and combined items come first. Single items and baseline reactions follow, and the deflecting weak question comes last. Anything the proposal does not support does not appear.
3. **Commit to a hypothesis.** The player chooses one of the surfaced questions. The player’s interpretive work is here: deciding which evidence to pair and which question to press.
4. **The suspect responds.** There are three possible outcomes:
    - If the question advances a chain, the suspect answers, the chain moves on, memory is updated and strength may rise.
    - If the question triggers a slip, new evidence or flags enter the game.
    - If the evidence was out of range, patience drops and the suspect deflects.
5. **The world reacts.** Flags gate or suppress other chains. Counters cross thresholds, so patience warnings fire and narrative rules interrupt with scripted sequences. The player then returns to step 1 with a changed suspect, possibly with new evidence in the inventory.

In terms of Mateas and Stern’s model, steps 1 to 3 are where the **material constraints** operate, because they are what the interface lets the player express. Steps 4 and 5 are where the **formal constraints** operate, because they decide how the story answers. The system never declares a hypothesis “correct”. It only lets the suspect yield or resist.

> The player interaction loop would only make sense if during the accusation screen they are able to communicate their theory and make the final decisions that influence the cathartic and resolution moments of the game.
#### Trade-Offs Accepted

The dialogue system architecture accepts trade-offs that should be named explicitly.

**Authored content over emergent content.** The player cannot ask questions the designer did not anticipate. This constrains the range of investigative expression available.

**Legibility over mystery.** The system communicates which evidence unlocks which questions, though it does not tell the player what the evidence means. This distinction between legibility of operational rules versus opacity of interpretation was central to the workshop findings and it aims to be preserved in the digital prototype.

**Evidence-bound reasoning over free-form reasoning.** The player's expression of investigative intent is constrained to by the evidence they have acquired. This is the price of evidence-gated progression.

**Intent inferred from evidence over intent expressed in words.** The system recognises what the player means from the evidence and mode, not from how they would phrase it. This makes recognition reliable and keeps the suspect’s answers under authorial control, which was the reason for rejecting generative models. It also means two players with different intentions who equip the same items and mode get the same questions, and the system cannot distinguish them.

> But the system does not mean to cover every possible question possible, it means to reward the player with knowledge based on the evidence and flags that they've established prior, it means to guide the player towards better paths that can or cannot cover their desired question, with the purpose of the character's response to answer even if lightly some of the questions that they weren't able to ask.  

**Graded outcomes over binary success**. The system never declares a hypothesis correct or incorrect. Responses vary in degree: a suspect answers, resists with a diminished response, or slips and concedes something. Strength accumulates, flags combine, and the investigation ends in one of several endings rather than a single solved state. Failure is also rarely terminal inside a conversation, because patience recovers and chains can be revived. It only becomes consequential when the cost accumulates, for example when depletions escalate towards Miller’s intervention.

> The success of the narrative dialogue system depends on good writing. The system not being generative requires the writer to elaborate questions and responses meaningful enough to guide and reward the player towards paths that reward their investigative efforts towards a more solid theory than the one they started with. Also requiring continuous playtesting to map out and design questions and paths for the players to express themselves in a meaningful way. 

These trade-offs are not weaknesses to be hidden. They are the conditions under which the prototype operates, and the evaluation chapter should examine whether players experience them as acceptable constraints on investigative agency or as limitations that undermine the intended experience.

The Narrative system and how it works, its one component of the experience, being more of the brains of the narrative system while the action component that is explored through the UI, and the system architecture would also need to fall into the decision of how is the game going to feel and look like. 


**7.3 Dialogue Narrative System**

 **7.18 ★** (R) Why not Ink, Yarn Spinner or an asset-store dialogue system? Ch8 Q5 says "answered in chapter 7", but 7.3.1 discusses LLMs and branching trees, not those tools. — *⚠ Conflict: Ch8 Q5 vs 7.3.1; add one paragraph here*
 
 > Ok, then maybe I need to make it explicit,  "Ink, Yarn Spinner or an asset-store dialogue system", these are tool that don't fit at all the kind of dialogue engine that I needed that would work with the Two Slot Epistemic System, with that in mind, check what I've written to see why, if could just name those options explicitly when explaining why not the branching tree option. With the explanation of the dialogue system hopefully being enough to explain why those tools woudn't work. Plus I don't have money, and I don't want to pay a license, If I'm able to build my own custom dialogue engine that fits the specific needs of the digital prototype, then I'm not going with those options. 
 
 **7.19 ★** (R) You reject an LLM at runtime but used AI assistance while authoring. How do you reconcile the two? — *◐ Partly: Ch8 Q22. Disclosure is canonical in Methodology (G07); 7.3.1 keeps only the runtime vs authoring distinction*

> I'm only using AI assistance while authoring, because I'm not a skilled writer, I don't have money to buy one, and I'm able to speed up the process to have a serviceable dialogue to validate my thesis. The idea is that in the future I'm able to write those lines by myself, and that's also the reason why I reject LLMs at runtime, since when I'm using AI assistance to write dialogue lines, it's also my job to review the quality of the output and change whatever is necessary to fit my view, as with using LLM for dialogue, I would need to create constraints for the LLM to produce the outcomes that I wanted and still wouldn't guarentee that the output is consistent, plus it would also be a limiting solution, since a paid service is out of the question, and a weak local LLM would require a lot of work just to get it to work, and it could risk the results lagging when the player played. This way, I built a system that not only works for this project, but can be configured later for any desired changes related to dialogue. 
 
 **7.20** (L) Which Fernández-Vara work is the "static detective puzzles" critique from? — *Open*

>Automated deduction comes primarily from two of Clara Fernández-Vara’s foundational DiGRA papers on detective and adventure game design:

> 1. **Fernández-Vara, C. (2018).** *"Game Narrative through the Detective Lens."* In *Proceedings of DiGRA 2018*. Digital Games Research Association.
> 2. **Fernández-Vara, C. (2013).** *"The Game's Afoot: Designing Sherlock Holmes."* In *DiGRA '13 – Proceedings of the 2013 DiGRA International Conference: DeFragging Game Studies*. Digital Games Research Association.
 
 **7.21** (R) Where did the Logic Chain idea come from (Ace Attorney "press", Danganronpa, Disco Elysium's thought cabinet, your own rehearsal logs)? — *◐ Partly: 7.3.1 credits rehearsal patterns*

> The idea came from me, when I tried to think of a solution to the combinatorial explosion possible within the logic chains. I thought about this as a solution to that problem and also based on the design rehearsals, and how I could translate the player's theory building aspect into a dialogue system that could give appropriate answers based on the player intentions that didn't have, or provided a solution to the exact evidence friction of games like Ace Attorney,  Danganronpa or LA Noire. Since the player could always present an evidence that would be in logical range of a certain argument, and the game shouldn't punish an actual good deduction that didn't have the exact evidence, but the system should also be configurable enough to allow me to create different ways of configuration, since an exact match might be needed in certain contexts, while being able to add other options if needed to cover others lines of thinking that I might've missed. 
 
 **7.22** (R) The 7.3.2 blockquote notes: keep them as the plan, or remove them? — *↪ Answered: 8.1.3 author note ("can be removed from Chapter 7"); "Authoring a chain" covers them*
 
 **7.23** (R) "Related evidence" no longer works as planned. Keep Ch7 as the plan and record the change only in Ch8? — *↪ Answered: 8.1.3 "Departures from the Chapter 7 plan"*
 
 **7.24** (R) Which of the 7.3.2 trade-offs did the build actually realise? — *Open; canonical at Ch8 Q43*

> These trade offs are based on the dialogue engine of the build, the dialogue system explained in this chapter, explains how the dialogue system works in the build, and linking it to the theoretical references. But it can be analyzed for chapter 9, since a lot of content is missing to validate the full potential of this dialogue system, as well as playtests sessions. 

 ---
## 7.4 Interface and Presentation Planning

The final part of the prototype’s conceptualisation concerned how the investigation should feel and how the player should interact with it. These decisions had to be made before development began because they constrained the scope of the project, the asset pipeline, and the usability of the dialogue system. The audio-visual production and the concrete behaviour of each interface panel are covered in Chapter 8. This section documents the design intent, the interaction problems identified during the workshop, and the iteration history that led to the implemented interface.

Two framing notes apply. First, this section describes planning, not build. The concrete behaviour of each panel—drag rules, hover states, character limits, timings, and final layouts—is specified in Chapter 8. Second, the design was iterative. The figures cited below pair early sketches with later layouts, and these pairs are part of the Research-through-Design evidence for this chapter.

### 7.4.1 The Feel of the Game

The first presentation decision concerned perspective and dimensionality. An earlier design proposal had imagined navigation in a 3D isometric perspective. During the conceptualisation of this narrative, I considered instead making the game in a visual-novel style, since the player would only be able to explore a limited set of rooms (Figure X). That option was abandoned for three reasons. It would not be scalable: if the project were extended, the navigation-specific assets could not easily be reused. It would require either generating sprites with AI or spending a large part of the limited development window drawing minimal room sprites and character animations, which would still risk looking stiff during interrogations. And it would have moved the project away from the spatial exploration that workshop participants had already shown interest in.

The decision to use an isometric 3D perspective therefore preserved the original vision for the project while remaining achievable. It allowed me to learn and develop in 3D, to scale the environment more easily, and to use free 3D assets, animations, and character models as placeholders that could be replaced if the project were developed further. The audio-visual side of this decision, including final asset use and production, is discussed in Chapter 8.

### 7.4.2 Interaction Design Problems

The two-slot mechanic had already become, during the workshop, the essential middle ground between the system recognising the player’s intention and the player being able to present the evidence they wanted to show within a given context. The interface therefore had to support three things at once: the player’s expression of an investigative intention through Inquiry or Confrontation, the player’s ability to organise their case, and the persistent pressure of the in-game clock. The clock had to remain visible at all times to build time pressure.

Within that brief, the UI planning centred on three problems.

First, evidence cards had to be visually distinct but still recognisable. There were many pieces of evidence, most of them reports with similar formats, and during the workshop the facilitator often had to help participants find the report card or document they wanted to present. Each evidence card therefore had to communicate its relation to the underlying report quickly, without requiring the player to read the full title every time (Figure X).

Second, equipping evidence had to be fast enough to communicate intention during a conversation, but not so frictionless that the player could endlessly test combinations to see whether something new appeared. The decision was to implement a dragging interaction to one of the slots, mirroring how players had physically dragged cards during the workshop sessions.

Third, participants had organised their evidence in different ways during the workshop. The interface therefore needed tools that would let players sort evidence by suspect, theory, or timeline without the system performing any deduction or investigative reasoning for them.

### 7.4.3 First Iteration: Side-by-Side Dialogue and Case Folder

The first design iteration organised the screen in two parts (Figure X). The left side was focused on dialogue and the two slots; the right side held the inventory and the clock. The layout resembled a Disco Elysium-style arrangement, so that dialogue would not interfere with the player’s ability to see the action on screen while still allowing them to read dialogue and drag evidence into the slots (Figure X).

In this iteration, dialogue was shown in a column style, with questions and character responses registered alongside one another. The narrative system had not yet been conceptualised, so the options were rendered from the evidence the player chose and the intention they were pursuing: Inquiry, Confrontation, or End Conversation. This first concept was abandoned because it was too limited and obscured the player’s dialogue decision.

The inventory was designed to resemble an actual police folder on the right side of the screen. It allowed the player to see the information they needed from the case folder while retaining the dialogue context on the left, and to drag evidence from the folder into the slots in a way that mimicked the physical interaction of the workshop. The inspection panel aimed to resemble the folder itself: the player could zoom in and out and pan around a document, and could create and organise evidence in different folders in a way that resembled the workshop sessions (Figure X).

### 7.4.4 Second Iteration: Centring the Investigative Act

The second iteration repositioned the player’s action at the centre of the screen. This iteration is closer to the interface explored in Chapter 8.

Dialogue affordances became part of the main panel itself. The player could switch between Inquiry and Confrontation while in the panel, and the questions displayed depended on the equipped evidence, following the logic described in §7.3. The player could also scroll through the dialogue history. A quick menu allowed evidence to be dragged from either the inventory or the equipped folder directly into the slots, and a conversation archive allowed the player to revisit previous dialogue and see which evidence had triggered it (Figure X). The archive was intended to support reflection: it lets the player reconstruct their own line of reasoning without the system interpreting it for them.

The inventory was reconceived as the detective’s case file. It could open either to the full evidence list or to the player’s equipped folder, and it covered the whole screen when opened (Figure X). The important design shift was that the player could organise folders and equip evidence without closing the inventory, so that sorting and arguing were part of the same workflow. Inside a folder, the player could switch between viewing its contents and moving evidence into it. The HUD sat in the top-left corner with inventory and folder icons that opened the appropriate panel.

Inspection and reading were planned as a close-up evidence mode with note-taking, page navigation, and equip controls. The concrete layout and interaction rules for that mode belong to Chapter 8. What matters for the design architecture is the principle: inspecting evidence should feel like handling a document, not like opening a database entry.


> Note: I should explain here the process behind building the evidence cards for the UI. 

### 7.4.5 Design Principles Carried into Implementation

The interface planning produced a small set of principles that constrain the implementation described in Chapter 8.

Evidence must remain legible at a glance, because the player’s main expressive act is choosing which evidence to put forward. Equipping should involve deliberate friction—dragging rather than instant selection—so that the player commits to a proposal rather than testing combinations passively. Organisation tools should help the player sort and retrieve evidence without performing deduction for them. Dialogue context and the clock should remain available while the player works with evidence. And the interface should never confirm an interpretation in advance; it should let the player commit to a hypothesis and let the story answer.

Because Unity’s UI Toolkit follows a web-like logic similar to HTML and CSS, the visual and functional aspects of the interface were first prototyped in a web environment before being adapted into Unity (Figure X). The concrete build, final panel behavior, and audio-visual implementation are specified in Chapter 8.

### 7.4 Interface and Presentation Planning

**7.25** (R) Isometric 3D vs visual novel is argued in both 7.4.1 and 8.3.1. Which chapter keeps it? — *◆ Decision*

> Maybe mention it here, since it's related to the planning process, but the explanation should cover the decision on why it was made, if it makes sense to also mention in chapter 8, some other aspect let me know. 

**7.26** (R) How were the evidence cards designed? — *↪ Answered: Ch8 Q50; replaces the note in 7.4.4*

**7.27** (R) Dragging as deliberate friction vs hotkeys in the build. — *↪ Answered: Ch8 Q45*

**7.28** (R) "Clock had to remain visible at all times" vs the build hiding it. — *↪ Answered: Ch8 Q58*

**7.29** (R) What made the Disco Elysium column layout "too limited"? — *↪ Answered: Ch8 Q46*

**7.30** (R) What tool did you use for the web prototype, and what didn't carry over to UI Toolkit? — *◐ Partly: Ch8 Q66 (what didn't carry over); tool not named

> There's no tool, the Web prototype, is a simplified version of the UI, done in html, css, javascript since I didn't have that much experience with the Unity's UI Toolkit at first, and this allowed me to make the conversion from one to the other, only having to fix some things to match the UI limitations of the UI toolkit. 

## 7.5 Summary

This subchapter has described the base architecture of the digital prototype: a Petri net-inspired state machine adaptation focused on videogame logic, converted into a state-machine reference for authoring, debugging, and documentation. The architecture connects evidence, dialogue, space, time, and narrative consequence through a shared flag space, allowing each system to operate independently while remaining coordinated with the others. It functioned as the base architectural structure of the prototype rather than as an exhaustive specification, and was continually reconciled with the implementation as the prototype evolved. It provides the operational foundation for the narrative and dialogue systems described in 7.1 and 7.2. The following subchapter describes how this architecture was implemented in the digital prototype, including the evidence system, dialogue UI, countdown management, and ending resolution.

**7.5 Summary**

**7.31** (R) The summary says "this subchapter" and cites 7.1 and 7.2 as the dialogue systems. Rewrite it to summarise the whole chapter. — *Open*

> Yes, this needs to be rewritten to summarize this whole chapter, and should be double checked to see if this chapter covers and says everything that is needed. 