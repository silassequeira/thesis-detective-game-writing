# Chapter 9 — Forms × Observations × Logs: Working Synthesis

Working note (07-12-2026). Analytical scaffolding for Chapter 9, not thesis prose. Sources: `Playtesting Form FINAL respostas.xlsx` (n=10), `CONTEXT/Observations/PT-01…PT-08`, `CONTEXT/Logs/*_final.json`.

---

## 0. Sample and data caveats

- 10 form responses from 7 sessions. Duos (separate forms): PT-02, PT-04, PT-06. Singles: PT-01, PT-03, PT-05, PT-07.
- **PT-08 has no form** (incomplete session, observation-only). It is the only session in which the playable dream was entered.
- **Duo participant mapping** (follow the observation files, not the spreadsheet row order):
    - PT-02 P1 = 10-27 response ("Elara committed a crime and Kae tried to protect her"); PT-02 P2 = 10-29 response (long Portuguese theory).
    - PT-04 P1 = English response ("the girl did the murder… the guy just took the blame"); PT-04 P2 = Portuguese response ("O homem matou…", bullet angle).
    - PT-06 P1 = "boyfriend… drug addiction and poor financial condition"; PT-06 P2 = "the Asian guy killed the victim".
- Form-completion delay: PT-02 P2 answered 2 days after the last session; PT-07 the next day.
- PT-02 played across three sessions (Oct 23, 26, 27).
- PT-07 was remote with no physical starter folder: the least comparable case.
- PT-03 had played before in the workshop sessions.
- Three responses are in Portuguese, so quotes need translating.
- Form Q13 is negatively worded: don't average it with the other agency items.
- Form item numbers clash with Ch8 question numbers: prefix form items (e.g. F-Q9).
- Facilitator interventions occurred in nearly every session. Read F-Q12 ("own reasoning") against them.

## 1. Descriptive results (1–7 scales; Strongly disagree = 1)

|Item|Median|Range|Note|
|---|---|---|---|
|F-Q12 own reasoning|6|4–7||
|F-Q13 searching for expected combination (negatively worded)|4.5|1–6|5/10 ≥ "slightly agree"|
|F-Q14 recognised contribution to outcome|6|3–7|PT-01 = 3|
|F-Q15 satisfied with conclusion|6|4–7||
|F-Q16 cooperation felt like achievement|5.5|4–7||
|F-Q17 shutdown felt fair|5|3–6|lowest agency item|
|F-Q18 responsible for meaning|6|2–7|PT-01 = 2|
|F-Q19 time felt consequential|4|1–7|most divided (SD 2.3)|
|F-Q20 choices reflected own thinking|6|4–7||
|F-Q21 audiovisual suited story|6|5–7|strongest|
|F-Q22 empathy|6|2–7|PT-03 = 2|
|F-Q23 easy to learn UI|4.5|2–6||
|F-Q24 satisfying|6|5–6||
|F-Q25 slots clear|4|2–6||
|F-Q26 manageable|4.5|1–6||
|F-Q27 absorbed|6|2–7|PT-05 = 2 (possible scale misread)|
|F-Q28 play again|10/10 yes|||

Phase 2 (n=3) scores lower on F-Q23 and F-Q25 (3.3 each) and higher on F-Q17 (5.7). Duos score higher than singles on F-Q14 (6.7 vs 5.0) and F-Q27 (6.2 vs 5.0). n is far too small for inference.

## 2. Classifying the weak results by cause

A = technical limitation (bug or missing content) · B = onboarding or legibility gap · C = design finding that remains once A and B are set aside.

