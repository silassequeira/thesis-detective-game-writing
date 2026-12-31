
## Appendix A: Original Design Proposal

This appendix summarizes the design proposal delivered in January 2026, before the project was rebuilt around a bounded homicide (Section 5.2.1).

**Premise.** A detective is hired to find Julie, a young woman who has disappeared, and follows her trail to the small town of Mirror Lake. By day he investigates the town; by night he meets Julie in a shared dream built from her memories, and in which his own past is also hidden.

**Systems.** The proposal described seven systems. Most of them survive, in a reduced form, in the five systems of Chapter 4. 

|System|As proposed|
|---|---|
|Multi-Use Clue System|Every clue can serve as an inventory item, dialogue evidence, a conceptual clue, or a social lever. Clues are classified by epistemic weight, from conditionally relevant evidence to direct evidence.|
|Trust and Patience System|Each character has a persistent trust value (0–100) and a patience meter for each conversation, which resets when the detective sleeps.|
|Two-Slot Epistemic Interaction System|Two slots hold tools or evidence, combined with an intent: Inquiry, Confrontation, or Show Hands (presenting an item without comment). A magnifying glass turns observations into statements that can be used as evidence.|
|Case Construction Folder|Folders organize evidence and map it to hotkeys; clues can be tagged as motive, means, or opportunity.|
|Window of Opportunity (Kairos)|Money limits the number of days available. Characters keep schedules, and a day runs from 7 AM to 12 AM.|
|Dream Sequence|Symbolic spaces built from Julie’s memories. Items are lost each night, but statements persist.|
|Dream–Awake Epistemic Loop|Statements gathered in the dream reframe waking evidence and open new questions, and the reverse.|

_Table X. Systems of the original design proposal._

**Moves later removed.** Special items changed the meaning of an interrogation: a casino coin to bluff, money to bribe, and a crowbar to threaten. They allowed bluffing about evidence, bribery, negotiation, threats, and physical assault. Section 6.4.3 explains why this range of moves was not kept.

**Environments.** Navigation was planned with a fixed isometric camera over simple 3D geometry, painted over to look illustrated. This is the perspective that Section 7.4.1 keeps.

|![[appA-ui-proposal-mockups.jpg]]|
|---|
|_Figure X — Interface mockups from the original proposal: (a) dialogue with the two-slot system, (b) magnifying-glass inspection, (c) using a tool on an object, (d) inventory folders, and (e) the dream sequence._|

|![[appA-env-proposal-layouts.jpg]]|
|---|
|_Figure X — Environment layouts from the original proposal: (a) the detective's office, (b) Rosa's apartment, (c) the town of Mirror Lake, (d) the Mirror Lake hotel, and (e) the dream version of Julie's childhood living room._|

---

## Appendix B: Evidence Corpus

Two versions of the corpus are reproduced here. B.1 and B.2 document the printed corpus used in the design rehearsals (Chapter 6). B.3 and B.4 document the revised corpus of Build 2.7, which Chapter 5 and Chapters 7 to 9 refer to. Appendix D lists the differences between them.

### B.1 Original Evidence Index

In the rehearsals, an item and its report shared the same identifier. The suffix "R", used in the text of this thesis to tell a report from the item it analyzes, was introduced for the digital prototype; here, those reports are marked "(report)". A request paired an item with a department tape: Forensics Laboratory (FL), Medical Unit (MU), Controlled Substances Unit (CSU), or Evidence and Custody (EC).

| ID              | Title                                     | Type       | How obtained             | Request pairing                                          |
| --------------- | ----------------------------------------- | ---------- | ------------------------ | -------------------------------------------------------- |
| FL, MU, CSU, EC | Department tapes                          | Tape       | Available from the start | —                                                        |
| E1 (report)     | The Handgun (9mm Revolver)                | Report     | Computer                 | E1 + EC                                                  |
| E2 (report)     | Single Spent Bullet                       | Report     | Computer                 | E2 + FL                                                  |
| E3 (report)     | Dark Hoodie                               | Report     | Computer                 | E3 + FL; E3 + EC                                         |
| E4              | Elara's Barefoot Condition                | Report     | Computer                 | PE + MU; ARE + MU                                        |
| E5              | Toxicology Report (Elara)                 | Report     | Computer                 | PE + CSU; ARE + CSU                                      |
| E6              | Toxicology Report (Kae)                   | Report     | Computer                 | PK + CSU; ARK + CSU                                      |
| E9              | Arthur Penhaligon's Police Complaint      | Report     | Computer                 | E22 + EC                                                 |
| E10 (report)    | Surveillance Gap Report                   | Report     | Computer                 | E10 + EC                                                 |
| E11             | Kae's Prior Criminal Record               | Report     | Computer                 | ARK + EC                                                 |
| E12             | Kaelen Medical Intake                     | Report     | Computer                 | PK + MU; ARK + MU                                        |
| E13 (report)    | Psychiatric Medication                    | Report     | Computer                 | E13 + CSU                                                |
| E15 (report)    | Moon Drug Vials                           | Report     | Computer                 | E15 + CSU                                                |
| E16             | Corpus Delicti (autopsy)                  | Report     | Computer                 | PA + MU                                                  |
| E17 (report)    | Victim's Wallet Intact                    | Report     | Computer                 | E17 + EC                                                 |
| E18 (report)    | Photo of the Murder Scene                 | Report     | Computer                 | E18 + EC                                                 |
| E19             | Kae Initial Statement                     | Report     | Computer                 | PK + EC                                                  |
| E21 (report)    | Footprints Near Crime Scene               | Report     | Computer                 | E21 + FL                                                 |
| E22             | Victim Background Profile                 | Report     | Computer                 | PA + EC                                                  |
| E23             | Elara Employment Verification             | Report     | Computer                 | PE + EC; ARE + EC                                        |
| X2              | Drug Police Medical Brief                 | Report     | Computer                 | E15 (report) + CSU                                       |
| X4              | Psychiatric Medication Medical Brief      | Report     | Computer                 | E13 (report) + CSU                                       |
| E4-C            | Photograph of Elara's feet                | Photograph | Computer                 | E4 + MU                                                  |
| E10-B           | Surveillance image GC-AL-01               | Photograph | Computer                 | E10 (report) + EC                                        |
| E7              | Ballistics Timing Window                  | Report     | Computer or Miller       | E16 + MU; E16 + CSU; to Miller, E16 or E10 with E5 or E6 |
| N1              | Drug Official Medical Document            | Report     | Computer or Miller       | X2 + CSU; to Miller, E5 or E6 with E15 or X2             |
| E14             | Anonymous Tip at the Crime Scene          | Report     | Miller                   | E21, E8, or E10                                          |
| TR-189-04       | Trace Evidence Analysis Report (E4-TRACE) | Report     | Miller                   | E4 with E21, E7, or E4-C                                 |
| F1              | Crime Report in Area                      | Report     | Miller                   | L1 + E9 or E9 + E11 or L1 + CONFESSION TAPE              |
| L1              | Marco Rico Statement Form                 | Report     | Miller                   | Miller automatically requests L1 after confession        |
| CONF_TAPE       | Kae's confession                          | Tape       | Dialogue with Kae        | Automatically obtained after pressuring Kae              |

