# 5. Narrative Design: The Authored Case Model

This chapter presents the complete designer-facing model of the case that the player investigates. In Laurel's (2014) terms, this model is the formal cause of the experience: the authored whole that exists before play begins and from which every report, testimony, and character reaction is derived.

## 5.1 Chapter Purpose

Laurel (2014) describes formal causation as flowing downward through six qualitative elements: action, character, thought, language, pattern, and enactment. The case model follows that sequence. The crime defines the suspects. Their motivations determine what they conceal, and their concealment shapes what they say. Their statements and the physical traces of the crime form the patterns the player can test, and the rooms, documents, and interfaces enact those patterns. Table X maps each element to the part of the case that carries it.

| | | |
|---|---|---|
|Element|In the authored case|Section|
|Action (plot)|The crime, its concealment, and the investigation that follows|5.2, 5.4|
|Character|Stoker, Miller, Elara, Kae, and the supporting cast, each defined by what they know and what they protect|5.3|
|Thought|The motivations, impairments, and hidden goals that govern disclosure: Elara's memory gap, Kae's protective deception, Miller's institutional pragmatism|5.3, 5.4.4|
|Language|The evidence reports, statements, and dialogue through which the case is expressed|5.2, 5.4.5|
|Pattern|The relations between documents and testimonies that form testable hypotheses|5.4.5, 5.4.6|
|Enactment|The material presentation of the case to the player|Chapters 6 and 8|

Table X. Laurel's six elements in the authored case.

Formal cause does not prescribe a single sequence of discoveries. It defines a field of competing possibilities in which several interpretations can become plausible, and it fixes what each character can and cannot do within that field. Chapter 7 describes how this static model was translated into runtime rules, which the neo-Aristotelian framework calls formal constraints from above (Mateas & Stern, 2004), balanced against the material affordances of the Two-Slot Epistemic Interaction System.

The player never receives the model whole. They encounter it in fragments: police reports, photographs, physical traces, testimony, and character reactions. Presenting the full model here gives the reader the ground truth against which the player behavior reported in later chapters can be interpreted.

 

## 5.2 The Authored Case

The authored case is a single homicide. On the night of 12 October 2013, Arthur Penhaligon was shot once in the forehead in an alley behind Wharf Street. Two suspects are in custody, and the original investigation was left unfinished.

### 5.2.1 Origins and Scope

The narrative began as a wider mystery set in a small town (Figure X). A private detective investigated the disappearance of a young woman across several locations and a cast of interactable residents. Dream sequences explored the characters' traumas, including the detective's own repressed memory. That scope exceeded what a single developer could implement, test, and analyze within the thesis timeline, so the project was rebuilt around a bounded homicide in one police precinct, with fewer characters and a contained evidence corpus. The original proposal is documented in Appendix X.

| |
|---|
||

|[Figure X — Concept art of the dream environment (left) and the small town (right) from the original proposal.]|

The reduction kept the elements the research depends on: the Two-Slot Epistemic Interaction System, the Inquiry and Confrontation modes, evidence with several simultaneous functions, the organization of evidence into folders, social resistance, the time constraint, the optional Dream Sequence, and the commitment to several defensible interpretations. The missing-person premise also survives inside the fiction, as the archived Mirror Lake file (Case 19) that Detective Thorne gathered before his resignation (Section 5.2.9).

### 5.2.2 Setting and Situation

The case takes place in Gallow's Creek, a deteriorating neighborhood of the fictional city of Oakhaven, under the jurisdiction of the Oakhaven Central Police Department's Fourth District. The victim, Arthur Penhaligon (Figure X), was 42 years old, a night shift supervisor at the city's transit authority, married, and the father of two children. His background profile records no criminal history, no debts, and no known enemies (E22R).

| |
|---|
||

|[Figure X — Arthur Concept Art.]|