|Form result|A: Technical|B: Onboarding|C: Design|
|---|---|---|---|
|F-Q23 / F-Q25 low|Dragging a card back doesn't unequip (PT-01, 02, 03); terminal doesn't show the new report's ID (both phases: PT-01, 02, 06, 07); dialogue options don't refresh after equipping (PT-04); tape outline missing (PT-06)|MEMO lacks double-click and "clear both slots to change line"; tapes not labelled; key prompts too small; remote session (PT-07)|Folder mechanic abandoned across sessions|
|F-Q26 low|New reports can't be found; AV/AI mixed in with case evidence|—|Volume of reports; red herrings (PT-07 on E13R)|
|F-Q13 ~half agree|Valid pairs not recognised: Kae height chain (PT-04), E4-TRACE+E10R (PT-02), E9R+F1 (PT-06), E4-TRACE+E3R (PT-07); **E16R page 2 missing in all builds, so E7R was never requested**|—|No "no more reports" feedback at the terminal leads to exhaustive tape testing|
|F-Q17 median 5|Miller stuck in IR (PT-03, 05, 07); shutdowns caused by valid but unrecognised pairs (PT-02, 06)|—|Unclear when to switch Inquiry → Confrontation|
|F-Q19 split|—|—|Locked Room gives every report at once, skipping the delayed-report economy|
|F-Q11 dream|—|—|No pull towards the dream at all|

## 3. Findings by category

### Interface

