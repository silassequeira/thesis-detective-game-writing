
**Sunday**, 27-9-26

__Session start__ - 16h40

---
IMPORTANT NOTE: This session was done prior to the official tests (ex. PT-01, PT-02 etc.) Meaning that some of the issues were addressed based on the feedback that I got from these early tests to the first phase. 

> NOTE: During this session I took no observations, I so the following notes are either taken from memory or from the log. Note also that the participant had already played during the design rehearsal phase in the sessions S04 and S13.

---

> What I remember from this session, was that since the participant had already played during the design rehearsal, she wasn't really that interested in reading the reports again. 

> And also during this session, there wasn't a way of double clicking to inspect an evidence, and no click on the zoom, and this was the session when I decided to implement the double click to inspect, because during the session she was naturally trying to double click things to see what it would result in, in both the cards and in the Read Mode. 

> She already had experienced the Dream Sequence in the S04, but I remember she was really curious to see how it was adapted to the digital prototype, and it's not in the log, but she went to the bathroom and consumed the moon drug and entered the dream sequence, since the design rehearsals she was always really skeptical and was sure that Elara was the one to have killed Arthur, with the Dream layer of the narrative not really bringing any new insight into her interpretation of the narrative, but loved that she was was able to explore it. 

> She also said for the final sequence of presenting the case to Miller, that she wasn't sure how to since, she had multiple evidence in mind to explain how

[INTERVENTION] I had to intervene and help her present the case during this stage where the options were very limited. 

---

__CONCLUSION__ ET-01 Participant took 57mins to complete the game, and while I'm seeing the log unlike the other early tests, the ending wasn't forced by the Miller Angry Sequence. She went with ELARA as the murderer, with KAE obstructing the evidence. Since she had already played the game in the design rehearsal phase S13 and made this conclusion back then so she naturally for the prototype went with the similar path. 

---

#### Complementary Observations based on the Logs : 

**Quick progression:** Unlike `ET-02` and `ET-03` (which lasted ~1h 42m–2h), this was a brisk ~56-minute run that reached the ending sequence with Miller's outcome arrival (`FLAG_MILLER_OUTCOME_ARRIVED` at `t = 3324.4`).

Custom folder usage: At t = 2067.3 (gameHoursLeft: 19.51), the participant created FOLDER_6E789C78 ("NEW FOLDER") and added 6 items to it over the next ~1.5 minutes: E3R, ARE, E4R, E13R, E15R, and PE—clustering Elara-related evidence and medical/lab reports.

Focus on Elara & Miller: The log shows inquiries/confrontations with MILLER and ELARA, with no logged conversations with KAE.

Patience events:
ELARA had one patience depletion (patience_low / patience_depleted at 0.00) during a 5:26 PM Confrontation (t = 1387.6, slotA: "E15", slotB: ""), where exchange 3 (wasInRange: false). 

MILLER dipped from 1.00 to 0.50 patience during the 5:50 PM Confrontation (t = 2936.5), where exchange 2 (E4R + E15R) was wasInRange: false ("You're wasting my time detective...") before exchange 3 (E8R + E4-TRACE) triggered SLIP_STEP1_VERDICT_ELARA_SHOOTER.

Verdict & ending reached: In the 5:50 PM and 5:55 PM confrontations with Miller, the participant stepped through SLIP_STEP1_VERDICT_ELARA_SHOOTER (E8R + E4-TRACE), SLIP_STEP2_VERDICT_ELARA_MOTIVE (E5R + E15R, Moon Drug unconscious state), and SLIP_STEP3_VERDICT_KAE_AT_SCENE (E1R, gun hidden under floorboard / lying about staying in), setting FLAG_ELARA_SHOOTER, FLAG_ELARA_MOTIVE, FLAG_ENDING_ELARA_MURDER_KAE_ACCOMPLICE, FLAG_ENDING_SEQUENCE_STARTED, FLAG_OUTCOME_READY, and FLAG_MILLER_OUTCOME_ARRIVED.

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

E1R (Firearm Evidence Record)

E3R (Clothing Evidence Record)

E13R (Luminaquel — CSU Lab Analysis)

E8A (Meredith Gable 911 Call)

E15R (Vials — CSU Lab Analysis)

E21R (Footwear Impression Lab Report)

E4R (Elara Medical Record)

E4-TRACE (Foot Trace Analysis (TR-189-04))

E4-C (Medical Record — Certified Copy (E4-C))

E2R (Ballistics Examination Report - LAB-07-42-189-E2)

E5R (Elara Toxicology Report - LAB-07-42-189-TOX1)

---

#### Flags Set (29 Total, Including Trailing Spaces as Logged) :

MILLER_BRIEF_00_COMPLETE

MILLER_BRIEF_01_COMPLETE

FLAG_INTERNAL_CLOCK_STARTS

MILLER_WALKED_IN

FLAG_LDN_ACQUIRED

FLAG_E1R_ACQUIRED

FLAG_E3R_ACQUIRED

UNLOCK_E13R

FLAG_ELARA_IN_IR

FLAG_SUSPECT_IN_IR

FLAG_ELARA_NOT_USING_MEDICATION

UNLOCK_E15R

UNLOCK_E4R

FLAG_E4_TRACE_ACQUIRED

FLAG_E4-TRACE_ACQUIRED

FLAG_E2R_ACQUIRED

FLAG_MILLER_CONFRONTATION_00

FLAG_MILLER_CONFRONTATION_01

FLAG_ELARA_SHOOTER

UNLOCK_E5R

FLAG_ELARA_MOTIVE

FLAG_ENDING_ELARA_MURDER_KAE_ACCOMPLICE

FLAG_ENDING_SEQUENCE_STARTED

FLAG_MILLER_CONFRONTATION_DONE

FLAG_ELARA_REACTED

FLAG_KAE_REACTED

FLAG_OUTCOME_READY

FLAG_MILLER_OUTCOME_APPROACH_STARTED

FLAG_MILLER_OUTCOME_ARRIVED