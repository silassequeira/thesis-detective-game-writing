
Wednesday, 11-18-26

Session Start, 23h

> Note: This session was considered incomplete, and isn't fully a part of the tests since I didn't request them to fill the forms, since they didn't play enough to answer the questions. Still the observations could be useful even if incomplete.

---

> First, they decided to look into the physical starter folder, but didn't really retain any meaningful information from it, forgetting most of the information and being confused both with the timeline and the character's names

> First thing they did when the started the game, was gathering the physical evidence from the table. 

> Then pressed to read the starter folder from the folder interactable inside the table as well. 

> Now funnily, unlike the other ones that were reading the reports carefully, they instead quit reading, went back to the folder panel, and just started dragging evidence randomly to the slots 

> But they started exploring to try and understand how the folder worked, but after experimenting with it for a bit, they ignored and went back to exploring. 

> Went to the chair and opened up the Advance time panel

> Opened the terminal , dragged random evidence to the slots, and ignored after not understanding it.

> Picked up the tapes, then went to interact with the Locked Door 

> Obtained LDN, and with that note, they went to look for captain Miller in order to find the key

> Entered OR, pressed the key to read the folder 

[IDEA] Have prompt label be something like `[R] READ - {NAME OF THE FOLDER}` 

> Started talking with Miller, and made an Inquiry about the E3 evidence and about E2R

> Went in to talk with Buckley, and followed his instructions since they were lost. Went back right after to ask him again what to do. 

> The went around the precinct interacting with the doors.

> They had the tapes, and went to the computer terminal, dragged the FL tape to the slot but then ignored it without processing any evidence. 

> Then they went back again to it, clicked randomly on things, and tried to make combinations of tapes with a tape, clicked randomly on the starter folder, which led it to show the starter folder grid. 

> Finally they were able to gather the E5R report, but since they were in the Starter Folder grid, they didn't inspect any of the evidence, they weren't seeing the new report that they had gathered. 

[ISSUE] This is also a issue of mine since, if it had a button to read the evidence right away, they might've read it.

[INTERVENTION] At this point I noticed they were struggling a lot understanding the function of the Computer Terminal, so I read them the MEMO report that they didn't read. 

> Then after having some new reports they decided to questions the suspects about them without having read them in the first place with the hope that they would say something about it. 

> Went to the captain, and since they still weren't understanding how the two slots affected the options that were being show to them.

[INTERVENTION] I had to explain again. Because they basically just wanted to ask for the suspect without communicating their intentions. 

[INTERVENTION] I cleaned both slots to help them out again. 

 > They then equipped both pictures of the suspects and were able to call Elara. 
 
 > Equipped the LDN to request the key. 
 
 > Then they went to the IR, and questioned Elara using E5R and E6R. 
 
 [ISSUE] "The toxicology report shows a heavy dosage of. We've established you drug dependency how heavy impaired were you that night ? " This option appeared even tho they didn't even establish her drug dependency in the first place. 

> Confronted Elara with E5R after, this allowed them get the slip event of that chain

> Asked about Kae's Alibi, but then ignored the interrogation and went back to captain to request for the Keys

> Went back to the locked door and were confused that it didn't allow them to open it, then they equipped the Key 

[INTERVENTION] At his moment, and knowing and based on they performance and confusion so far, I decided to help them not die in the Locked Room, and told them to equip the AI and the AV evidence in the slots. 

> Similar to the previous participant, they tried to go around it. 

> After going down they managed to save the detective, and collected all of the evidence from inside the room. 

> Opening the inventory, they then saw the massive grid with evidence to read, and felt overwhelmed. 

[INTERVENTION] With that I explained the Folder mechanic myself, and with that I also took the opportunity to explain the function that certain clues where they should be considered as physical evidence instead of photos, and explained by creating a folder with those evidence. 

> Understanding they commented "Let's go and just take the drug"

> Equipped E15 + AI and started the Dream Sequence. 

> It took them a while to understand that they should get closer to the light, but eventually figured it out. 

> Since they didn't have any theory on the case, didn't quite understand what happened, the dream sequence symbolic meaning had no affect in this scenario. 

[ISSUE] When getting back from the dream, the animation of getting up is not playing 

> When Miller appeared they just showed the Auto Injector 

[ISSUE] Opening the inventory panel in this sequence reveals the free roam UI again

> Their theory for it was that both suspects were drug addicts and that Arthur had died because they were both addicts.