- The findability bug (no report ID on retrieval) persisted into Phase 2 and explains the inventory complaints in both PT-06 forms and the Phase 2 drop in F-Q23/F-Q25.
- PT-07's "didn't see the slot UI on my screen" is confounded by the remote setup. Physical paper was valued: PT-05 _"very useful"_; PT-02 P1 wished for paper copies.
- **Folders (Ch8 Q51), from logs plus observations:**
    - PT-01, PT-03: no folders.
    - PT-02: NOTES / REPORTS / TESTDRIVE (P2 learned the system but never used the quick menu).
    - PT-04: "Pé sujo", NEW FOLDER (made after Miller's suggestion).
    - PT-05: KAE / ELARA / ARTHUR, organised by character but never equipped.
    - PT-06: one folder (after Miller's suggestion).
    - PT-07: "Elara", **empty** (drag-to-tab attempt failed, then abandoned).
- **Notes:** largely unused in game. Duos took notes on paper (PT-04 drew footprint distances; PT-02 had a designated note-taker).
- **Collapsed stream (Ch8 Q48):** PT-03 couldn't tell when new content arrived; PT-07 couldn't tell whether a line was finished, because slip labels show only in the expanded view (intervention needed). PT-02 kept the stream expanded throughout.

### Challenge

- Brute-forcing happened **at the terminal** (PT-02, 04, 06, 07 tested every tape × evidence combination; this is how most found E9R). In dialogue it was rarer and usually followed a valid idea the game rejected (PT-03 repeated a weak question until Kae's patience ran out; PT-06's "let's just equip random evidence").
- F-Q9 wishes match logged failures:
    - PT-04 (height/angle question for Kae) → height chain not working for Kae (bug).
    - PT-04 (Kae's "in bed all night") → "expected more options to dig further on him lying".
    - PT-05 (feet + anonymous call) → "no way of expressing it".
    - PT-02 P2 (Kae's testimony vs Elara's work schedule) → repeated E19R+E23R attempts on Elara.
    - PT-03 (Elara and the gun) → stuck at gun chain node 2; E16R+E2R missing.
- **Claim:** the two-slot grammar invites hypothesis-testing; the Static Detective Problem comes back through incomplete coverage of valid pairs, not through the grammar itself.
- **Locked Room deaths (Ch8 Q35):** PT-06 (didn't see the prompt), PT-07 (couldn't equip AI+AV from the quick menu). Near-miss: PT-04 (quick menu bug). Easy survival: PT-03. Logs: FLAG_AV_USED appears only for PT-03 and PT-04.

### Game balance

|F-Q19|Who|Observation|
|---|---|---|
|1|PT-01|Fastest player (2h30), little exploration|
|1|PT-03|Got the keys early, so all reports came at once without tape work|
|2|PT-06 P1|Even though the pair said they felt time pressure|
|6|PT-07|5h left → "more careful when pressing the suspects"|
|7|PT-05|Waited for E4-TRACE|

Time feels spent only once players reach late-game scarcity. The Locked Room shortcut undermines Evaluation Criterion 5.

### Sensemaking and narrative

**Confession → conviction, confirmed in the logs:**

|Session|FLAG_KAE_CONFESSION / CONF_TAPE|Logged ending|
|---|---|---|
|PT-01|yes|KAE_MURDER_ELARA_ACCOMPLICE|
|PT-04|yes|KAE_MURDER_ELARA_ACCOMPLICE|
|PT-05|yes|KAE_MURDER_ELARA_FREE|
|PT-07|yes|KAE_MURDER_ELARA_FREE|
|PT-02|no|ELARA_MURDER_KAE_ACCOMPLICE|
|PT-03|no|ELARA_MURDER_KAE_ACCOMPLICE|
|PT-06|no (blocked by E9R+F1 bug)|PLAYER_FIRED (step 1 Kae shooter; step 2 robbery motive F1+E11R)|

- 4 of 4 sessions that obtained the confession convicted Kae; both Elara verdicts came from sessions without it.
- PT-04: the trap worked _because_ the lie chains were missing (observation conclusion). P1's form still doubts it: the group was convinced, the individual was not.
- PT-01: _"Kae was easily convinced once he found E4-TRACE"_, matching his form comment that the confession felt unearned.
- PT-07 left Elara out because completing her chains gave no confession: reasoning about the game's systems, not the fiction. Yet F-Q12 = 7.
- Showing the tape to Elara had no narrative impact (PT-01, PT-04).
- Note: PT-06's log shows the motive presented as F1+E11R; the observation says E6R+E11R. Check before citing.

**Theories (F-Q7):** 6 Kae-leaning, 4 Elara-leaning. Almost all include Elara's impairment: agreement on the facts, disagreement about who did it. The same evidence pointed different ways (the feet pushed PT-02 P2 towards Elara and fed PT-06 P2's case against Kae). 7/10 report a revision (F-Q8).

**Dream:**

- No form respondent's session entered the playable dream. PT-01's F-Q11 answer refers to Elara's dream _dialogue_ (FLAG_ELARA_DREAM in the log).
- Lack of interest observed in PT-01, 03, 04, 06 and 07, including after Elara's challenge and after the Locked Room explanation.
- PT-08 took the drug without any theory, and the symbolic layer "had no affect".
- Hypothesis: symbolic or dream logic needs a prior indexical reading to mean anything.

**Empathy outlier:** PT-03 F-Q22 = 2. Returning workshop player, same verdict as before, 1h30, only the gun chain explored.

### Gameplay design

- **Inquiry vs Confrontation (Ch8 Q47):**
    - PT-03: his biggest issue.
    - PT-04: same problem.
    - PT-06: never switched to Confrontation.
    - PT-07: avoided confronting even with an explicit affordance.
    - PT-02: thought empty confrontation menus were a bug; needed to be told to scroll past weak questions.
    - The persistent "You brought something back from that alley" option adds clutter (bug), but the core problem remains a design finding.
    - PT-02 P1: _"Inquiries shouldn't have to be followed up by a confrontation."_
- Loop: groups gathered all the evidence before interrogating. PT-06 P1's form asks for back-and-forth.
- Calling suspects in: PT-01, 02, 04 needed hints (onboarding).

### Multiple systems (Ch8 Q9)

The two-slot gesture holds in dialogue and at the terminal but **breaks in the world**. PT-06 found the free-roam quick menu by accident; both Locked Room deaths happened at this point; PT-07's form calls it "a new mechanic out of nowhere".

### Sensorial

F-Q21 is consistently high (colour, atmosphere, voice acting praised). PT-05's F-Q27 = 2 conflicts with his observed engagement, so the scale may have been misread. Report with that caveat.

## 4. Where forms and observations disagree (validity)

- Interventions vs F-Q12: PT-07 had about 6 interventions and still rated F-Q12 = 7. PT-01 needed help presenting his case (E9R requirement not flagged) and rated F-Q12 = 4, F-Q14 = 3.
- Passive duo partner: PT-02 P1 rated the UI as easy (F-Q23 = 6) but was _"scared to interact with the game"_ and mostly watched.
- Bug-caused failure still felt fair: PT-06 was fired after the E9R+F1 bug, rated F-Q17 = 6, and _"said they deserved it"_.

## 5. Duos

- Every duo split the work: PT-02 (one reads, one notes, then one drives), PT-04 (physical notebook), PT-06 (one on keyboard, one on mouse).
- Duos argued over the theory as they played (PT-02: "Elara is using Kae" / "the exact opposite").
- In PT-04, one partner's reading lost out in the final verdict.

## 6. Proposed structure for Chapter 9

1. Short **build limitations** section first: E16R page 2, report IDs not shown, unequip bug, Miller stuck in IR, unrecognised valid pairs, stale alley option, MEMO gaps. For each, list the form items it affects.
2. Category analysis focused on the C-type findings: the Inquiry/Confrontation distinction, folders, the gesture breaking in the world, the Locked Room skipping the time economy, how strongly the confession decides the verdict, and how little players were drawn to the dream.
3. PT-07 (remote) and PT-08 (disengaged, no form) treated as edge cases.

---
### Only the recordings can answer these

**Sensemaking and narrative**

2. **When each person first said a suspect aloud, and when that changed**, with rough timestamps. This checks F-Q8 against what they actually did.
3. **PT-04: how the duo settled the verdict.** Who chose Kae at Miller's step 1, and did P1 object?

> They both chose to go with Kae as the killer, because, like I said in the observations, they didn't really have a lot of option in that specific build to question Kae after he made his confession, with that one of the participants had the theory that it was Elara, but they both decided to go with Kae because he made a confession. 

4. **What players said when Kae confessed** (PT-01, 04, 05, 07). Did they believe it at that moment, or doubt it?

> All of the play testers after earing Kae's confession didn't really question it, the participants in PT-04, had a strong theory for both suspects, one of the participants was leaning more on Elara, but they went with Kae as the killer because he had gave both a believable motive that matched their investigation, and decided to rely on E14R instead of E8R.  

5. **Reactions to the ending:** the cell scenes and Miller's dismissive closing line, in every session. Your notes barely cover these, and they're the core of the "moral tension" question.
6. **Reactions to Elara telling the detective to experience the dream himself**, in any session. Did anyone even comment? And what did PT-08 say inside the dream?

**Why suspects shut down (Ch8 Q55)**

7. **What players said right after a suspect's patience ran out.** Did they say why it happened? I'll give you the timestamps from the logs so you can jump straight there.

**Interface**

8. **Collapsed vs expanded dialogue view** in PT-01, 04, 05 and 06, and any moment someone missed a new line or slip event.
9. **Confusion over Escape or other shortcut keys** in any session (Ch8 Q65).
10. **Evidence-card images:** any moment a player matched a card to a physical object, or failed to (Ch8 Q50). Only PT-05 has a note on this.
11. **When each session first used the evidence slots while walking around**, and whether they found this alone (the gesture question).
12. **Physical starter folder:** who read it, and for roughly how long.

**Challenge**

13. **Testing every combination at the terminal:** start and end times of each episode. Failed terminal attempts aren't logged.
14. **Rapid slot-swapping in dialogue without asking anything.** This is the brute-forcing the logs can't see.
15. **Locked Room:** PT-01, PT-02 and PT-05 never got the keys. Did they ever try the door again, or ask about it? How long did PT-06 and PT-07 take before dying?

**Specific to single sessions**

16. **PT-07 (remote):** screen resolution or scaling, and whether the slot UI was actually cut off.
17. **PT-05:** any sign of distraction or wandering attention, to decide whether his absorption score of 2 is real or a misread scale.
18. **PT-02:** when you reset Elara's patience between sessions, and whether you did that anywhere else.
19. **PT-04 and PT-07:** how long they spent reading the MEMO. PT-06 took 16 minutes; the others aren't timed.