_Table X. Evidence index of the design rehearsals. Semicolons separate alternative routes. The table gives the planned routes; the facilitator sometimes accepted other pairings that made sense in the case._

### B.2 Original Evidence Corpus

The reports below are the versions prepared by 18 February 2026, three days before the first official rehearsal. The last sheet adds the two reports reprinted on 23 February (E13 and E17). Each page is labeled with its identifier; the images are meant to be read zoomed in.

|![[appB2-evid-reports-01.jpg]]|
|---|
|_Figure X — Original evidence corpus, reports (1 of 6): MEMO to E1._|

|![[appB2-evid-reports-02.jpg]]|
|---|
|_Figure X — Original evidence corpus, reports (2 of 6): E2 to E9._|

|![[appB2-evid-reports-03.jpg]]|
|---|
|_Figure X — Original evidence corpus, reports (3 of 6): E9 to E15._|

|![[appB2-evid-reports-04.jpg]]|
|---|
|_Figure X — Original evidence corpus, reports (4 of 6): E15 to E22._|

|![[appB2-evid-reports-05.jpg]]|
|---|
|_Figure X — Original evidence corpus, reports (5 of 6): E22 to N1._|

|![[appB2-evid-reports-06.jpg]]|
|---|
|_Figure X — Original evidence corpus, reports (6 of 6): N1 to the revised E17._|

|![[appB2-evid-cards.jpg]]|
|---|
|_Figure X — The evidence cards used on the two-slot board._|

The images below were printed as photographs, portraits, physical items, and tapes. Thorne's note (TN) and Kae's confession tape (CONF_TAPE) are not included; their current versions appear in Section 5.2.2. H.2 gives the origin of each image.

|![[appB2-evid-items.png]]|
|---|
|_Figure X — Original evidence corpus, non-report items: portraits (PK, PE, PA), photographs (E4-C, E10, E10-B, labeled GC-AL-01, E18, E21), physical items (E1, E2, E3, E13, E15, E17, AI, AV), and department tapes (EC, MU, FL, CSU)._|

### B.3 Current Evidence Index

The build contains 61 evidence items. Titles are those shown in the game. Terminal requests pair an item with a department tape, as in B.1; Miller requests are made by showing him the items listed. Delays are in in-game hours, and only Miller's requests have them.

| ID        | Title                                            | Type          | How obtained                                      | Request pairing                                                             |
| --------- | ------------------------------------------------ | ------------- | ------------------------------------------------- | --------------------------------------------------------------------------- |
| MEMO      | Official Police Memo                             | Report        | Start of the game                                 | —                                                                           |
| IR        | Incident Report                                  | Report        | Start of the game                                 | —                                                                           |
| ARE       | Arrest Report — Elara Vance                      | Report        | Start of the game                                 | —                                                                           |
| ARK       | Arrest Report — Kae Ward                         | Report        | Start of the game                                 | —                                                                           |
| E1        | 9mm Taurus Revolver                              | Physical item | Pickup, Evidence Room: physical evidence box      | —                                                                           |
| E1R       | Firearm Evidence Record                          | Report        | Thorne's archive (Locked Room); Terminal          | E1 + EC; E1 + FL                                                            |
| E2        | Fired Projectile                                 | Physical item | Pickup, Evidence Room: physical evidence box      | —                                                                           |
| E2R       | Ballistics Examination Report - LAB-07-42-189-E2 | Report        | Thorne's archive (Locked Room); Terminal          | E2 + FL                                                                     |
| E3        | Black Hoodie                                     | Physical item | Pickup, Evidence Room: physical evidence box      | —                                                                           |
| E3R       | Clothing Evidence Record                         | Report        | Thorne's archive (Locked Room); Terminal          | E3 + EC; E3 + FL                                                            |
| E4-C      | Medical Record — Certified Copy (E4-C)           | Report        | Thorne's archive (Locked Room); Terminal          | E4R + MU                                                                    |
| E4-TRACE  | Foot Trace Analysis (TR-189-04)                  | Report        | Miller request                                    | E4R or E4-C [Delay 8 h]                                                     |
| E4R       | Elara Medical Record                             | Report        | Thorne's archive (Locked Room); Terminal          | ARE + MU; PE + MU                                                           |
| E5R       | Elara Toxicology Report - LAB-07-42-189-TOX1     | Report        | Thorne's archive (Locked Room); Terminal          | ARE + CSU; PE + CSU; ARE + FL; PE + FL                                      |
| E6R       | Kae Toxicology Report - LAB-07-42-189-TOX2       | Report        | Thorne's archive (Locked Room); Terminal          | ARK + CSU; PK + CSU; ARK + FL; PK + FL                                      |
| E7R       | Forensic Correlation Summary - LAB-07-42-189-E7  | Report        | Miller request                                    | E16R + (E5R or E6R); E5R + E6R [Delay 4 h]                                  |
| E8A       | Meredith Gable 911 Call                          | Report        | Thorne's archive (Locked Room); Terminal          | E8R + EC                                                                    |
| E8R       | Meredith Gable Witness Statement                 | Report        | Start of the game; Thorne's archive (Locked Room) | —                                                                           |
| E9R       | Prior Incident Report — Penhaligon               | Report        | Thorne's archive (Locked Room); Terminal          | E22R + EC                                                                   |
| E10       | Surveillance Reconnaissance Report               | Photograph    | Start of the game; Thorne's archive (Locked Room) | —                                                                           |
| E10-B     | Surveillance Clip GC-AL-01                       | Photograph    | Thorne's archive (Locked Room); Terminal          | E10R + EC                                                                   |
| E10R      | Surveillance Reconnaissance - LAB-07-42-189-E10  | Report        | Thorne's archive (Locked Room); Terminal          | E10 + EC                                                                    |
| E11R      | Kaelen Ward Criminal History                     | Report        | Thorne's archive (Locked Room); Terminal          | ARK + EC                                                                    |
| E12R      | Kaelen Ward Medical Intake                       | Report        | Thorne's archive (Locked Room); Terminal          | ARK + MU; PK + MU                                                           |
| E13       | Elara Prescription — Luminaquel                  | Physical item | Pickup, Evidence Room: physical evidence box      | —                                                                           |
| E13R      | Luminaquel — CSU Lab Analysis                    | Report        | Thorne's archive (Locked Room); Terminal          | E13 + CSU                                                                   |
| E14R      | Anonymous Tip — Alley Activity                   | Report        | Miller's anonymous-tip sequence (note c)          | E10, E21, or E8R (shown to Miller)                                          |
| E15       | Somnoryl-μ Vials                                 | Physical item | Pickup, Evidence Room: physical evidence box      | —                                                                           |
| E15R      | Vials — CSU Lab Analysis                         | Report        | Thorne's archive (Locked Room); Terminal          | E15 + CSU                                                                   |
| E16R      | Autopsy Report — ME-189-01                       | Report        | Thorne's archive (Locked Room); Terminal          | PA + MU                                                                     |
| E17       | Victim Wallet                                    | Physical item | Pickup, Evidence Room: physical evidence box      | —                                                                           |
| E17R      | Victim Wallet — Custody Chain Record             | Report        | Thorne's archive (Locked Room); Terminal          | E17 + EC                                                                    |
| E18       | Crime Scene Photo                                | Photograph    | Start of the game                                 | —                                                                           |
| E18R      | Crime Scene Photo — Custody Chain Record         | Report        | Thorne's archive (Locked Room); Terminal          | E18 + EC                                                                    |
| E19R      | Kaelen Ward Initial Statement                    | Report        | Thorne's archive (Locked Room); Terminal          | PK + EC                                                                     |
| E20R      | Arthur Toxicology Report                         | Report        | Miller request                                    | E16R [Delay 4 h]                                                            |
| E21       | Footwear Impressions                             | Photograph    | Start of the game                                 | —                                                                           |
| E21R      | Footwear Impression Lab Report                   | Report        | Thorne's archive (Locked Room); Terminal          | E21 + FL                                                                    |
| E22R      | Victim Background — Penhaligon                   | Report        | Thorne's archive (Locked Room); Terminal          | PA + EC                                                                     |
| E23R      | Elara Employment Verification                    | Report        | Thorne's archive (Locked Room); Terminal          | ARE + EC; PE + EC                                                           |
| AI        | Julian's Auto Injector                           | Physical item | Start of the game                                 | —                                                                           |
| AV        | Julian's Adrenaline Vial                         | Physical item | Start of the game                                 | —                                                                           |
| CASE-19   | Case Folder n: 456-19-872                        | Report        | Pickup, Locked Room: storage box                  | —                                                                           |
| CASE-19-2 | Case Folder n: 456-19-872                        | Report        | Pickup, Locked Room: documents folder             | —                                                                           |
| CONF_TAPE | Confession Tape                                  | Tape          | Kae's confession sequence (note b)                | —                                                                           |
| CSU       | Controlled Substances Unit Tape                  | Tape          | Pickup, Evidence Room: tape container             | —                                                                           |
| EC        | Evidence and Custody Tape                        | Tape          | Pickup, Evidence Room: tape container             | —                                                                           |
| F1        | Wharf Street Robbery Pattern                     | Report        | Miller request                                    | E9R + (MAP, E11R, E22R, E17R); or L1 [ Delay 6 h (first pairing); 3 h (L1)] |
| FL        | Forensics Laboratory Tape                        | Tape          | Pickup, Evidence Room: tape container             | —                                                                           |
| KEYS      | KEYS                                             | Physical item | Miller request (note a)                           | LDN                                                                         |
| L1        | Marco Rico Custodial Statement                   | Report        | Miller request                                    | CONF_TAPE [Delay 4 h]                                                       |
| LDN       | Locked Room Note                                 | Report        | Locked Room door: "Write Note to Captain"         | —                                                                           |
| MAP       | Crime Scene Satelite Map                         | Photograph    | Thorne's archive (Locked Room); Miller request    | E18R or E18 [Delay 2 h]                                                     |
| MU        | Medical Unit Tape                                | Tape          | Pickup, Evidence Room: tape container             | —                                                                           |
| N1        | NIN Clinical Memorandum — Somnoryl-μ             | Report        | Miller request                                    | X2 [Delay 4 h]                                                              |
| PA        | Portrait — Arthur Penhaligon                     | Photograph    | Start of the game                                 | —                                                                           |
| PE        | Portrait — Elara Vance                           | Photograph    | Start of the game                                 | —                                                                           |
| PK        | Portrait — Kae Ward                              | Photograph    | Start of the game                                 | —                                                                           |
| TN        | Thorne's Note                                    | Report        | Start of the game                                 | —                                                                           |
| X2        | CSU Substance Brief — Moon Drug                  | Report        | Terminal                                          | E15R + CSU                                                                  |
| X4        | CSU Substance Brief — Luminaquel                 | Report        | Terminal                                          | E13R + CSU                                                                  |