Each document is cited by its evidence identifier (for example, E8R for Meredith Gable's witness statement), and the complete evidence corpus is reproduced in Appendix X.

Detective Elias "Dutch" Thorne led the initial investigation between 12 and 15 October and oversaw the arrests of both suspects. On 18 October, he resigned without explanation, leaving an incomplete file and several forensic requests that were never submitted. On 26 October, Captain Miller Turner assigned the case to Detective Julian Hammond Stoker, the character the player controls (MEMO).

| |
|---|
||

|[Figure X — Photographs: crime scene (E18), Elara's feet (E4-C), the two surveillance stills (E10, E10-B), the footprints (E21), the map (MAP), and the portraits (PE, PK, PA).]|

 

| |
|---|
||

|[Figure X — Physical evidence: the revolver (E1), the projectile (E2), the hoodie (E3), the Somnoryl-μ vials (E15), Elara's prescription vial (E13), the wallet (E17), and Thorne's note (TN)]|

The case reaches the player as documents, photographs, and physical evidence. Figure X shows the photographs in the case file, and Figure X shows the physical evidence. The complete corpus, including every report, is reproduced in Appendix X.

### 5.2.3 Elara, Kae, and Somnoryl-μ

Elara Vance and Kaelen "Kae" Ward (Figure X) began their relationship two years before the murder, each carrying significant personal difficulties. Elara, 26, works as a cashier at a local market. She has a fragile relationship with her family, a pattern of emotional dependency on troubled partners, and a long history of treatment for depression and anxiety that she had largely abandoned by the time of the murder (E13R). Kae, 28, grew up in instability and learned to approach the world as hostile and unsafe. He has prior convictions for robbery and car theft, completed his parole in July 2013, and is unemployed (E11R, ARK).

| |
|---|
||

|[Figure X — Concept art of Kaelen (left) and Elara (right).]|

Shortly after they began dating, Kae introduced Elara to Somnoryl-μ, a withdrawn experimental compound sold on the street as "Moon" or "Moonlight" (X2), the name that gives the prototype its title (Figure X). The substance sedates the user and produces vivid, emotionally charged dreams that feel indistinguishable from waking experience, while impairing the formation of short-term memory (X2, N1). Its physical withdrawal is mild compared with that of classical opioids, but its pull on the user is strong. For Elara, the drug became an escape from a waking world she experienced as painful and difficult to control. Her attachment to it was tied not only to dependence but to the emotional relief it provided.

Over time, Kae's relationship with the substance changed. He lost the ability to experience the dreams as pleasurable and took smaller doses only to avoid withdrawal. He kept buying the drug because he believed Elara still needed it, obtaining it on credit from a dealer, Marco Rico, while his debt grew. Having lost his employment, he returned to street robbery to pay Rico, settling part of the debt with stolen jewelry (L1). Elara knew of his criminal past but not of his unemployment or his return to crime.

### 5.2.4 The Firearm and the August Incident

As his debt grew and crime increased around the building, Kae acquired a Taurus 905 revolver with its serial number ground off from an associate of Rico (E1R; Figure X). He hid it beneath a loosened floorboard under the bedroom window and never told Elara that it existed.

| |
|---|
||

|[Figure X — Taurus 905 (left) and Somnoryl-μ (right).]|

On 18 August 2013, at about 19:30, Kae attempted to pick Arthur's pocket as Arthur walked home from the bus stop near Grant Alley. Arthur spun around and shouted. Kae, hooded and with the lower half of his face covered, shoved him against a wall and fled down the alley. No weapon was displayed and no witness came forward. Arthur reported the incident the next day, and it was logged as an attempted theft with no suspect identified (E9R).

In the modelled narrative (the author’s initial concept), this encounter is a coincidence. Arthur was one of several people Kae targeted along the same corridor, and the August incident has no causal connection to the murder. The coincidence is designed to make Kae appear guilty. A careful reader of the robbery pattern, however, finds that Kae's method is to approach from behind, use minimal force, and flee at the first resistance, and that no firearm was ever displayed in the series (E11R, F1). A fatal shooting with nothing stolen breaks that pattern.

### 5.2.5 The Night of the Murder

Elara was not scheduled to work on Saturday, 12 October; she had requested the weekend off a month earlier (E23R). That evening, both suspects injected Somnoryl-μ before falling asleep. Kae's dose took effect earlier and wore off sooner; Elara's was heavier and peaked later, covering the whole window in which Arthur died (E7R, E15R).

While Kae slept, Elara rose in a somnambulistic state. She retrieved the hidden revolver, put on a dark hoodie the couple shared, and left the apartment barefoot in the rain. Arthur had finished his shift at 22:00 and, following his regular routine, was walking from the bus stop toward his car parked at 1812 Wharf Street (E22R).

| |
|---|
||

|[Figure X — Map of the Crime Scene]|

In the alley (Figure X), Arthur noticed someone following him and turned to find Elara aiming a revolver at him without any visible emotion. Terrified, he lowered his posture, and before he could speak she shot him once in the forehead from about one meter away (E2R, E16R). His lowered posture reconciles the slight downward trajectory recorded in the autopsy with a shooter 13 cm shorter than the victim. That detail is deliberately left open to competing arguments about which suspect's height fits the shot. Nothing was taken: Arthur's wallet (Figure X), with $87 inside, remained in his pocket, and his body showed no sign of a struggle (E16R, E17R).

| |
|---|
||

|[Figure X —E17 Wallet (Left) , Contents Inside (Right)]|

At about 22:15, Meredith Gable, an elderly resident of a neighboring building, heard a loud crack and looked out of her kitchen window. She saw a single figure in a dark, soaked hoodie standing over the body. The figure was barefoot, and then walked away toward the south end of the alley. Because of the darkness, the rain, and the distance, she could not see a face or tell whether the figure was a man or a woman. She called 911 at 22:17 (E8R, E8-A). At 22:19, a low-resolution maintenance camera south of the scene recorded a blurred human form moving south (E10R). The first police unit arrived at 22:23.

Elara walked back to the apartment with the same slow, mechanical gait. Kae had woken as his dose wore off, found her gone, and waited. She returned soaked, barefoot, and unresponsive, carrying his revolver, and went back to bed without offering any account of where she had been. Hearing sirens outside, Kae understood that something serious had happened. Rather than call the police or wake Elara, he returned the revolver to its hiding place and put the wet hoodie in the laundry basket. Even without knowing what had happened outside, he recognized that the weapon could link one or both of them to a major crime. His fear turned his knowledge into active concealment.

 

### 5.2.6 Kae's First Deception and the Arrests

At 05:15 the next morning, officers conducting door-to-door inquiries knocked on the couple's door. Kae stepped into the corridor and closed the door behind him. He told the officers he had been watching television all evening and had heard nothing, and that Elara was asleep because she had to work early that morning (E19R). Both claims were false, and the second is contradicted by her employment record (E23R). The officers noted his nervousness, but his account kept them out of the apartment.

Before the police returned, Kae asked Elara whether she remembered anything from the night. She misunderstood the question and described a pleasant dream. She had no memory of leaving the apartment, walking barefoot in the rain, or carrying a gun. Kae took her lack of memory as evidence that she had fired the shot while impaired, without awareness or intent. Blaming himself for bringing the weapon and the drug into their lives, he resolved to keep her from being charged.

Between 06:45 and 07:10, officers executed a search warrant. They recovered the revolver from beneath the floorboard, which showed fresh pry marks, along with the two vials of Somnoryl-μ, Elara's unused prescription, and the wet hoodie (E1R, E15R, E13R, E3R). Both suspects were arrested at 07:25 (ARE, ARK). Elara was still barefoot, her feet cut and cold (E4R). Ballistics later confirmed that the revolver fired the fatal bullet (E2R). Each suspect is tied to the crime by a different set of evidence, and the two sets support competing interpretations of responsibility.

### 5.2.7 Timeline of Events

Image X, documents the whole timeline of events that can be established from the reports and Table X lists the authored events in chronological order, with the document that records each one. Events marked "authored" exist only in the designer's model; no document in the corpus records them, and the player can only infer them.

| |
|---|
||

|[Figure X — Diagram of the Timeline]|

 

| | | |
|---|---|---|
|Date and time|Event|Source|
|18 Aug 2013, ~19:30|Kae's attempted pickpocketing of Arthur near Grant Alley|E9R|
|10 Oct, 14:00–20:00|Elara's last shift before the murder|E23R|
|12 Oct, evening|Both suspects take Somnoryl-μ; Kae's effect peaks ~19:00–22:00, Elara's ~21:00–01:00|E7R|
|12 Oct, before 22:15|Elara leaves the apartment with the revolver|Authored|
|12 Oct, 22:00|Arthur ends his shift and travels to Wharf Street|E22R|
|12 Oct, ~22:15|The shot; Meredith Gable sees the barefoot figure|E8R|
|12 Oct, 22:17|911 call|E8-A|
|12 Oct, 22:19|Camera records a blurred figure moving south|E10R|
|12 Oct, 22:23|First unit arrives; Arthur pronounced dead at 22:29|IR|
|12 Oct, after 22:20|Elara returns; Kae hides the revolver and the hoodie|Authored|
|13 Oct, 01:30|Anonymous call reporting "two shapes" in the alley|E14R|
|13 Oct, 05:15|Kae's doorway interview|E19R|
|13 Oct, 05:15–06:45|Kae questions Elara about the night|Authored|
|13 Oct, 06:45–07:10|Search warrant executed|E1R, E3R, E13R, E15R|
|13 Oct, 07:25|Both suspects arrested|ARE, ARK|
|18 Oct|Thorne resigns|MEMO|
|26 Oct|Stoker is assigned the case; play begins|MEMO|

Table X. Timeline of the authored events. The times of death recorded in the corpus span 21:30–23:30 (E7R, E16R).

 

### 5.2.8 The First Layer: The Complete Account

The modelled narrative contains two separable layers of explanation. The first is the grounded murder case, which carries the moral tension that every legal verdict must address.

Within this layer, Elara shot Arthur Penhaligon. She acted while severely impaired by Somnoryl-μ, in an altered state that compromised her perception and erased her memory of the act. Kae did not commit the murder, but his actions created the conditions that made it possible. He bought an illegal weapon and hid it from Elara, returned to street crime, accumulated drug debt, and sustained their shared dependency. After finding Elara in a disturbed state, he concealed the weapon and lied to the police. His protective behavior implicates him legally and morally even though he did not fire the shot.

This distinction between direct physical action and indirect responsibility is the central moral tension of the case. Elara is responsible for the act of killing Arthur, yet her capacity to understand and control that act was severely compromised. Kae did not kill Arthur, yet his reckless choices and his concealment enabled the crime. The case therefore cannot be reduced to an opposition between an innocent suspect and a guilty one.

Players can resolve this layer fully by examining the reports and photographs and by questioning the suspects. Under sufficient pressure, Kae's own knowledge of the night can be partly drawn out of him: he admits that he invented Elara's alibi because she came home terrified, impaired, and with her feet cut. He stops short of saying that she returned with the revolver and falls back on his false confession, so this admission is as far as his testimony goes. A player who never engages with the second layer can reach any of the verdicts in Section 5.5 using this evidence alone.

The first layer leaves one question deliberately open: how Elara found a weapon she did not know existed. No document answers it. The question is the authored point of entry into the second layer.

### 5.2.9 The Second Layer

The second layer addresses three questions the first leaves open: how Elara found the hidden revolver, why she was the one who acted, and why Thorne resigned. It operates through symbolic/dream logic rather than indexical proof, and it is intentionally underdetermined. It is designed to sustain interpretation and discussion after play rather than to be resolved.

In the optional Dream Sequence, the player encounters a nihilistic entity that enters the consciousness of people who take Somnoryl-μ. It speaks in riddles:

"You wanted the truth, but as you can see, it's nothing but pure darkness. We are merely vessels for our minds and our senses to perceive something, an illusion, because it's so paradoxical to be existing here that we try our hardest to be anywhere but here."

The line echoes the note Thorne left behind, in which he writes that he would rather be anywhere else (TN). Recognizing the echo is meant to lead the player toward the older, closed missing-person file among Thorne's archived materials (Case 19), suggesting that Elara's case belongs to a recurring pattern. A restricted clinical memorandum on the drug records a further anomaly: a small number of long-term users reported convergent dreams with identical spaces and shared symbolic figures (N1).

Within the designer's complete model, the entity chose Elara because her natural predisposition to sleepwalking, combined with the unusually heavy dose she took that night, made her body susceptible to control during sleep. It found the hidden revolver by reaching into Kae's dreams, and it directed the shooting without leaving physical traces. Once a person has taken Somnoryl-μ, the entity retains access to them during sleep, so they never feel fully rested even after they stop using the drug. Thorne resigned because he had uncovered fragments of this phenomenon and understood that it could never be explained or prosecuted within institutional procedure.

The entity's motives are deliberately withheld. The case establishes only that it can enter a person's consciousness through their dreams. Whether it seeks chaos or is experimenting with human minds is left to the player's interpretation, and the case reveals nothing beyond that point.

The second layer is carried by a small set of materials: the police and clinical briefs on Somnoryl-μ (X2, N1), the vials that give access to the Dream Sequence (E15), the surveillance still of the slow-moving figure (E10), Thorne's note (TN), and Thorne's archive, including the Mirror Lake file (Case 19). Pursuing it is optional and does not change the available verdicts. Nor can it serve as evidence before Miller, whose institutional standard admits only what can be documented. Its function is to give the observant player an interpretive frame that connects the murder to something larger than either suspect.

## 5.3 The Knowledge Structure

No character in the case holds the whole truth. Knowledge is distributed so that the investigation cannot be resolved through any single authoritative testimony.

### 5.3.1 Character Positions

Each character enters the investigation with an identity, motivations, relationships, and limitations that govern which actions and disclosures are dramatically plausible.

| |
|---|
||

|[Figure X — Concept art of Captain Miller Turner (left) and Detective Julian Hammond Stoker (right).]|

Detective Julian Hammond Stoker is the player character (Figure X). A relatively junior homicide detective in the Major Crimes Unit, he was transferred to Oakhaven Central after solving a series of rural murders. He stands between two models of investigative work: strict institutional procedure and independent interpretation. Captain Miller is evaluating whether Stoker can handle a major homicide, so Stoker's professional standing is directly at stake.

Captain Miller Turner is the commanding officer of the Fourth District precinct and Stoker's superior and evaluator. He represents institutional procedure. For Miller, a successful investigation produces an identifiable suspect, defensible evidence, and a closed file. He disregards emotional complexity, psychological trauma, and broader social causes unless they can be translated into a prosecutable charge. He is the institutional standard against which the player's theory is tested.

Elara Vance is emotionally fragile, traumatized, and heavily dependent on Somnoryl-μ. Under questioning, she tries to speak truthfully about the fragments she remembers, but shame and a genuine memory gap restrict what she can give. Her loyalty to Kae shapes every answer. She knows his criminal history yet believes he is fundamentally gentle and incapable of murder, and she does not know that he lost his job and returned to robbery to pay for their drug supply.

Kaelen "Kae" Ward has one objective under interrogation: to protect Elara. Driven by guilt over bringing the firearm and the drug into their home, he lies, deflects, and is prepared to confess to a murder he did not commit if he believes it will keep her out of prison.

A small supporting cast completes the case. Meredith Gable is the only eyewitness; her statement is honest but limited to what she could see through a rain-streaked window at night. Detective Elias "Dutch" Thorne is present only through his incomplete file, his note, and his archive. Officer J. "Buck" Buckley recovered much of the physical evidence and is assigned to support Stoker with evidence handling and witness coordination. Officer T. Ruiz filed the incident report and took Arthur's August complaint. Marco Rico, Kae's dealer and creditor, enters the case only if the player pursues Kae's debt (L1).

### 5.3.2 Knowledge Distribution

| | | | |
|---|---|---|---|
|Character|Knows|Does not know or cannot establish|Attempts to protect|
|Detective Julian Hammond Stoker|The physical evidence collected and the statements given under questioning|The full relationship between the clues and the true sequence of events|His professional credibility and an independent theory of the case|
|Captain Miller Turner|Institutional procedure and the evidentiary standard required for prosecution|The emotional and subjective context of the suspects|Procedural efficiency and institutional closure|
|Elara Vance|Her relationship with Kae and scattered fragments of her dreams that night|How she reached the alley or what she did while impaired|Her relationship, her dignity, and her emotional stability|
|Kaelen "Kae" Ward|The firearm's origin, his own crimes, and Elara's condition when she returned|The exact sequence of Elara's actions and whether she intended them|Elara's freedom and her idealized view of him|
|Meredith Gable|The barefoot, hooded figure standing over the body|The figure's face, gender, or identity|Her distance from the neighborhood's criminal activity|
|Detective Elias Thorne|Fragments of a wider pattern around Somnoryl-μ and the closed missing-person file|How to establish the entity's involvement within institutional rules|His distance from a case he cannot resolve within those rules|

Table X. Knowledge distribution across the characters.

This distribution prevents any single testimony from settling the case. Elara cannot explain the crime because she cannot remember it. Kae deliberately distorts his testimony to shield her. Meredith saw only a figure without a face. Miller judges legal adequacy without access to the full truth. The player must construct a coherent theory by cross-checking these incomplete perspectives against the physical evidence.

### 5.3.3 Character as Constraint

Each character's identity and circumstances impose intrinsic limits on what they can say or do. Elara cannot produce a precise account of the shooting under pressure, because her impaired state genuinely prevented the memory from forming. Kae cannot calmly disclose every relevant fact while doing so threatens Elara's freedom. Miller cannot accept intuitive certainty in place of documented evidence, because his role requires prosecutable proof.

These are what Laurel (2014) calls intrinsic constraints: limits that belong to the mimetic world rather than to the system that presents it. They shape what the player is likely to try without announcing themselves as rules. They are also what gives the fictional world its internal coherence. Agency here does not come from removing these limits. It comes from letting the player act meaningfully within a world whose responses stay consistent with each character's motivations and constraints.

## 5.4 The Dramatic Structure

The investigation is a negotiation among characters trying to preserve their freedom, their relationship, their professional standing, or their understanding of themselves. Its dramatic structure is defined by three levels of conflict, five pressures, two independent suspect arcs, and a set of revelations that reshape the player's theory.

### 5.4.1 Three Levels of Conflict

The first is the indexical conflict over who killed Arthur Penhaligon. The physical evidence points in competing directions. Kae owned the firearm, has a criminal record, and may be linked to a documented prior attempt on Arthur. Elara was physically present at the scene while impaired by Somnoryl-μ. Several reports function as misleading leads for players who do not cross-check timelines and physical details (Section 5.4.6). Even when the physical clues align, they do not establish intention or awareness on their own.

The second is the relational conflict over what Elara and Kae will sacrifice to protect each other. Their relationship rests on mutual dependency entangled with concealment and protective deception. Questioning forces these hidden truths into the open and supplies the personal context that the forensic reports cannot.

The third is the institutional conflict over what counts as sufficient proof. Miller demands a clear, defensible accusation, not an exhaustive psychological truth. Stoker must translate an ambiguous human situation into a legally viable charge, knowing that meeting Miller's standard does not guarantee moral justice.

### 5.4.2 Dramatic Pressures

The dramatic situation is unstable before the player begins. The murder has occurred, the suspects are in custody, and Thorne has resigned and left an incomplete file. Miller's assignment of the case to Stoker establishes five pressures:

- Narrative pressure. The crime has already happened, so the player can only reconstruct it, never prevent it.
 
- Temporal pressure. The investigation is bounded by an institutional deadline, so the player must decide which leads are worth the time they cost. Chapters 6 and 8 describe how each medium realized this deadline.
 
- Professional pressure. Stoker's career depends on the outcome; an unsupported accusation ends in his dismissal.
 
- Epistemic pressure. The evidence is incomplete and contradictory, so the player must commit to a theory under uncertainty.
 
- Moral pressure. Neither suspect is a conventional villain, so the player must weigh intention, mental capacity, and consequence.
 

### 5.4.3 Dramatic Action

The player advances the investigation by examining physical evidence, reading and requesting reports, questioning both suspects, consulting Miller and asking him for further records, and, optionally, entering the Dream Sequence. The interaction systems that support these actions are described in Chapter 4, and their implementation in Chapter 8.

### 5.4.4 Suspect Arcs

A suspect's reaction under questioning often reveals as much as their words. Each confrontation backed by evidence moves a suspect along an emotional arc, and the two arcs are authored to run independently.

Kae's protective collapse. Kae begins committed to denial and deflection, sustained by counter-accusations and appeals to the system's unfairness. Each confrontation that exposes what he is hiding, such as his unemployment, the illegal revolver, his drug debt, or his false alibi, wears that posture down. Once enough pressure has accumulated and he realizes that his denials leave Elara exposed to prosecution, he offers a calm, fabricated confession designed to absorb every charge.

The case never labels this confession as false. It tests whether careful players notice that it contradicts the forensic record, most clearly in his claim that Elara never left the apartment, which the witness statement, her injured feet, the trace analysis, and the toxicology timeline all contradict (E8R, E4R, E4-TRACE, E7R). Deciding whether to accept the confession as truth or recognize it as protective fabrication is one of the investigation's central interpretive acts. Once Kae confesses, he never returns to denial.

Elara's gradual devastation. Because Elara genuinely cannot remember the shooting, no amount of pressure can produce a confession from her. Instead, the player's questioning degrades her emotionally. She begins by defending Kae with earnest certainty. Evidence of Kae's deceptions fractures her understanding of their relationship, and relentless pressure with evidence of acts she cannot recall pushes her toward collapse. At the end of her arc she stops engaging, breaks down in tears, and withdraws from the interrogation. Reaching this point is not a failure state; it is an intended dramatic outcome of persistent questioning.

Because the arcs are independent, a player can drive Kae to confess without devastating Elara, devastate Elara without drawing a confession from Kae, do both, or do neither.

### 5.4.5 Revelations

As the investigation progresses, a set of revelations reshapes the player's developing theory (Table X).

| | | |
|---|---|---|
|Revelation|Main sources|Effect on the player's theory|
|Kae's false alibi|Kae's doorway statement, Elara's employment record (E19R, E23R)|Elara was not scheduled to work, so Kae lied about the night; his credibility collapses|
|Kae's hidden crimes and debt|Criminal record, crime pattern analysis, Rico's statement (E11R, F1, L1)|Establishes financial motive, criminal means, and ongoing deception|
|The Wharf Street pattern|Arthur's August complaint, crime pattern analysis (E9R, F1)|Links Kae to the earlier attempt on Arthur, but shows that a fatal shooting breaks his non-lethal method|
|Elara's peak impairment|Toxicology and timing reports (E5R, E7R)|Places Elara at peak impairment during the whole time-of-death window, supporting diminished capacity|
|Elara's discontinued medication|Prescription analysis and medical brief (E13R, X4)|Adds a fragile mental state to her history and complicates readings of her behavior|
|Elara's memory gap|Interrogation, drug brief (X2)|Suggests her inability to recall the night stems from impairment rather than calculated evasion|
|The alley trace|Medical intake, foot-trace analysis, hoodie analysis (E4R, E4-TRACE, E3R)|Matches the debris on Elara's bare feet and the hoodie to the alley, placing her at the scene|
|Kae's false confession|Sustained interrogation, confession tape|Offers a coherent, prosecutable story that collapses when cross-checked against the evidence placing Elara at the scene|

Table X. Key revelations and their effect on the player's theory.

### 5.4.6 Misleading Evidence and Fairness

Whether a report is a red herring depends on how the player reads it. One player hears Kae's confession and convicts him because the story makes sense; another hears the same confession and immediately recognizes it as an attempt to save Elara. The corpus nonetheless contains three kinds of material designed to mislead or to cost time:

- Accurate evidence that points the wrong way. Kae's criminal record, the robbery pattern, Rico's statement, and Kae's medical intake reveal a real criminal life and pull suspicion toward Kae as the shooter (E11R, F1, L1, E12R).
 
- Material that tempts an alternative theory. An anonymous call reporting "two shapes" in the alley and a set of degraded footprints of different sizes can support a theory that both suspects were present (E14R, E21R).
 
- Filler and confirmation. Several reports consume time or restate details already present in the starter material, rewarding players who read closely and costing those who request before reading (for example E8-A, E13R, X4, E17R, E20R).
 

Each misleading lead is fair in the sense that a careful player can find the contradiction that undercuts it (Table X).

| | | |
|---|---|---|
|Misleading lead|What it suggests|What undercuts it|
|Robbery pattern and criminal record (E11R, F1, L1)|Kae is a violent robber who finally killed|The series never involves a firearm or lethal force, and nothing was taken from Arthur (E17R)|
|Anonymous "two shapes" call (E14R)|Two people were present, so guilt is shared|The caller is anonymous and unverified, the timing is vague, and both the eyewitness and the surveillance still record a single figure (E8R, E10R)|
|Footprint impressions (E21R)|Kae was in the alley|The impressions cannot be dated, the tread class is common, and no conclusive match is made|
|Kae's confession|Kae fired the shot|It requires ignoring the barefoot witness account, Elara's feet and trace analysis, and the impairment timeline (E8R, E4R, E4-TRACE, E7R)|

Table X. Misleading leads and the contradictions that undercut them.

Misleading evidence can still produce a verdict that Miller accepts (Section 5.5.3). This is consistent with the institutional conflict: Miller evaluates defensibility, not truth.

## 5.5 The Resolution Structure

The case resolves into three legal verdicts and one institutional failure state. Investigative paths vary widely, but they converge on this bounded set of outcomes, each with emotional variants shaped by how the player treated the suspects.

### 5.5.1 Convergence Architecture

Rather than a single linear sequence or an unmanageable tree of independent branches, the narrative uses a convergent structure of the kind described in Section 2.5.3, in which variance in the middle of an experience matters more than the number of distinct endings (Worthen, 2019). It operates in three layers:

- Investigative variation. At the outset, players choose which reports to request, which objects to examine, and which lines of questioning to pursue. They may concentrate on Kae's criminal history and the firearm, or on Elara's physical condition and impairment.
 
- Interpretive convergence. In the middle of the investigation, players weigh conflicting clues, judge the credibility of Kae's confession, and assemble a theory of responsibility. Player agency is concentrated here: the player decides which evidence is reliable and when the theory is ready to be committed.
 
- Resolution variation. When the player presents the theory to Miller, a private interpretation becomes an institutional judgment. That judgment produces one of a small number of legal verdicts, together with distinct emotional outcomes for the suspects.
 

### 5.5.2 Verdicts, Variants, and Failure

Two players can reach the same verdict and still produce markedly different emotional consequences, depending on which truths they exposed along the way. Table X defines the canonical outcomes. Chapter 8 maps the digital prototype's ending paths onto these verdicts and records which variants the build implements.

| | | |
|---|---|---|
|Outcome|Theory presented to Miller|Emotional variants|
|Verdict 1. Kae convicted of murder; Elara released|The shooting is attributed to Kae on the grounds of weapon ownership, the prior attempt on Arthur, his concealment and, optionally, his confession. Three readings lead here: (a) Kae acted alone and Elara is not placed at the scene; (b) Elara was present but too impaired to be held responsible; (c) Kae is also tied to the Wharf Street robbery series.|Kae reacts with relief that Elara is free and accepts his fate. Elara cannot believe Kae did it and pleads for his release; if she has been confronted with his deceptions, she meets his conviction coldly instead. Miller notes that Kae may face execution.|
|Verdict 2. Elara convicted of manslaughter; Kae convicted of obstruction|Elara fired the weapon while impaired by Somnoryl-μ, which reduces her charge to manslaughter. Kae is convicted for (a) concealing the firearm, lying to the police, or both, or (b) also being present at the scene.|Elara realizes what manslaughter means and can no longer tell memory from dream. Kae blames the detective and fears she will not survive prison. If Kae confessed, he is left shaken by the failure of his self-sacrifice.|
|Verdict 3. Elara convicted of manslaughter; Kae convicted of gun and drug possession|Elara fired the weapon while impaired, but the player (a) cannot prove that Kae concealed the weapon or (b) chooses not to include him in the accusation.|Kae's cover-up stays partly hidden, so the emotional variation narrows: Elara absorbs the primary blame and both suspects are left estranged.|
|Failure state. Case dismissed; Stoker fired|The player commits to an accusation that does not meet Miller's standard, either by choice or because reckless conduct or an expired deadline forces the case before Miller prematurely.|The suspects remain in legal limbo and Stoker loses his position at Oakhaven Central.|

Table X. Resolution outcomes and their emotional variants.

The digital prototype adds one failure that is not institutional, a death in Thorne's archive, which belongs to the prototype rather than to the authored case and is described in Chapter 8.

### 5.5.3 Catharsis

Because the characters remain bound by their established limits, no line of questioning can undo the past. Catharsis in this narrative is not a morally clean victory. It comes from recognizing that every resolution leaves vital questions unanswered.

Outcomes are determined by the accusation and the reasoning that supports it, so misleading evidence can produce an accepted verdict through an incorrect reconstruction. This follows from the institutional conflict: Miller evaluates defensibility, not truth. His response to a successful case is the same whichever suspect is convicted: "The DA will like this. Clean narrative, clear chain of evidence, no dangling suspects the defense can point at." He closes each accepted case by telling Stoker not to think too much about it.

That advice is the point of tension the resolution is built around. Convicting Elara means punishing someone whose conscious agency was compromised. Convicting Kae means imprisoning, and possibly condemning, a man who did not fire the weapon and lied out of protective loyalty. Even with Miller's approval secured, the player is left to ask whether institutional closure amounts to moral justice. The resolution is designed to send players back to the assumptions that guided their investigation: whether possession implies guilt, whether memory loss implies innocence, and whether a confession guarantees truth.

## 5.6 Chapter Synthesis

This chapter set out the designer-facing model of the case: the fabula of Arthur Penhaligon's death in two layers, the distribution of knowledge across the characters, the conflicts and arcs that structure the investigation, and the convergent set of outcomes in which it ends.

The model does not support agency through narrative branching. It supports it through the selection, combination, and interpretation of incomplete evidence. Interpretive paths converge on three legal verdicts and one institutional failure state, each paired with emotional consequences that depend on how the player confronted the suspects. Because Miller judges defensibility rather than truth, the burden of deciding what actually happened remains with the player.

The model is the stable reference for the rest of the thesis. Chapter 6 examines how it was first enacted in the design rehearsals, through printed evidence, a cardboard two-slot board, and facilitator-led role-play, and what those sessions revealed about how players read, combine, and contest the case.