> So they presented AI (Julian's Auto Injector) as evidence (which missed and depleted Miller's patience), and reached the Failure state (Case dismissed; Stoker fired) later saying that it was Kae because he was drug addict.

> So with that they just triggered the ending of getting fired and didn't want to continue investigating. 

[INTERVENTION] I even tried to get them back but the save was stuck on the forced sequence. 

---

__CONCLUSION__ The Participants to around an **1 hour and 20 minutes** to finish, during that time none of them formed any theory that could be defensible in any way, since they weren't in the mood for the game. But overall their session followed a specific and interesting path, and giving an example of what would happen to a participant who just wasn't interested in solving the case and just wanted to fool around. 

---

#### Complementary Observations based on the Logs : 

Ending Path: After using the Moon drug and experiencing the dream (FLAG_MOON_USED, FLAG_DREAM_EXPERIENCED, t = 4008–4204.7), the participant triggered an angry confrontation with Miller at 12:16 AM (logged timestamp, t = 4352.3) setting the flags presented AI (Julian's Auto Injector) as evidence (which missed and decreased Miller's patience), and reached the Failure state after presenting E15R + E6R, triggering, FLAG_MILLER_PLAYER_FIRED, and FLAG_MILLER_CONFRONTATION_FAILED in the session log (t = 4206.4–4359.7; note that the final two firing flags were not persisted in the final save JSON).

---

#### Flags Set (30 Total, Including Trailing Spaces as Logged) :

MILLER_BRIEF_00_COMPLETE
MILLER_BRIEF_01_COMPLETE
FLAG_INTERNAL_CLOCK_STARTS
FLAG_MILLER_WALKED_IN
FLAG_PICKUP
FLAG_LDN_ACQUIRED
UNLOCK_E5R
UNLOCK_E6R
FLAG_E2R_ACQUIRED
UNLOCK_E16R
FLAG_E3R_ACQUIRED
FLAG_E1R_ACQUIRED
UNLOCK_E23R
UNLOCK_E11R
UNLOCK_E19R
UNLOCK_E13R
UNLOCK_E15R
FLAG_ELARA_BLACKOUT
FLAG_LDN_REQUESTED
FLAG_KEYS_ACQUIRED
FLAG_LOCKEDDOOR_OPEN
FLAG_LOCKED_ROOM_SEQUENCE_STARTED
FLAG_AV_USED
FLAG_E9R_ACQUIRED
FLAG_MOON_USED
FLAG_DREAM_EXPERIENCED
FLAG_MILLER_ANGRY_SEQUENCE
FLAG_MILLER_AT_PLAYER
FLAG_MILLER_ANGRY_CONFRONTATION_00
FLAG_MILLER_CONFRONTATION_01


---

#### List of new evidence obtained throughout the game from the log file: 

E1 (9mm Taurus Revolver)

E2 (Fired Projectile)

E3 (Black Hoodie)

E15 (Somnoryl-μ Vials)

E13 (Elara Prescription — Luminaquel)

E17 (Victim Wallet)

FL (Forensics Laboratory Tape)

MU (Medical Unit Tape)

EC (Evidence and Custody Tape)

CSU (Controlled Substances Unit Tape)

LDN (Locked Room Note)

E5R (Elara Toxicology Report - LAB-07-42-189-TOX1)

E6R (Kae Toxicology Report - LAB-07-42-189-TOX2)

E18R (Crime Scene Photo — Custody Chain Record)

E2R (Ballistics Examination Report - LAB-07-42-189-E2)

E17R (Victim Wallet — Custody Chain Record)

E16R (Autopsy Report — ME-189-01)

E3R (Clothing Evidence Record)

E21R (Footwear Impression Lab Report)

E1R (Firearm Evidence Record)

E23R (Elara Employment Verification)

E11R (Kaelen Ward Criminal History)

E19R (Kaelen Ward Initial Statement)

E13R (Luminaquel — CSU Lab Analysis)

E15R (Vials — CSU Lab Analysis)

E10R (Surveillance Reconnaissance - LAB-07-42-189-E10)

E22R (Victim Background — Penhaligon)

KEYS (KEYS)

CASE-19 (Case Folder n: 456-19-872)

E4-C (Medical Record — Certified Copy (E4-C))

E4R (Elara Medical Record)

E8A (Meredith Gable 911 Call)

E9R (Prior Incident Report — Penhaligon)

E10-B (Surveillance Clip GC-AL-01)

E12R (Kaelen Ward Medical Intake)

MAP (Crime Scene Satelite Map)