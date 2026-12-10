
Thursday, 10-06-26

Session Start, 18h03

IMPORTANT NOTE: This session was done prior to the official tests (ex. PT-01, PT-02 etc.) Meaning that some of the issues were addressed based on the feedback that I got from these early tests to the first phase. 

---

> She started by first opening the Inventory panel and from there she started inspecting the evidences one by one

> Her method consisted of double clicking to open the inspect panel, clicking to read it, and after reading it closing the read mode and doing it all over again, never noticing that there was a way to cycle through them.

> At first she didn't see that there was a button to go the next page.

> It took a while for her to find the tapes, since she read about them in the MEMO but wasn't sure where to find them.

> When interacting with the locked door, she doesn't write the note to the captain.

> At first she was opening the inventory to equip the evidence she wanted to have equipped, only later switching to the quick menu. 

[IDEA] - Create an interaction for Miller to request the bank movements of Arthur's bank account.

> Her way of interacting consisted of clicking on the interactions twice to see the variation response lines when inquiring a suspect.

>At around 20 minutes in she explores what would be the difference between the "Starter Folder" and the Inventory, but doesn't notice that big of a difference. 

> Clicks on the new folder button, creates that new folder, inspects to see what's inside but then doesn't do anything with it.

> Takes around 40 mins to find the tapes

> After getting the tapes, it takes her a few minutes for her to figure out how to gather the reports. 

> First report is E15R

[ISSUE] - Computer terminal not refreshing the evidence state after reading the report

[IDEA] - Have the computer also have some of the reports take a certain amount of time, or straight up take them away from the tapes. 

[ISSUE] - There's always the issue of people not being fully aware when to confront a suspect or not. 

[COMBINATION] in X4 there should be an option to confront Elara with the side effects related to the effect of leaving Luminaquel medication. 

[COMBINATION] E3R + E10R/E10

[COMBINATION]  E2R + E16R

> She requested for the report of the hair traces of E3R 

[COMBINATION]  E1R + E1 : Being able to Confront the characters with the information from the E1R report that states that the gun was recently discharged. 

[COMBINATION] E21R + ARK

[ISSUE] - E9R Reports should be more accessible since the E22R + EC tape doesn't seem to be super clear. 

> In this phase of the project the Miller Angry Sequence wasn't fully balance leading her to exhaust Elara's Patience, and after waiting Miller's sequence was triggered.

[ISSUE] The options in the Ending Confrontation need to be adjusted, since a lot of them were limiting to what the player wanted to present. 

[ISSUE] Light Buzz sound in Ending Scene is too loud 


---

__CONCLUSION__ ET-03 Participant took 1h30 hours to complete the game, although due to balancing issues she was interrupted halfway due to Miller Angry Sequence. She went with ELARA as the murderer, with KAE obstructing the evidence. Since she had already played the game in the design rehearsal phase S13 and made this conclusion back then so she naturally for the prototype went with the similar path. 

---

#### Complementary Observations based on the Logs : 

- Session duration & clock progression: ET-03 Observations.md notes a session start at 18h03 and a 1h30 completion time, while the JSONL log spans t = 2.5 to t = 6134.5 (~1h 42m 11s) with dialogue timestamps from 10/6/2026 6:22 PM to 7:29 PM and session_end at t = 6134.5 (endingLogged: false). Notably, gameHoursLeft only drops once majorly—from 22.86 (t = 4246.2) to 18.78 (t = 4517.9), then from 18.46 (t = 5618.9) to 15.45 (t = 5658.9) when SECOND_WARNING and FLAG_MILLER_ANGRY_SEQUENCE fired.

- Empty folder & empty note: The participant (ET-03 in the save JSON) created an empty folder FOLDER_FB523A71 ("NEW FOLDER") at t = 1161.7 that stayed empty through the end of the session, and wrote an empty note ("") on AV at t = 452.8.

- Patience depletions vs. final save state: Your observations note exhausting Elara's patience before the Angry Miller sequence. The logs show two full patience depletions (patience_low / patience_depleted) for ELARA—at t = 3429.7 (6:51 PM, Confrontation) and t = 5195.7 (7:20 PM, Confrontation on E4R + X4)—and one for KAE at t = 4221.4 (7:03 PM, Confrontation on E16R + E2R). However, playtest_ET-03_2026-10-06_175450_final.json records 1.000 patience and empty conversations: [] for MILLER, KAE, and ELARA.