_Table X. Evidence index of Build 2.7. Semicolons separate alternative routes._

Notes: (a) Miller hands over the keys when shown LDN, once the player has established at least one of five findings about the suspects. (b) Kae's confession plays once he has been pressured and the player's argument strength reaches 27; the tape is added when it ends. (c) The first question to Miller about E10, E21, or E8R starts the scene in which the anonymous tip arrives.

### B.4 Current Evidence Corpus

The reports and cards as they appear in Build 2.7. The photographs, physical items, wallet contents, and map are reproduced in Section 5.2 and are not repeated here. All images are placeholders (Section 8.6), and H.2 gives their origin.

|![[appB4-evid-reports-01.jpg]]|
|---|
|_Figure X — Current evidence corpus, reports (1 of 6): MEMO to ARK._|

|![[appB4-evid-reports-02.jpg]]|
|---|
|_Figure X — Current evidence corpus, reports (2 of 6): E1R to E6R._|

|![[appB4-evid-reports-03.jpg]]|
|---|
|_Figure X — Current evidence corpus, reports (3 of 6): E6R to E11R._|

|![[appB4-evid-reports-04.jpg]]|
|---|
|_Figure X — Current evidence corpus, reports (4 of 6): E11R to E17R._|

|![[appB4-evid-reports-05.jpg]]|
|---|
|_Figure X — Current evidence corpus, reports (5 of 6): E18R to E23R._|

|![[appB4-evid-reports-06.jpg]]|
|---|
|_Figure X — Current evidence corpus, reports (6 of 6): F1 to X4._|

|![[appB4-evid-mirror-lake-02.jpg]]|
|---|
|_Figure X — Current evidence corpus, the Mirror Lake case folder (2 of 2): travel verification and welfare check, supplemental memorandum, and closure notice._|

---

## Appendix C: Design Rehearsal Materials

### C.1 Tutorial Sheet

|![[appC1-rehearsal-tutorial-sheet.png]]|
|---|
|_Figure X — The tutorial sheet given to participants._|

### C.2 Evaluation Questionnaire

The questionnaire was answered online after the session. Questions are numbered as in the form and reproduced with their original wording. It differs from the playtest questionnaire (G.2), which was revised for the digital prototype and uses 7-point scales.

**Section 1: About You**

|No.|Question|Response format|
|---|---|---|
|1|What is your age?|Under 18; 18–24; 25–34; 35–44; 45–54; 55–64; 65 or older|
|2|How often do you engage with detective or investigation content — in any medium (books, films, series, podcasts, games, tabletop RPGs)?|Never; Occasionally; Regularly; It's something I actively seek out|
|3|Have you played any detective or mystery games before? (e.g., L.A. Noire, Ace Attorney, Disco Elysium, Obra Dinn, Her Story)|Never; Occasionally; Frequently; Very frequently|
|4|If yes, which ones?|Open|
|5|Are you familiar with ambiguous or open-ended narratives (e.g., non-linear storytelling, unreliable narrators)?|Not at all; Slightly; Moderately; Very familiar|

**Section 2: Understanding the System**

