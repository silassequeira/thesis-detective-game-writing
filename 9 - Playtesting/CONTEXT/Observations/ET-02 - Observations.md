
__Thursday__, 01-10-26

__Session start__ - 15h16

IMPORTANT NOTE: This session was done prior to the official tests (ex. PT-01, PT-02 etc.) Meaning that some of the issues were addressed based on the feedback that I got from these early tests to the first phase. 

---

> Requested if there was a way to contact Meredith 

> Said that reading the physical documents was much easier 

[ISSUE] Range of the object Highlight needs to be adjusted 

> Didn't write the note when interacting with the locked door 

> Wasn't sure who was Thorne 

> Got lost early not knowing what to do 

[COMBINATION] E18 + ARE

> ARK provided an interesting reaction, with her commenting on him being a dick

> Wasn't sure who was Julian

> Obtained the Evidence E4-C by accident

> Wasn't really sure what each tape was doing or how they divided the different reports.

> Started Equipping multiple tapes and different evidence to gather the reports 

[INTERVENTION] Was confused to what was the Metabolite, so I explained its function in the E5R/E6R report.

> Found E14R

> Still overwhelmed not knowing what to do and how to proceed

[COMBINATION] E3R + E3 CONFRONTATION: Confront them with the hoodie being wet

> Didn't see the bathroom door 

> Started to present the case early to Miller, and left in the middle because she didn't have enough evidence to convict Kae

[ABDUCTION] Acted on an early working hypothesis that Kae was the killer before securing sufficient proof

[COMBINATION] E21 + E21R : To confront Elara with a potential match. 

> She was able to get inside the locked door, but found it irrelevant since there was only side content.


---

__CONCLUSION__ Since the game was not balanced at this stage, she basically depleted all patience with Miller that lead to the Angry Miller Confrontation Sequence. This led to her not having enough evidence to get out of that situation. She was leaning towards Kae since he was the owner of the gun.

Session time 2h

---

#### Complementary Observations based on the Logs : 

Here is a complement to **`ET-02 Observations.md`** based on the detailed session event log (`playtest_ET-02_2026-10-01_164425.jsonl`) and final save state (`playtest_ET-02_2026-10-01_164425_final.json`), cross-referenced against the flag, ending, and evidence documentation.

##### Timeline, Clock Jumps, and Session Flow

* **Wall-clock vs. event timestamps:** The observations note a session start at `15h16` and a total duration of `2h`. The JSONL log runs from `t = 3.0` to `t = 7148.3` (~`1h 59m 45s`), with recorded dialogue timestamps spanning `5:05 PM` (`t = 1454.7`) to `6:38 PM` (`t = 7139.0`) and `session_end` at `t = 7148.3` (`endingLogged: false`).