- Out-of-range exchanges (wasInRange: false): Three exchanges logged wasInRange: false:

  - Elara (6:47 PM, E1R + IR, exchange 1): E4R + IR arguing about why she shouldn't trust Kae.

  - Kae (7:03 PM, E16R + E2R, exchange 12): E15 + ARK tying Somnoryl-μ vials to his unemployed/financial answer.

  - Elara (7:20 PM, E4R + X4, exchange 2): E4R + X4 asking why she stopped taking her medication.

- Ending verdict was reached: three-step confrontation verdict (SLIP_STEP1_VERDICT_ELARA_SHOOTER, SLIP_STEP2_VERDICT_ELARA_MOTIVE, and SLIP_STEP3_VERDICT_KAE_AT_SCENE) set FLAG_ELARA_SHOOTER, FLAG_ELARA_MOTIVE, FLAG_ENDING_ELARA_MURDER_KAE_ACCOMPLICE, and FLAG_ENDING_SEQUENCE_STARTED (t = 5741.8–5875.0), followed by FLAG_ELARA_REACTED, FLAG_KAE_REACTED, FLAG_OUTCOME_READY, and FLAG_MILLER_OUTCOME_ARRIVED (t = 5944.1–6060.5).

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

E15R (Vials — CSU Lab Analysis)

E13R (Luminaquel — CSU Lab Analysis)

E21R (Footwear Impression Lab Report)

E2R (Ballistics Examination Report - LAB-07-42-189-E2)

E12R (Kaelen Ward Medical Intake)

E6R (Kae Toxicology Report - LAB-07-42-189-TOX2)

E5R (Elara Toxicology Report - LAB-07-42-189-TOX1)

E4R (Elara Medical Record)

E1R (Firearm Evidence Record)

E16R (Autopsy Report — ME-189-01)

E22R (Victim Background — Penhaligon)

E17R (Victim Wallet — Custody Chain Record)

X4 (CSU Substance Brief — Luminaquel)

E3R (Clothing Evidence Record)

E10R (Surveillance Reconnaissance - LAB-07-42-189-E10)

E10-B (Surveillance Clip GC-AL-01)

E9R (Prior Incident Report — Penhaligon)

E4-TRACE (Foot Trace Analysis (TR-189-04))

E18R (Crime Scene Photo — Custody Chain Record)

E4-C (Medical Record — Certified Copy (E4-C))

X2 (CSU Substance Brief — Moon Drug)


---

#### Flags Set (39 Total, Including Trailing Spaces as Logged) :

MILLER_BRIEF_00_COMPLETE

MILLER_BRIEF_01_COMPLETE

FLAG_INTERNAL_CLOCK_STARTS

MILLER_WALKED_IN

UNLOCK_E13R

FLAG_SUSPECT_IN_IR

UNLOCK_E15R

FLAG_E2R_ACQUIRED

UNLOCK_E12R

UNLOCK_E6R

UNLOCK_E5R

UNLOCK_E4R

FLAG_E1R_ACQUIRED

UNLOCK_E16R

FLAG_ELARA_GUN_REACTION 

FLAG_ELARA_GUN_REACTION_INQUIRY 

FLAG_ELARA_BAREFOOT_1

FLAG_KAE_GUN_OWNER 

FLAG_BULLET_SHOT_FROM_GUN

UNLOCK_X4

FLAG_E3R_ACQUIRED

FLAG_TWO_SHAPES_THEORY

UNLOCK_E10-B

UNLOCK_E9R

FLAG_HOODIE_OWNERSHIP

FLAG_ELARA_NOT_USING_MEDICATION

FLAG_E4_TRACE_ACQUIRED

FLAG_E4-TRACE_ACQUIRED

FLAG_MILLER_ANGRY_SEQUENCE

SECOND_WARNING

UNLOCK_X2

FLAG_MILLER_AT_PLAYER

FLAG_MILLER_ANGRY_CONFRONTATION_00

FLAG_MILLER_CONFRONTATION_01

FLAG_ELARA_SHOOTER

FLAG_ELARA_MOTIVE

FLAG_ENDING_ELARA_MURDER_KAE_ACCOMPLICE

FLAG_ENDING_SEQUENCE_STARTED

FLAG_MILLER_CONFRONTATION_DONE