|No.|Question|Response format|
|---|---|---|
|6|Before your first interaction with a character or the computer, did you understand what the two slots were for?|1–5 (Not at all – Completely)|
|7|When you presented two pieces of evidence together, did you understand what made them a valid or invalid combination?|1–5 (Never – Always)|
|8|When the system rejected your evidence combination or broke your logic chain, did you understand why it happened?|1–5 (Never – Always)|
|9|Did the distinction between Inquiry and Confrontation feel clear and meaningful?|1–5 (Not at all – Very clearly)|
|10|Was there any moment where you felt the system was unfair or random rather than logical?|Yes; No|
|11|If yes, describe what happened.|Open|

**Section 3: Your Investigation**

|No.|Question|Response format|
|---|---|---|
|12|Who did you ultimately accuse?|Open|
|13|In your own words, what was the main reason you chose that accusation? What evidence convinced you?|Open|
|14|Did your theory about who was guilty change at any point during the investigation?|Yes; No|
|15|If yes, what caused you to change your mind?|Open|
|16|Were there pieces of evidence you found but didn't know how to use or connect to anything?|Yes; No|
|17|If yes, which ones?|Open|
|18|Did you feel like you were gathering evidence to confirm a theory you already had, or did the evidence lead you toward a theory you hadn't considered?|Confirming a theory I already had; The evidence surprised me and changed my direction; Both at different times; I never formed a clear theory|

**Section 4: Agency and Satisfaction**

|No.|Question|Response format|
|---|---|---|
|19|I felt like I was solving the case through my own reasoning, not just following what the game told me to do.|1–5 (Strongly disagree – Strongly agree)|
|20|When I confronted a character and got a result, it felt like a consequence of my reasoning, not luck or chance.|1–5 (Strongly disagree – Strongly agree)|
|21|The characters (Suspects, Captain) felt like real obstacles I had to think around.|1–5 (Strongly disagree – Strongly agree)|
|22|Even though the mystery doesn't have one single correct answer, my conclusion felt satisfying and justified.|1–5 (Strongly disagree – Strongly agree)|
|23|At any point did you feel stuck with no idea what to do next?|Yes; No|
|24|If yes, what caused that feeling — was it the evidence, the rules, or the characters?|Open|

**Section 5: Logic Chain and Confrontation**

|No.|Question|Response format|
|---|---|---|
|25|Did building a sequence of Inquiries before a Confrontation feel like a meaningful strategic choice?|1–5 (Not at all – Completely)|
|26|When a Confrontation succeeded after a good Inquiry chain, did it feel earned?|1–5 (Not at all – Completely)|
|27|Where you able to catch a character in a lie and use evidence against it?|Yes; No|
|28|If yes, could you try and remember what was the situation? How did it feel?|Open|
|29|What was the single most satisfying moment of your investigation?|Open|
|30|What was the single most frustrating or confusing moment?|Open|

**Section 6: Overall Experience and Final Reflections**

|No.|Question|Response format|
|---|---|---|
|31|When handling multiple pieces of evidence, it felt...|1–5 (Overwhelming – Manageable)|
|32|Understanding how the evidence system worked felt...|1–5 (Confusing – Clear)|
|33|The overall experience of investigating felt...|1–5 (Frustrating – Satisfying)|
|34|My role during the investigation felt...|1–5 (Passive – Active)|
|35|The narrative world of the case felt...|1–5 (Detached – Immersive)|
|36|The time pressure of the investigation felt...|1–5 (I felt I had unlimited time to investigate freely – I felt a constant urgency to act before it was too late)|
|37|"During the investigation..."|1–5 (My mind wandered frequently – I was completely absorbed)|
|38|Would you play it again? Try a different approach, investigate evidences further, explore a different conclusion?|Yes; No; Maybe|
|39|Is there anything about the evidence system, the characters, the rules or the experience that you would change? Or any additional note?|Open|

_Table X. The design rehearsal questionnaire._

---
## Appendix D: Evidence Corpus Revisions

This appendix records how the corpus changed between the versions reproduced in B.2 and B.4. D.1 lists the errors found during the rehearsals, D.2 the changes to existing documents, and D.3 the documents added.

### D.1 Errors Found During the Rehearsals

|Session|What was found|Effect in play|Correction|
|---|---|---|---|
|S04|The wallet record (E17) listed a Greenway Market employee ID among Arthur's belongings. Read beside his background profile (E22), it implied that he worked with Elara|An unintended theory in which Elara chose Arthur as a target and Kae acted on it|E17 reissued: the card became an unnamed employee ID, and a department-store card was removed|
|S09|The period in which Elara had not been taking her medication (E13) was unclear|Uncertainty about whether withdrawal could explain her state|E13 reissued with both the original prescription date (15 March 2009) and the refill date; the wording was clarified again for the digital prototype|
|S03|The background profile (E22) gave Arthur a Monday-to-Friday night shift, although he was killed on a Saturday evening on his way home from work|Doubt about why Arthur was in the alley|Schedule changed to Monday to Saturday, 14:00 to 22:00, in the full revision|
|S12|The firearm record (E1) gave a serial number and a legal purchase by Kae, who is a felon|Participants asked to trace the weapon|Serial number ground off and purchase record removed in the full revision|
|S12|Somnoryl-μ was described as a strong opioid with severe withdrawal|Participants left the suspects waiting, expecting withdrawal to make them desperate|Effects and withdrawal made milder in the full revision (N1, X2, E15R)|
|Not recorded|Kae's medical notes on injection marks clashed with signs of active drug use|Confusion about whether he had taken the drug that night|A note in E15R now accounts for the missing syringes|

_Table X. Errors in the materials found during the design rehearsals._

Some errors were made by the facilitator rather than contained in the documents: Thorne's note arrived late in S04, printed pages were skipped in S01, and in S08 the surveillance image (E10) was handed out instead of the crime-scene report (E18R).

### D.2 Full Revision Before the Digital Prototype