* **In-game clock (`gameHoursLeft`) drops:** Several sharp drops in `gameHoursLeft` occurred during key transitions, showing in-game time advancing across investigation steps, warnings, and cooldowns:
* `22.90` → `18.89` (`t = 4265.8` to `4319.0`, around `FLAG_KAE_GUN_OWNER `)
* `18.36` → `14.35` (`t = 6174.3` to `6196.5`, right after Miller's first patience depletion, triggering `SECOND_WARNING`)
* `14.35` → `12.34` (`t = 6196.5` to `6219.9`, `FLAG_MILLER_COOLDOWN_COMPLETE`)
* `12.18` → `6.17` (`t = 6813.8` to `6846.9`, leading into `FLAG_MILLER_COOLDOWN_COMPLETE` and `FLAG_MILLER_ANGRY_SEQUENCE`)

* **Empty folder created late:** A custom folder (`FOLDER_E09CFA95` — `"NEW FOLDER"`) was created at `t = 6261.2` (`gameHoursLeft: 12.33`) and remained empty at the end of the session.

##### Evidence Unlocks, Slips, and Unauthored Dialogue
* **Missing/unauthored response on `ELARA_BAREFOOT_1`:** During the `5:09 PM` inquiry with Elara (`slotA: "PE"`, `slotB: "E10"`, exchange 4 showing `E18` + `ARE` about her cut, cold, bare feet in cold/rainy weather), `slipTriggered` was `true` (`ELARA_BAREFOOT_1`), but the logged response is literally `"No response authored for this question."`
* **How `E14R` was acquired:** Rather than simply "finding" `E14R` in the world, it unlocked at `t = 1446.4` (`FLAG_E14_ACQUIRED`) via Miller's slip on `ARE` + `E10` (`5:05 PM`), where Miller pointed out an unfilled report.
* **Major evidence unlock waves:**
* **Tapes & core items (`t = 1144.2–1167.3`):** Acquired department tapes (`FL`, `MU`, `EC`, `CSU`) and `E1`, `E2`, `E3`, `E15`, `E13`, `E17`.
* **Medical, tox, employment, and records wave (`t = 2444.0–2494.9`):** Unlocked `E5R`, `E23R`, `E4R`, `E12R`, `E6R`, `E11R`, and `E4-C`.
* **Forensics/lab follow-ups (`t = 3274.9–3630.3`):** Unlocked `E1R`, `E2R`, `E13R`, `E15R`, and `E17R`.
* **Late scene/locked-room progression (`t = 5438.8–5701.1`):** Acquired `LDN` (`5438.8`), unlocked `E10R` (`5472.7`), `E18R` (`5517.8`), and `E21R` (`5568.4`), acquired `KEYS` (`5627.8`), opened the locked door (`FLAG_LOCKEDDOOR_OPEN`, `5645.1`), started `FLAG_LOCKED_ROOM_SEQUENCE_STARTED` (`5650.1`), acquired `CASE-19` (`5652.1`), triggered `FLAG_AV_USED` (`5696.8`), and acquired `CASE-47` (`5701.1`—notably absent from the evidence list in `Context Clues and Session Timeline.md`).


##### Patience Depletions, Confrontations, and Out-of-Range Exchanges

Your observations note that patience loss with Elara led into the Angry Miller confrontation without enough evidence to get out of it. The logs show the exact sequence of patience depletions and failed/out-of-range beats:

| Time (`t`) | Character | What Happened in the Logs |
| --- | --- | --- |
| `5:47 PM` (`3887.9`) | **KAE** | Patience hit `0.00` (`patience_low`, `patience_depleted`) during inquiry (`PK` + `ARE`), where exchange 3 (`E15R` + `E15`) was `wasInRange: false` (his final patience in the JSON is `1.000` after later recovery).

 |
| `6:26 PM` (`6174.3`) | **MILLER** | Patience hit `0.00` (`patience_depleted`) following the `E21R` + `PE` exchange with Elara, leading to `SECOND_WARNING` (`6196.5`) and `FLAG_MILLER_COOLDOWN_COMPLETE` (`6219.9`).

 |
| `6:29 PM` (`6607.6`) | **MILLER** | Confrontation (`E21` + `ARK`) set `FLAG_KAE_SHOOTER` (`6462.3`), had `E3R` + `ARE` marked `wasInRange: false`, hit `SLIP_STEP1_VERDICT_KAE_SHOOTER`, and depleted Miller's patience (`0.00`).

 |
| `6:38 PM` (`7139.0`) | **MILLER** | Confrontation (`ARK` + `E17`) during `FLAG_MILLER_ANGRY_SEQUENCE` set `FLAG_KAE_SHOOTER` (`6922.1`), hit `SLIP_STEP1_VERDICT_KAE_SHOOTER`, had `E17R` + `E23R` marked `wasInRange: false` ("nothing to do with her motive"), depleted Miller's patience (`0.00`), and triggered `FLAG_MILLER_PLAYER_FIRED` + `FLAG_MILLER_CONFRONTATION_FAILED` at `t = 7142.4`.

 |

* **Other `wasInRange: false` moments:** Elara's `6:02 PM` exchange (`E10` + `E3R`, exchange 2 pairing `E1R` + `E3R`) also logged `wasInRange: false`.


##### Narrative Flags & Clues Triggered vs. Left Unexplored

* **Notable flags that *did* fire:** Beyond the obvious ones, the run successfully triggered `FLAG_KAE_MOON_ADDICTION `, `FLAG_KAE_GUN_OWNER `, `FLAG_BULLET_SHOT_FROM_GUN`, `FLAG_HOODIE_OWNERSHIP`, `FLAG_ELARA_GUN_REACTION `, `FLAG_ELARA_GUN_REACTION_INQUIRY `, `FLAG_TWO_SHAPES_THEORY`, `FLAG_ELARA_NOT_USING_MEDICATION`, `FLAG_ELARA_BLACKOUT`, `FLAG_ELARA_MOON_ADDICTION`, and `FLAG_FINANCIAL_ISSUES ` (where Elara brought up Kae's alleged job at his cousin's company, "DLM" / *"Dare to Look Moving"*, and couldn't recall the friend he might have borrowed money from).


* **Key threads/evidence never reached:** Even with 2 hours of play, several major pieces of evidence and flags were never unlocked or fired—such as `E4-TRACE` (mud/asphalt trace matching Elara's feet to the alley), `E7R` (temporal correlation), `E8-A`, `E9R`, `E16R`, `E19R` (Kae's initial statement), `E20R`, `E22R`, `F1` (Wharf Street robbery pattern), `L1` (Marco Rico statement), `N1`, `MAP`, and `CONF_TAPE`, alongside flags like `FLAG_KAE_CONFESSION`, `FLAG_KAE_FALSE_ALIBI`, `FLAG_KAE_CRIMINAL`, and the height/trajectory flags (`FLAG_KAE_HEIGHT_MATCH` / `FLAG_ELARA_HEIGHT_MATCH`).


---

#### List of new evidence obtained throughout the game from the log file: 

FL (Forensics Laboratory Tape)

MU (Medical Unit Tape)

EC (Evidence and Custody Tape)

CSU (Controlled Substances Unit Tape)

E1 (9mm Taurus Revolver)

E2 (Fired Projectile)

E3 (Black Hoodie)

E15 (Somnoryl-μ Vials)

E13 (Elara Prescription — Luminaquel)

E17 (Victim Wallet)

E14R (Anonymous Tip — Alley Activity)

E5R (Elara Toxicology Report - LAB-07-42-189-TOX1)

E23R (Elara Employment Verification)

E4R (Elara Medical Record)

E12R (Kaelen Ward Medical Intake)

E6R (Kae Toxicology Report - LAB-07-42-189-TOX2)

E11R (Kaelen Ward Criminal History)

E4-C (Medical Record — Certified Copy (E4-C))

E1R (Firearm Evidence Record)

E2R (Ballistics Examination Report - LAB-07-42-189-E2)

E13R (Luminaquel — CSU Lab Analysis)

E15R (Vials — CSU Lab Analysis)

E17R (Victim Wallet — Custody Chain Record)

E3R (Clothing Evidence Record)

LDN (Locked Room Note)

E10R (Surveillance Reconnaissance - LAB-07-42-189-E10)

E18R (Crime Scene Photo — Custody Chain Record)

E21R (Footwear Impression Lab Report)

KEYS (KEYS)

CASE-19 (Case Folder n: 456-19-872)

CASE-47 (Case Folder n: 192-47-465)

---

#### Flags Set (42 Total, Including Trailing Spaces as Logged) :

MILLER_BRIEF_00_COMPLETE

MILLER_BRIEF_01_COMPLETE

FLAG_INTERNAL_CLOCK_STARTS

MILLER_WALKED_IN

FLAG_E14_ACQUIRED

UNLOCK_E5R

FLAG_SUSPECT_IN_IR

FLAG_ELARA_BAREFOOT_1

UNLOCK_E23R

UNLOCK_E4R

UNLOCK_E12R

UNLOCK_E6R

UNLOCK_E11R

FLAG_E1R_ACQUIRED

FLAG_E2R_ACQUIRED

UNLOCK_E13R

UNLOCK_E15R

FLAG_KAE_MOON_ADDICTION 

FLAG_KAE_GUN_OWNER 

FLAG_BULLET_SHOT_FROM_GUN

FLAG_E3R_ACQUIRED

FLAG_HOODIE_OWNERSHIP

FLAG_ELARA_GUN_REACTION 

FLAG_ELARA_GUN_REACTION_INQUIRY 

FLAG_TWO_SHAPES_THEORY

FLAG_ELARA_NOT_USING_MEDICATION

FLAG_ELARA_BLACKOUT

FLAG_ELARA_MOON_ADDICTION

FLAG_FINANCIAL_ISSUES 

FLAG_MILLER_AT_PLAYER

FLAG_MILLER_ANGRY_CONFRONTATION_00

FLAG_LDN_ACQUIRED

FLAG_KEYS_ACQUIRED

FLAG_LOCKEDDOOR_OPEN

FLAG_LOCKED_ROOM_SEQUENCE_STARTED

FLAG_AV_USED

SECOND_WARNING

FLAG_MILLER_CONFRONTATION_01

FLAG_MILLER_ANGRY_SEQUENCE

FLAG_KAE_SHOOTER *(Using E1R + E2R)*

FLAG_MILLER_PLAYER_FIRED

FLAG_MILLER_CONFRONTATION_FAILED

---