|Document|Rehearsal version (B.2)|Current version (B.4)|
|---|---|---|
|All reports|Several issuing divisions (Crime Scene Unit, Technical Services, Victim Services, and others); acknowledged by Detective Thorne|Issued by the precinct or by the departments that match the tapes; Thorne's acknowledgments removed|
|MEMO|Two pages, signed by Captain Miller Vance. Says that the witness saw a barefoot individual in a soaking hoodie, and that the revolver was registered to Kae|Six pages, signed by Captain Miller Turner. Reports Thorne's resignation, omits both details, and adds the rules of play as Addendum A|
|ARE|Elara's father is deceased|Her father is listed without that note|
|ARK|Revolver registered to Kae; boots size EU 42|Registration removed; boots size EU 45, consistent with E21R|
|E1R|Serial number T918543; bought legally by Kae in September 2012|Serial number ground off and unrecoverable; purchase record removed|
|E3R, E13R, E15R|Items recovered from the scene|Items recovered during the search of the apartment|
|E4-TRACE|Analyzed on 14 October|Analyzed on 26 October, the day Stoker takes over|
|E7R|Memorandum of 14 October addressed to Thorne|Laboratory report of 26 October addressed to Stoker|
|E8R|The witness offers a teacup for fingerprinting|Teacup removed; she walks slowly, with a cane|
|E9R|Attacker in a dark, puffy jacket|Attacker in a dark jacket|
|E10R|Movement recorded at 22:21|Movement recorded at 22:19|
|E10, E10-B (stills)|E10 is stamped 22:21:05, 10/22/2013, ten days after the crime; E10-B is labeled GC-AL-01 and has no time stamp|Both stamped 12/10/2013 (12 October), at 22:19:05 (E10) and 22:21:05 (E10-B), and labeled GC-AL-02|
|E11R|Kae born in 1995; Somnoryl-μ listed as Schedule II|Kae born in 1985; Schedule I, as in the other reports|
|E13R|Sudden interruption can cause vivid hallucinations|Hallucinations replaced by insomnia, nausea, and flu-like symptoms|
|E14R|Includes a note that the tip conflicts with the only eyewitness|Note removed, so that the player finds the conflict|
|E15R|No mention of syringes or withdrawal|Puncture marks indicate syringes that were disposed of; withdrawal is not physical|
|E16R|Describes a defect in the front of the shirt; spouse identified the body in person|Defect removed; identification by license and photograph|
|E17R|Greenway Market employee ID and three bank or store cards|Unnamed employee ID and two cards|
|E19R|Closes with a note that Kae's claim about Elara's shift is false|Note removed, so that the player finds the contradiction with E23R|
|E21R|Rain had stopped about 45 minutes before the casts were made|Rain had stopped 15 to 20 minutes before|
|E22R|Monday to Friday, night shift; son aged 11; family notified at 04:30|Monday to Saturday, 14:00 to 22:00; son aged 7; family notified at 07:15, after the autopsy|
|E23R|Last shift and last payment on 11 October|Both on 10 October, matching the shift table|
|F1|No robberies from September to October|No robberies from mid-August to October, matching the August complaint (E9R)|
|L1|Filed as E24|Filed as L1|
|N1, X2|Opioid analog with marked pain relief and classical opioid withdrawal|Sub-analgesic sedative with mild withdrawal; the effects center on dreams|
|X4|Stopping suddenly can cause vivid hallucinations|Hallucinations only on rare occasions|

_Table X. Main changes between the rehearsal corpus and the corpus of Build 2.7. Changes of layout and minor wording are not listed._

### D.3 Documents Added

|When|Documents|
|---|---|
|6 to 18 February 2026, after the pilot session|Victim background profile (E22R), Elara's employment verification (E23R), crime pattern analysis (F1), Rico's statement (L1), photograph of Elara's feet (E4-C), second surveillance still (E10-B), brief on Elara's medication (X4)|
|Digital prototype|911 call transcript (E8A), Arthur's toxicology (E20R), map of the alley (MAP), keys to the Locked Room (KEYS), Locked Room note (LDN), and Thorne's archive, including the Mirror Lake folder (CASE-19)|

_Table X. Documents added to the corpus (Section 7.1.1)._

---
### F.14 Third-Party Assets and Credits

Everything in Build 2.7 that was not made by the author is credited here. H.1 and H.2 cover the material generated with AI tools.

#### Music

The recordings are used only for non-commercial, educational purposes within this thesis. The rights to the compositions, performances, and recordings remain with their holders.

| No. | Recording                                   | Artist                               |
| --- | ------------------------------------------- | ------------------------------------ |
| 1   | Weaver of Dreams                            | Freddie Hubbard                      |
| 2   | 'Round Midnight                             | Joe Henderson, Al Foster, Rufus Reid |
| 3   | Maiden Voyage                               | Herbie Hancock                       |
| 4   | Love Theme (from _Chinatown_)               | Jerry Goldsmith et al.               |
| 5   | Film Noir                                   | Paul Pritchard                       |
| 6   | Deep in a Dream                             | Sonny Clark                          |
| 7   | Something I Dreamed Last Night              | Miles Davis Quintet                  |
| 8   | Quarto de Hotel (version with added reverb) | Hareton Salvanini                    |
| 9   | Darn That Dream                             | Hank Mobley                          |
| 10  | I Had the Craziest Dream                    | Dizzy Reece                          |
| 11  | Here's That Rainy Day                       | João Gilberto & Stan Getz            |
| 12  | A Flower Is a Lovesome Thing                | Johnny Hodges                        |
| 13  | I'm a Fool to Want You                      | Donald Byrd                          |
| 14  | I Got It Bad (and That Ain't Good)          | Oscar Peterson Trio                  |
| 15  | Solitude                                    | Thelonious Monk                      |
| 16  | Indelible and Nocturnal                     | Wynton Marsalis                      |
| 17  | Here's That Rainy Day                       | Stan Getz (_Nobody Else But Me_)     |
| 18  | When I Fall in Love                         | Miles Davis Quintet                  |
| 19  | Alone Together                              | Kenny Dorham                         |
| 20  | Afterglow                                   | Bob Sneider & Joe Locke              |
| 21  | Summer Night                                | Miles Davis                          |
| 22  | Theme from _Twin Peaks: Fire Walk with Me_  | Angelo Badalamenti                   |
| 23  | Night Flower                                | Donald Byrd                          |
| 24  | Moon Dreams                                 | Miles Davis                          |
| 25  | Strange Fruit                               | Billie Holiday                       |
| 26  | Virgo                                       | Wayne Shorter                        |

_Table X. Music recordings of Build 2.7. 

#### Sound effects

The author cut, edited, and mixed the sounds of the build from the recordings below. Some were gathered during production and may not be heard in this version.

|Recording|Author|Freesound ID|License|
|---|---|---|---|
|Footsteps_Water_Light_001.wav|duckduckpony|[204014](https://freesound.org/s/204014/)|CC BY 4.0|
|Footsteps_Water_Light_002.wav|duckduckpony|[204013](https://freesound.org/s/204013/)|CC BY 4.0|
|Footsteps_Water_Light_004.wav|duckduckpony|[204017](https://freesound.org/s/204017/)|CC BY 4.0|
|Footsteps_Water_Light_005.wav|duckduckpony|[204032](https://freesound.org/s/204032/)|CC BY 4.0|
|Footsteps_Water_Light_007.wav|duckduckpony|[204034](https://freesound.org/s/204034/)|CC BY 4.0|
|Footsteps_Water_Light_008.wav|duckduckpony|[204035](https://freesound.org/s/204035/)|CC BY 4.0|
|jose garcia - foley - pen click.wav|IdkMrGarcia|[513468](https://freesound.org/s/513468/)|CC BY 4.0|
|Melodrone multisample 17 - The Void - G#4.flac|Jovica|[51591](https://freesound.org/s/51591/)|CC BY 4.0|
|old_pc_turn_on_boot_turn_off.wav|magedu|[262223](https://freesound.org/s/262223/)|CC BY 4.0|
|UI_9 RoboStalk bleep fifth(Sytrus,rsmpl).wav|newlocknew|[517429](https://freesound.org/s/517429/)|CC BY 4.0|
|3D-Sound: It's raining heavily in the early morning, with thunderstorms. View from the window|Pasha_Shishkov|[862087](https://freesound.org/s/862087/)|CC BY 4.0|
|Black Hole|sonically_sound|[612898](https://freesound.org/s/612898/)|CC BY 4.0|
|Computer Running Ambient (36 Scnds).wav|spoonsandlessspoons|[361330](https://freesound.org/s/361330/)|CC BY 4.0|
|Throwing Cards|diammati|[534985](https://freesound.org/s/534985/)|CC BY 3.0|
|storm_3am_01.wav|matucha|[192139](https://freesound.org/s/192139/)|CC BY-NC 4.0|
|Cry.wav|CheneWessels_170017|[407587](https://freesound.org/s/407587/)|CC BY-NC 3.0|
|Western Shot Modern 2.wav|Rock Savage|[58904](https://freesound.org/s/58904/)|Sampling+ 1.0|
|paper sounds.mp3|acheaa_|[445214](https://freesound.org/s/445214/)|CC0 1.0|
|Office Desk Movements, Paper Rustling, Object Touching, and Packing Up a Zippered Bag|ahriik|[631823](https://freesound.org/s/631823/)|CC0 1.0|
|Office ambience.wav|Chelly01|[541117](https://freesound.org/s/541117/)|CC0 1.0|
|Vintage Hard Drive Read and Idle|Crinkem|[493891](https://freesound.org/s/493891/)|CC0 1.0|
|Void of a Black Hole (fictional)|ericnorcross81|[568574](https://freesound.org/s/568574/)|CC0 1.0|
|rain and wind in the city atmo|Garuda1982|[627272](https://freesound.org/s/627272/)|CC0 1.0|
|dark_ambient-010.wav|ilmari_freesound|[716563](https://freesound.org/s/716563/)|CC0 1.0|
|Office_Ambience_Interior_quiet|joseegn|[752611](https://freesound.org/s/752611/)|CC0 1.0|
|Book - Handling and flipping through pages.wav|khenshom|[481077](https://freesound.org/s/481077/)|CC0 1.0|
|heartbeat-80bpm-limited.wav|loudernoises|[332819](https://freesound.org/s/332819/)|CC0 1.0|
|Rain(light inside).WAV|o_ciz|[475472](https://freesound.org/s/475472/)|CC0 1.0|
|Revolver calibre 38 - vários disparos_02|reishugo|[346906](https://freesound.org/s/346906/)|CC0 1.0|
|writing_pencil_2.aif|rui_aires|[365891](https://freesound.org/s/365891/)|CC0 1.0|
|22lr revolver handling clicking foley|serøutōnin--deprivəd|[677159](https://freesound.org/s/677159/)|CC0 1.0|
|Data Reveal Sound|Sky_Motion|[511418](https://freesound.org/s/511418/)|CC0 1.0|
|Typing (old Lenovo laptop)|sonically_sound|[625278](https://freesound.org/s/625278/)|CC0 1.0|
|Room with Buzz Incandescent light bulb|ST303|[201788](https://freesound.org/s/201788/)|CC0 1.0|
|drawing on paper with pencil, paper moving, dropping pencil.wav|Yuval|[185601](https://freesound.org/s/185601/)|CC0 1.0|

_Table X. Source recordings from Freesound (freesound.org)._

|Source|Recordings|
|---|---|
|Pixabay (Pixabay Content License)|Handling C Cassette (freesound_community); Tape Player Sounds (freesound_community); Take It (freesound_community); Key Get (freesound_community); Toilet Flush Mono (freesound_community); Rattling Locked Door (freesound_community); Footsteps on Concrete (freesound_community); Concrete Footsteps 2 (freesound_community); VCR Tape Eject 01a (edr); Paper Collect 3 (floraphonic); Key Lock Sound (hasin2004); Door Open (universfield); Open Door SFX (dragon-studio); Close Door (dragon-studio); Opening Door (dragon-studio)|
|Mixkit (Mixkit License)|Light Rain Loop; Rain and Thunder Storm; Old Typewriter Typing|

_Table X. Source recordings from Pixabay, with the uploader in parentheses, and from Mixkit._

#### Models, images, packages, and software

|Item|Source|
|---|---|
|Cardboard box, cassette recorder, cassette tape, chair, coffee cup, document folder, file cabinet, cell wall, keyboard, paper stack, printer, television, two tables, and toilet|BlenderKit (blenderkit.com); optimized and converted in Blender by the author|
|All other objects and rooms|Built in Unity by the author|
|Character models|Generated with Claude Fable 5.2 (Anthropic) from the author's concept art (H.1)|
|Character rigs and animations|Mixamo (Adobe)|
|Luminaquel vial (E13)|Adapted by the author from the item illustration "Speed Saint-Batiste 'PREPTIDE!'" in _Disco Elysium_ (ZA/UM, 2019; art direction by Aleksander Rostov). Placeholder; all rights remain with the copyright holder|
|Narration of the introductory video|Synthetic voice, ElevenLabs (H.1)|
|Unity packages|Linework Lite 1.1.0 (Alexander Ameye); Build Zipper 2.00 (u-plus-one)|
|Typeface|Anonymous Pro (Mark Simonson)|
|Software|Unity 6 (6000.3.10f1), Blender, Figma, Adobe Photoshop, Adobe Audition, Adobe Premiere Pro|

_Table X. Other third-party assets and tools._

### G.2 Playtest Questionnaire

The questionnaire was answered online after the session (Section 9.1.4). Its introduction told respondents that the game was being evaluated, not them; that answers were linked to a participant code rather than a name; and that they could withdraw their data at any time. Questions keep their original wording. "Lens" refers to the lenses defined in Section 9.1.6, and "Reported in" to the main sections that use each item.

**Part A: About you**

| Item | Question                                                                                                                                                     | Response format                                                    |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| F-Q1 | Participant code                                                                                                                                             | Open                                                               |
| F-Q2 | What is your age?                                                                                                                                            | Seven age ranges                                                   |
| F-Q3 | How often do you engage with detective or investigation content — in any medium (books, films, series, podcasts, games, tabletop RPGs)?                      | Never; Occasionally; Regularly; It's something I actively seek out |
| F-Q4 | Have you played any detective or mystery games before? (e.g., L.A. Noire, Ace Attorney, Disco Elysium, Life is Strange, Heavy Rain, Return of the Obra Dinn) | Yes; No                                                            |
| F-Q5 | If yes, which ones?                                                                                                                                          | Open                                                               |
| F-Q6 | How familiar are you with playing videogames using a keyboard and mouse?                                                                                     | Not at all; Slightly; Moderately; Very familiar                    |

**Part B: In your own words**

| Item  | Question                                                                                                                                                                                                                                                                                        | Response format                               |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| F-Q7  | What do you currently think happened in the case, and what most influenced that interpretation?                                                                                                                                                                                                 | Open                                          |
| F-Q8  | Did your explanation of the case change while playing? If so, describe one moment that changed it and what led you to reconsider. If your explanation did not change, briefly explain why.                                                                                                      | Open                                          |
| F-Q9  | Was there an investigative question, action, or evidence connection you wanted to pursue but could not? Describe one example, including what you hoped would happen. If none, write "None."                                                                                                     | Open                                          |
| F-Q10 | What part of using the game, if any, required unnecessary effort or caused confusion or frustration? Describe one example.                                                                                                                                                                      | Open                                          |
| F-Q11 | During the investigation, you had the option to inject Stoker with the Moon drug to experience a playable dream sequence. If you did this, what did that sequence add to your understanding of the investigation or its characters? You can also describe anything it left you wondering about. | Open ("Not experienced" if it was not played) |

**Part C: Your investigation**

| Item  | Question                                                                                                             | Response format          |
| ----- | -------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| F-Q12 | The conclusion I reached came from my own reasoning rather than from the game guiding me.                            | 7-point agreement scale* |
| F-Q13 | I felt I was searching for the combination the game expected rather than testing my own explanation. (Negative item) | 7-point agreement scale* |
| F-Q14 | I could recognize how my investigative decisions contributed to the outcome.                                         | 7-point agreement scale* |
| F-Q15 | I was satisfied with the conclusion I reached.                                                                       | 7-point agreement scale* |
| F-Q16 | Getting a character to cooperate felt like an achievement.                                                           | 7-point agreement scale* |
| F-Q17 | When a character stopped cooperating, it felt like a fair consequence of my approach.                                | 7-point agreement scale* |
| F-Q18 | I felt responsible for deciding what the evidence meant.                                                             | 7-point agreement scale* |
| F-Q19 | The limited time made my decisions about what to investigate feel consequential.                                     | 7-point agreement scale* |
| F-Q20 | My choices of what to investigate reflected my own way of thinking.                                                  | 7-point agreement scale* |
| F-Q21 | The visual and sound style suited the story being told.                                                              | 7-point agreement scale* |

Scale* 1) Strongly disagree; 2) Disagree; 3) Slightly disagree; 4) Neither agree nor disagree; 5) Slightly agree; 6) Agree; 7) Strongly agree; 8) Not applicable / Not enough experience to judge; 


**Part D: How the session felt**

| Item  | Question                                                   | Response format                                               |
| ----- | ---------------------------------------------------------- | ------------------------------------------------------------- |
| F-Q22 | Talking to both suspects left me feeling...                | 1–7 (Indifferent – Empathetic)                                |
| F-Q23 | Learning to operate the game interface felt...             | 1–7 (Difficult to learn – Easy to learn)                      |
| F-Q24 | The overall experience of investigating felt...            | 1–7 (Frustrating – Satisfying)                                |
| F-Q25 | Understanding how the evidence slots system worked felt... | 1–7 (Confusing – Clear)                                       |
| F-Q26 | When handling multiple pieces of evidence, it felt...      | 1–7 (Overwhelming – Manageable)                               |
| F-Q27 | During the investigation...                                | 1–7 (My mind wandered frequently – I was completely absorbed) |

**Part E: Final thoughts**

| Item  | Question                                                                                                                   | Response format |
| ----- | -------------------------------------------------------------------------------------------------------------------------- | --------------- |
| F-Q28 | Would you play it again, to try a different approach, investigate the evidence further, or explore a different conclusion? | Yes; No; Maybe  |
| F-Q29 | Is there anything else about your experience that you would like to share?                                                 | Open (optional) |

_Table X. The playtest questionnaire.


---

### G.8 Facilitator Interventions by Session

_Interventions tagged in the observation notes, by the four types defined in Section 9.1.5. Not counted here: first-phase redirections of attention to a signifier already on screen, and explanations of English terms (WORD): "canvass", "decedent", "brandishing" and "née" in PT-02; "metabolite" in PT-04 and PT-05; "supine", "PC" (penal code) and "contusion" in PT-05._

| Session | Operational                                                                                                                        | Onboarding                                                                                                                                           | Content gap                                                                                                 | Translation                                                                                                       |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| PT-01   | —                                                                                                                                  | How to call a suspect (read the Interrogation Room door again); that the accusation needed the August complaint (E9R); how the accusation steps work | After the confession: the chain did not yet cover his challenge, and Kae would refuse to say more           | A pair the build accepted for his post-confession intention                                                       |
| PT-02   | Elara's patience restored at the start of the third sitting                                                                        | Scroll down to find the confrontation option                                                                                                         | The photographs are generated and should not be read for timeline detail; the timeline itself is consistent | E4R in place of the portrait (PE) with E4-TRACE at accusation step 1                                              |
| PT-03   | —                                                                                                                                  | —                                                                                                                                                    | —                                                                                                           | E4R in place of E4-C at accusation step 1                                                                         |
| PT-04   | Explained why options did not appear (panel not refreshing)                                                                        | Use of the quick menu; how to call a suspect                                                                                                         | After the confession: the chain did not yet cover their challenge, and Kae would refuse to say more         | E1R + E2R in place of the confession tape alone at accusation step 1, whose option failed to appear (a bug)       |
| PT-05   | —                                                                                                                                  | Check the table for physical evidence; talk to Buckley                                                                                               | After the confession: the chain did not yet cover his challenge                                             | —                                                                                                                 |
| PT-06   | Reload after Locked Room death; location of the tapes (their outline did not highlight)                                            | Clearing both slots changes the line of questioning; offer of the paper files (declined)                                                             | —                                                                                                           | —                                                                                                                 |
| PT-07   | Reload after Locked Room death, with an explanation of the injection; told to open the confrontation with Miller when he was stuck | Clearing both slots; double-click to inspect; slip markers in the expanded view                                                                      | Second page of the autopsy (E16R)                                                                           | E4R + E4-TRACE in place of E4-TRACE + E3R; CONF_TAPE + PK in place of E1R + CONF_TAPE to finish Elara's gun chain |

_Table X. Facilitator interventions by type, from the tagged observation notes._


---

## Appendix I: Future Work

This appendix lists the work planned after Build 2.7. Section 11.3 presents the priorities, and the tables below give the individual items in the same order. Each item has one of three origins:

- **Design:** part of the authored case or the original plan, not yet implemented, or a later extension of it.
- **Finding:** a change that the rehearsals or the playtests showed to be necessary.
- **Limitation:** a known limitation of the build.

### I.1 Writing and Dialogue

| No.   | Planned work                                                                                                                       | Origin     | Reason                                                                                                                                             | Section       |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| I.1.1 | Extend the logic chains and pair interactions to the lines of reasoning that recur across players                                  | Finding    | Reasonable pairs went unrecognized in every session, and new ones appeared deeper in the case                                                      | 9.6.1; G.6    |
| I.1.2 | Rewrite the weak questions and refusals so that each one shows what the argument lacks or which step comes first                   | Finding    | Players read an unclear refusal as a judgment on their theory                                                                                      | 10.1.2        |
| I.1.3 | Revise the dialogue for each character's voice, and the questions in which Stoker states a conclusion                              | Limitation | One respondent wrote that the dialogues "still feel like AI", and some questions sound too conclusive                                              | 9.6.2; 10.1.2 |
| I.1.4 | Playtest the options that were added in the second phase for players who doubt Kae's confession                                    | Finding    | Two sessions challenged it in dialogue and were refused, there was no later playtest sessions after PT-07 to validate if the additions were enough | 9.6.2; 10.1.3 |
| I.1.5 | Accept a wider range of evidence in the three steps of the accusation, and complete the motive step that needs no evidence         | Limitation | Pairs that players intended were not accepted                                                                                                      | 8.6; G.9      |
| I.1.6 | Review the requirement of four reports before an accusation                                                                        | Finding    | It encouraged exhaustive testing and may block reasonable cases                                                                                    | 8.2.4; 9.10   |
| I.1.7 | Add reports where players' recurring questions have no answer in the corpus, and responses to the telephone numbers in the reports | Design     | It extends the investigation beyond the current corpus                                                                                             | —             |

_Table X. Future work on writing and dialogue._

**How it would be evaluated:** by recording each player's intention beside the pair they present, and comparing how often a reasonable intention goes unrecognized. Complete coverage is not the aim (Section 10.1.2).

### I.2 Investigation Tools and Interface

| No.   | Planned work                                                                                                                                        | Origin  | Reason                                                                                                                                                | Section    |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| I.2.1 | Redesign the folders and notes so that they support reasoning and not only filing                                                                   | Finding | Folders were mostly used for sorting, and three of the six notes were empty, while two pairs reasoned on paper                                        | 9.6.2      |
| I.2.2 | Make new evidence easier to find in the inventory, and physical items easier to tell apart from photographs                                         | Finding | Locating a new report was a problem in both phases                                                                                                    | 9.6.1; G.9 |
| I.2.3 | Signal when the items in the two slots can be used outside dialogue and the terminal, and implement new affordances specific to the physical items. | Finding | Players did not carry the gesture into the world, and both deaths in the Locked Room happened there                                                   | 9.6.1      |
| I.2.4 | Replace the internal label of the slip marker with a slip label name that is more descriptive of what was established                               | Finding | Players missed or misunderstood the marker, and some reported that it was a limitation                                                                | 8.6; 9.6.3 |
| I.2.5 | Add adjustable text size and interface size.                                                                                                        | Finding | The game depends on reading, and most panels have a fixed size and players reported a lot of issues identifying and reading certain aspects of the UI | 8.6        |
| I.2.6 | Add voiced dialogue, and reports read aloud                                                                                                         | Design  | This would help player's who have a hard time just reading text without any audio feedback                                                            |            |

_Table X. Future work on the investigation tools and the interface._

**How it would be evaluated:** by observing whether players use the tools without being prompted, and whether what they record appears later in their arguments.

### I.3 The Dream and the Second Layer

| No.   | Planned work                                                                                                                  | Origin  | Reason                                                                                                                   | Section     |
| ----- | ----------------------------------------------------------------------------------------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------ | ----------- |
| I.3.1 | Make it clear that the vials and the auto-injector can be used, for example through 3D objects with interactions of their own | Finding | Five sessions heard Elara's invitation, and none entered the dream, plus bathroom door world interaction was ineffective | 9.6.2; 10.2 |
| I.3.2 | Open new, non-conclusive questions in the waking investigation after the dream                                                | Design  | No question reads what happened in the dream                                                                             | 8.5.1; 10.2 |
| I.3.3 | Let the player discuss the dream with the suspects and Captain Miller                                                         | Design  | What Stoker saw cannot be raised in dialogue                                                                             | 8.5.1       |
| I.3.4 | Develop the entity and its connection to Somnoryl-μ further                                                                   | Design  | It extends the second layer of the narrative, but only if future playtests reveal an interest in exploring it            | 5.2.9       |

_Table X. Future work on the dream and the second layer._

**How it would be evaluated:** against the four conditions proposed in Section 10.2, by observing whether players enter the dream and whether they use what they saw in a later question or in the accusation.

### I.4 Character Arcs, Patience, and Time

| No.   | Planned work                                                                                                                                                  | Origin  | Reason                                                                                   | Section      |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ---------------------------------------------------------------------------------------- | ------------ |
| I.4.1 | Implement Elara's gradual devastation, including the points at which she stops cooperating                                                                    | Design  | The endpoint of her arc has no counterpart in the build                                  | 5.4.4; 8.5.1 |
| I.4.2 | Implement Elara's cold response to Kae's conviction, Kae's reaction to the trace analysis, and the roles of Ruiz, Buckley, and Rico in the ending             | Design  | Several variants of the endings are missing                                              | 8.5.1        |
| I.4.3 | Adjust patience mechanic, to first make the character close off and not want to talk anymore, and only after further pressing trigger Miller's Angry Sequence | Finding | Reasonable arguments that the game did not recognize led to sessions ending earlier      | 9.6.1; 10.3  |
| I.4.4 | Create opportunities that open and close during the case, that lead to, or close off the access to certain reports and requests                               | Finding | Time worked closer to a countdown, and fewer hours alone would not create better moments | 10.3         |
| I.4.5 | Balance the time limit, the waiting times, and the cooldowns                                                                                                  | Finding | No main session ran out of time, and much of it was spent waiting for one report         | 9.6.1; 10.3  |

_Table X. Future work on character arcs, patience, and time._

**How it would be evaluated:** by comparing when and why players commit to an accusation, and by asking how they received the ending, which this study did not examine (Section 9.9).

### I.5 Further Playtesting

| No.   | Planned work                                                                    | Origin     | Reason                                                                        | Section     |
| ----- | ------------------------------------------------------------------------------- | ---------- | ----------------------------------------------------------------------------- | ----------- |
| I.5.1 | Test the revised build with more first-time players, all using the same version | Limitation | The study had seven main sessions, ten respondents, and different builds      | 9.8         |
| I.5.2 | Compare the two slots with a conventional dialogue menu, using the same case    | Limitation | The study had no comparison condition                                         | 3.2.1; 10.7 |
| I.5.3 | Involve a second person in the facilitation or the analysis                     | Limitation | The author designed the game, facilitated the sessions, and analyzed the data | 9.8; 10.7   |

_Table X. Future work on playtesting._

### I.6 Presentation and Technical Work

These items improve the finish and the stability of the prototype. They come last because they do not address a research question directly.

| No.   | Planned work                                                                                                                                       | Origin     | Section    |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ---------- |
| I.6.1 | Texture and light the environments, and replace the placeholder models, illustrations, and ending panels                                           | Limitation | 8.6        |
| I.6.2 | Replace the generated case photographs with images accurate enough to be read as evidence, for example from a 3D reconstruction of the crime scene | Limitation | 8.6; 9.6.3 |
| I.6.3 | Refine the character animations and connect them to narrative events                                                                               | Limitation | 8.6        |
| I.6.4 | Replace the placeholder music with original or licensed recordings                                                                                 | Limitation | 8.6        |
| I.6.5 | Make the save system reliable, and refactor and optimize the scripts                                                                               | Limitation | 8.6        |

_Table X. Future work on presentation and technical aspects._