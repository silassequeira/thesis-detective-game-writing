# ★ Misleading Passages

Passages in Chapters 2 and 4 to 10 that a reader or examiner could misread, or that disagree with another chapter or with the files in the `CONTEXT` folders. No chapter was changed. A flag is a question, not a verdict: you ran the sessions, and several of these may have a simple answer.

**Read on:** 22 December 2026, including Chapter 9 as updated that evening.

**How to use it**

- Tick the box when a passage is settled. Write your answer under **Your answer**, even if it is "fine as it is, because…".
- Search the chapter for the quoted words to find the passage. `[…]` marks words left out.
- Answers marked *(Claude, ...)* were added on 25 December from your notes, logs, build code, and sources. Suggested wording is a proposal; no chapter was changed, and only flags already fixed in a chapter are ticked. A blank answer is one the files could not settle.
- 🔴 = contradicted by your own files or by another chapter; fix or answer first.
- 🟡 = says more than the evidence shows, or leaves out something the reader needs.
- ⚪ = small wording or detail.

**Not covered**

- Chapters 0, 1, and 3 have no files yet. Several flags end with "check Section 3.X" for that reason.
- Chapter 2 is only lightly checked. The folder holds the 11-8-26 version and the 2.2 draft, while the bibliography mentions a "Chapter 2 v2" that is not there.
- I read the observation notes, questionnaires, rehearsal records, and git history. I did not have the raw session logs or recordings, so anything resting on those needs your check.
- Missing images, "Table X" and "Appendix X" placeholders are not flagged.

---

## Start here

| ID | Passage | Problem in one line |
| --- | --- | --- |
| 9-01 | PT-06 "said they deserved the ending" | Your note seems to say something else, and Chapters 9 and 10 both build on it |
| 9-02 | Players "met Kae's refusal" in every session | The build had no refusal; you spoke it, in two of the four sessions |
| 9-03 | The confession worked "not through credulity" | Your PT-04 notes say they came to believe it |
| 9-04 | The two slots "did not reward random play" | Four sessions tested every tape on every item, and three got the required report that way |
| 9-05 | Second phase felt "more their own" | Two of the four relevant items moved the other way |
| 9-08 | Players had the means to enter the dream and chose not to | One respondent wrote that it should be easier to find |
| 9-09 | PT-05: the characters "feel real" | The quote stops just before "the dialogues still feel like AI" |
| X-01 | Stoker "never explained" what a pair proved | Some authored questions do exactly that |
| X-02 | AI assistance | Declared for the rehearsal analysis only, but the files show wider use |
| X-03 | The rehearsal deadline "forced commitment" | Nine of ten respondents rated time pressure at 3 or below out of 5 |
| 6-11 | The tutorial sheet was written "after S12" | The file is dated the day before S12, and an S04 note mentions a tutorial |
| 6-12 | E5R requested with the Forensics tape | The logs show that pairing failing; the route was Controlled Substances |
| 8-07 | Music "credited in the game's credits" | The credits are still placeholder text |
| 6-01 | Notes recorded "throughout each session" | Notes for eight of thirteen sessions say they are from memory |

---

## Across chapters

### X-01 🔴 Who does the inference

- [ ] Settled

> **10.1.1:** Here, Stoker never explained what a pair of evidence proved
> **4.2.2:** the work of combining the clues into an inference remains with the player
> **8.1.3:** She wasn't asleep at home; she was in that alley, impaired.

**Why it may mislead:** The first two passages say the game leaves the inference to the player. The third is a line Stoker says when the right pair is equipped, and it states the conclusion outright. An examiner could say the pair unlocks a deduction the author wrote, which is close to the "automated deduction" the thesis criticizes.

**Question for you:** Is the claim that the player chooses the relation and the question then words it? If so, the text should say that, because "never explained" is too strong.

**Your answer:** *(Claude, from the files)* Yes. The player chooses the two items and the relation, and the game words the question. Your design proposal notes say the evaluator judges only local relevance, never whether the theory is true, and that synthesizing the inference stays with the player. Your system design notes add that a flag-gated question, such as the `{FLAG_ELARA_BLACKOUT}` line, rewards what the player has already established. So "never explained" (10.1.1) is too strong.

Suggested: "Here, the game never checked what a player concluded from a pair; it only offered the question that the pair, and what had already been established, could support."

### X-02 🔴 What AI assistance covers

- [ ] Settled

> **6.4.1:** AI assistance was used during the analysis on fully anonymized data, as declared in Section 3.X.
> **8.6:** The case photographs are AI-generated and not accurate in detail

**Why it may mislead:** Apart from Chapter 9 repeating that the photographs are generated, these are the only statements about AI use I found. A reader would conclude that AI was used for the rehearsal analysis and the photographs, and nothing else.

**Evidence:**
- Chapter 9 no longer has its AI sentence; it went with the coding paragraph. The "Complementary Observations" in the ET-02 and ET-03 notes address you as "Your observations note…", which reads like an assistant's text.
- The git history has Aider scripts, `LLM_Context` exporters, Copilot as co-author on commits, and an image file named `Gemini_Generated_Image…` (2 June).
- The Chapter 5 figure of the case photographs does not say they are generated. Section 7.4.2 describes card artwork as hand-painted.
- PT-05 wrote that the dialogues "still feel like AI", so the question may come up.

**Question for you:** Which of these used AI: code, dialogue, reports, images, playtest analysis, writing? Section 3.X should name each one, and Chapters 5, 8, and 9 can point to it.

**Your answer: The idea is that the methodology chapter makes it clear, and appendix could have a section more explicit with what was completely made without using AI, I don't know if it's justifiable to just say that AI was used to revise **

**Note from the files** *(Claude)*: a draft for 3.6.2 and the appendix is in `★ AI USE DECLARATION.md`, built as a table of what you did and what the tool did, which avoids claiming anything was made with no AI. 3.6.2 currently names only the thematic analysis and the case photographs, and your notes also report AI help with dialogue, character models, and the intro voice.

### X-03 🔴 Did the rehearsal deadline force commitment?

- [ ] Settled

> **6.5:** Deadlines forced commitment under doubt, at times leading participants to convict Kae despite suspecting Elara
> **9.6.1:** In the rehearsals, the deadline had forced commitment under doubt (Section 6.4.7)
> **10.3.2:** In the rehearsals, the deadline did force commitment under doubt.

**Why it may mislead:** Chapters 9 and 10 use this as the contrast that shows the build's clock was weaker. The rehearsal questionnaire asked about it directly, and the result is not reported anywhere.

**Evidence:**
- The time item ran from 1 (unlimited time) to 5 (constant urgency). The ten answers are 3, 3, 5, 3, 2, 1, 2, 2, 2, 3: median 2.5, nine of ten at 3 or below.
- Your notes do support the claim for S03 and S09, and partly for S08 (see 6-06). That is three sessions, not a general effect.

**Question for you:** Can the claim be limited to those sessions, with the questionnaire result reported beside it?

**Your answer:** *(Claude, from the files)* Yes. Limit the claim to S09, S03, and S08, which 6.4.7 already names. The questionnaire gives a median of 2.5 on the time item, with nine of ten at 3 or below. The sentences to narrow are in 6.5 (the Kairos row) and 10.3.2, plus the contrast in 9.6.1.

Suggested for 6.5: "In three sessions, the deadline forced commitment under doubt, although most respondents rated the time pressure as moderate or low."

---

## Chapter 2: State of the Art

### 2-01 🔴 Sources older than the game they are cited for

- [ ] Settled

> **2.5.4:** Crucially, the game weaponizes failure as a narrative tool (Alborov, 2015).

**Why it may mislead:** *Disco Elysium* came out in October 2019. Section 2.5.4 supports its claims about the game with Alborov (2015), Stang (2013), and Sweeting (2013). Your bibliography now dates them 2017, 2019, and 2018, and the Alborov PDF never mentions the game. Some of these claims probably belong to Worthen.

**Question for you:** Is this already fixed in the "Chapter 2 v2" the bibliography mentions? Chapters 4 and 10 still have the old citations (4-01, 10-07).

**Your answer:**

### 2-02 🔴 *Calligrammes* described as another book

- [ ] Settled

> **2.2:** Apollinaire's Calligrammes (1918), which requires the reader to physically turn strips of text to combine lines from 10 different sonnets

**Why it may mislead:** Ten sonnets cut into strips is Raymond Queneau's *Cent mille milliards de poèmes* (1961). *Calligrammes* is a book of visual poems. This is from general knowledge, so confirm it in Aarseth (1997).

**Your answer:** *(Claude, from the files)* Confirmed in your Aarseth copy. The ten sonnets cut into strips are Queneau's *Cent mille milliards de poèmes* (1961). Aarseth describes *Calligrammes* as poems that fork out on the page, and dates it 1916.

Suggested: "Queneau's *Cent mille milliards de poèmes* (1961), in which the reader folds strips to combine lines from ten sonnets."

### 2-03 🟡 *Ace Attorney* argued both ways

- [ ] Settled

> **2.6:** In standard "Adventure Detective Games" (e.g., L.A. Noire or Ace Attorney), the player merely triggers the next beat of the Investigation story
> **2.6.3:** Contradiction gameplay refines this by making the "input" a test of logic rather than trial-and-error.

**Why it may mislead:** One passage says these games do the reasoning for the player; the other praises the same series for making the player reason. Section 7.3.1 then criticizes it for refusing sound deductions.

**Question for you:** Which position does the design depend on?

**Your answer:** *(Claude, from the files)* The design depends on the criticism. Your design proposal notes call *Ace Attorney*'s "Present Evidence" a reactive, one-to-one lock and key, and your system design notes say Logic Chains were built to avoid its exact-evidence friction. So 2.6.3 should be narrowed: contradiction gameplay asks more of the player than pushing a button, but still accepts only the item the author chose.

### 2-04 🟡 What *Façade* "proved"

- [ ] Settled

> **2.4.3:** it proved through Façade that narrative and agency could coexist (Mateas & Stern, 2004)

**Why it may mislead:** The source is the designers writing about their own game. They argued for this and showed an example; "proved" is a stronger claim.

**Your answer:** *(Claude, from the files)* The source is Mateas and Stern writing about *Façade*, so "proved" can become "argued, with *Façade* as their demonstration".

---

## Chapter 4: Design Proposal

### 4-01 🔴 Alborov (2015) in the design problem

- [x] Settled

> **4.1.1:** even ambitious games can remove deduction as a meaningful action, leaving the mystery unsolvable until the narrative allows it (Alborov, 2015; Section 2.5.4)

**Why it may mislead:** This is 2-01 carried into a finished chapter. The point is about *Disco Elysium*, which Alborov does not discuss. It is one of the three supports for the design problem.

**Your answer:** *(Claude, already fixed)* Fixed. 4.1.1 now cites Worthen (2024) and says the game can "withhold deduction".

### 4-02 🟡 When the evaluation criteria were written

- [ ] Settled

> **4.4:** this section states explicitly the conditions under which the core proposition would be judged not to have worked

**Why it may mislead:** Placed in the proposal and phrased as "would be judged", this reads as if the criteria were set before testing. The earliest copy I found is the advisors' revision, last modified on 14 December, after the last playtest on 18 November.

**Question for you:** Were they written before the playtests? If yes, say when. If not, say they were formulated afterward; that is still acceptable, but the reader should know.

**Your answer:** *(Claude, partly answered)* The only drafting I found is note 4.31 in `DESIGN PROPOSAL - NOTES.md`. That file was last saved on 26 November, after the last playtest, and your original proposal has no such criteria. The save date is not the writing date, though.

**Still needs you:** were the criteria written before the playtests?

### 4-03 🟡 "Never declares a hypothesis correct or incorrect"

- [ ] Settled

> **4.1.3:** Within these boundaries, the system never declares a hypothesis correct or incorrect.

**Why it may mislead:** The system does reject unsupported accusations, charge patience for pairs that do not fit, and dismiss the player. Section 10.1.2 explains that players heard these as "you are wrong". A reader of Chapter 4 alone meets only the absolute version, which 7.3.3 repeats.

**Question for you:** Would "does not check a hypothesis against the truth" be the accurate claim?

**Your answer:** *(Claude, from the files)* Yes, that is the accurate claim. Your design proposal notes say the engine does not evaluate whether the player's theory is true, only whether the two items form a relevant argument.

Suggested: "the system never checks a hypothesis against the truth." The same wording fits 7.3.3.

---

## Chapter 5: Narrative Design

### 5-01 🟡 The rehearsals used an earlier case

- [ ] Settled

> **5.1:** Presenting the full model here gives the reader the ground truth against which the player behavior reported in later chapters can be interpreted.

**Why it may mislead:** The rehearsals did not run on exactly this model. Section 7.1.1 says the captain was Miller Vance, the revolver had a traceable serial number, and the drug had heroin-like withdrawal. Section 6.4.3 adds errors about where and when Arthur worked. Some rehearsal reasoning makes sense only against that version. Section 6.2.1 also points to Section 5.2 as the facilitator's model.

**Question for you:** Could one sentence say that this is the final model and that 7.1.1 lists what changed?

**Your answer:** *(Claude, from the files)* Yes. Your system design notes confirm the changes: Miller Vance became Miller Turner, the revolver's serial number became unrecoverable, and the drug's effects were made milder.

Suggested, after the sentence in 5.1: "This is the final model; the rehearsals used an earlier version, and Section 7.1.1 lists what changed."

### 5-02 🟡 "Resolve this layer fully"

- [ ] Settled

> **5.2.8:** Players can resolve this layer fully by examining the reports and photographs and by questioning the suspects.
> **5.2.8:** The first layer leaves one question deliberately open

**Why it may mislead:** The two sentences are two paragraphs apart and disagree. Also, Section 8.6 says the photographs cannot support close visual reading, so naming them as a way to resolve the case is risky.

**Your answer:** *(Claude, from the files)* The open question is intended: your narrative notes say how Elara found the gun is left unanswered to lead the player to the second layer. So the first sentence is the one to change.

Suggested: "Players can resolve most of this layer by examining the reports and by questioning the suspects." This also drops the photographs, which 8.6 says cannot support close reading.

### 5-03 ⚪ Unclear "His"

- [ ] Settled

> **5.5.3:** His response to a successful case is the same whichever suspect is convicted

**Why it may mislead:** The paragraph has not named Miller, so "His" has nothing to refer to. An earlier version had a sentence about Miller just before it.

**Your answer:** *(Claude, from the files)* It is Miller: the quoted line is his response to the accusation. Change "His response" to "Miller's response".

---

## Chapter 6: Early Design Rehearsals

### 6-01 🔴 Notes written from memory

- [ ] Settled

> **6.1.1:** Throughout each session, the facilitator recorded interactions in structured logs and observation notes

**Why it may mislead:** It says the notes were taken live. In your records, the observations or theories for eight of thirteen sessions (S03, S04, S05, S07, S09, S10, S11, S12) use phrases like "from what I remember" or "do que me lembro". Chapter 9 admits this for ET-01, but Chapter 6 never does.

**Question for you:** Were the evidence and dialogue logs live, and the observations written afterward? How long afterward? This belongs in 6.3.1.

**Your answer:**

### 6-02 🔴 "Anonymous" questionnaires with names attached

- [ ] Settled

> **6.4.1:** Ten anonymous post-session questionnaires** (Appendix X), completed by P4, P5, P6, P7, P9, P10, P12, P13, P14, and P16

**Why it may mislead:** The sentence contradicts itself: answers tied to a participant are not anonymous. `Context - Forms Design Rehearsal.md` shows you matched them afterward by date, messages, and content. "Fully anonymized data" in the next paragraph has the same problem, since coded data that can be traced back is pseudonymized. Your own note in 6.3.1 already raises part of this.

**Question for you:** What were participants told? The honest version is probably "collected without names and later matched to sessions by the author".

**Your answer:** *(Claude, partly answered)* Your notes confirm verbal consent, the right to refuse or withhold data, and codes in place of names. `Context - Forms Design Rehearsal.md` confirms the later matching. 3.6.1 already says this and calls the data pseudonymized, so 6.1.1, 6.4.1, and C.3 need the same wording: "collected without names and later matched to sessions by the author".

**Still needs you:** were participants told their answers could be matched to them?

### 6-03 🔴 A Patience System that was barely applied

- [ ] Settled

> **6.4.4:** The Patience System (Section 6.2.6) enforced this resistance by penalizing unsupported pressure and repetitive, ungrounded questioning
> **6.2.6:** In practice, the threshold was applied leniently

**Why it may mislead:** 6.2.6 also says Miller stepped in over patience only once, in S08. So 6.4.4 credits the system with work that mostly came from the characters' limits, and the reader may think patience was tested in the rehearsals.

**Your answer:** *(Claude, from the files)* The characters' limits did most of the work. 6.2.6 says so, and your rehearsal notes say you were lenient and stepped in only once.

Suggested for 6.4.4: "This resistance came mainly from the characters' limits; the Patience System was applied leniently (Section 6.2.6)."

### 6-04 🟡 The label "reflexive thematic analysis"

- [x] Settled

> **6.4.1:** following a reflexive approach to thematic analysis in which a single researcher's sustained engagement with the data is the basis of interpretation rather than a limitation to be corrected (Braun & Clarke, 2006)
> **6.4.1:** Six themes emerged

**Why it may mislead:** Braun and Clarke named the *reflexive* approach in later work (around 2019), so the 2006 paper does not support this sentence. They also object to saying themes "emerge". Your codebook with definitions and use rules is closer to what they call codebook thematic analysis.

**Question for you:** Do you want to cite the later paper, or drop "reflexive"?

**Your answer:** *(Claude, already fixed)* Fixed. 6.4.1 now cites Braun and Clarke (2006, 2019) and places the analysis between the reflexive and codebook variants.

### 6-05 🟡 Frustration reported, "not unfair" left out

- [ ] Settled

> **6.4.3:** Without clearer signals, failed attempts began to feel arbitrary.

**Why it may mislead:** The questionnaire asked whether the system ever felt unfair or random rather than logical. All ten answered "No", and the chapter does not say so. The passage may still be true for S12, whose pair did not answer the form, but a reader should see both.

**Your answer:** *(Claude, from the files)* Confirmed: all ten respondents answered "No". The S12 pair did not answer the form, so the point about arbitrariness can still hold for them.

Suggested addition to 6.4.3: "None of the ten questionnaire respondents, however, reported the system as unfair or random."

### 6-06 🟡 Why P11 convicted Kae

- [ ] Settled

> **6.4.7:** Although he suspected Elara and held substantial evidence against her, running out of time to dig further led him to convict Kae.

**Why it may mislead:** Your S08 notes give two reasons. Time is one. The other is that he felt Kae was honest in the confession and ended up more convinced it was only Kae. Section 10.3.2 uses P11 as an example of a forced commitment, which needs the first reason to be the main one.

**Your answer:** *(Claude, from the files)* Your S08 notes give both reasons together: P11 felt Kae was speaking honestly when he confessed, and ran out of time to investigate Elara further, despite holding enough against her. The chapter should state both, so 10.3.2 should not present this as forced by time alone.

### 6-07 🟡 "Validate" and "confirm"

- [ ] Settled

> **6.3.1:** Their purpose was to validate the two-slot logic
> **6:** Evaluating a finished interface or establishing the effectiveness of the final game systems was outside their scope.

**Why it may mislead:** The first sentence promises confirmation; the chapter opens by saying the rehearsals were exploratory. Chapter 7 also opens by saying they "did not produce a validated system".

**Your answer:** *(Claude, from the files)* Your own note describes the rehearsals as not a finished experience but a playground to help validate the two-slot system. To match the exploratory framing, change "to validate the two-slot logic" to "to try out the two-slot logic".

### 6-08 🟡 "Different, defensible verdicts"

- [ ] Settled

> **6.5:** participants built, tested, and revised theories from the same corpus and reached different, defensible verdicts

**Why it may mislead:** The verdicts were not all judged by the same standard. S07 was accepted without full support, S10 was nudged, S12 missed its confession, and Miller became more lenient after the first four days (6.3). The corpus also changed between sessions. All of this is disclosed, but not next to this claim, which is the chapter's main result.

**Your answer:** *(Claude, from the files)* The limits are already disclosed in 6.3.1 and 6.4.3, so the claim only needs a pointer to them.

Suggested: "...and reached different verdicts that they could defend, although not all were judged by the same standard (Section 6.3.1)."

### 6-09 🟡 Four respondents and "scattered details"

- [ ] Settled

> **6.4.2:** Four respondents (P5, P7, P12, and P13) named the moments when scattered details came together as their favorite part of the session.

**Why it may mislead:** Only P13's answer clearly says this. P5 wrote "Showing a chain of evidence", P7 praised receiving more documents, and P12 wrote about the first time they obtained evidence themselves.

**Your answer:** *(Claude, from the files)* Confirmed. P13 says it clearly. P5 wrote "Showing a chain of evidence", P7 praised receiving more documents, and P12 wrote about first obtaining evidence.

Suggested: "Four respondents (P5, P7, P12, and P13) named building or extending the chain of evidence as their favorite part."

### 6-10 ⚪ What the slot question asked

- [ ] Settled

> **6.4.3:** nine of the ten questionnaire respondents rated their understanding of the two slots at 4 or 5 out of 5

**Why it may mislead:** The question was whether they understood the slots *before their first interaction*. It measures how clear the briefing was, not understanding gained through play.

**Your answer:** *(Claude, from the files)* Confirmed in the form: "Before your first interaction with a character or the computer, did you understand what the two slots were for?" Add "before their first interaction" to the sentence.

### 6-11 🔴 When the tutorial sheet was written

- [ ] Settled

> **6.4.3:** After S12, the facilitator wrote the tutorial sheet described in Section 6.1.1
> **6.1.1:** from S03 onward, a tutorial sheet setting out its rules accompanied the explanation

**Why it may mislead:** S12 took place on 24 February. `Tutorial.pdf` was last saved on 23 February at 15:12, and your README says the set was printed that day. The first line of the HandCode sheet, for S04 (21 February), says the participant understood the system "after reading the tutorial".

**Question for you:** Was there an earlier version of the sheet? Was it used in S04, S09, S11, or S12? Section 6.4.3 presents the sheet as an answer to S12, so the order matters.

**Your answer:**

### 6-12 🔴 The tape used for Elara's toxicology report

- [ ] Settled

> **6.2.3:** Pairing the Forensics Laboratory tape (FL) with Elara's portrait or arrest report allowed participants to gather her toxicology report (E5R).

**Why it may mislead:** In the rehearsals the route was the Controlled Substances tape (CSU). The session logs record FL + PE twice, in S09 and S07, and it failed both times ("None", "Nope"). No log shows it accepted. The FL route belongs to the digital prototype.

**Question for you:** Replace FL with CSU in this sentence? B.1 already gives the CSU route.

**Your answer:** *(Claude, from the files)* Yes, replace FL with CSU. The rehearsal records show CSU + PE giving E5, and FL + PE failing.

---

## Chapter 7: System Design Architecture

### 7-01 🔴 The dialogue system "had not yet been designed"

- [ ] Settled

> **7.4.3:** Because the dialogue system had not yet been designed, the options were simply the evidence chosen and the intention pursued

**Why it may mislead:** The chapter's own table puts the first dialogue engine and logic chains at 8 March to 20 April, and interface design at 12 to 23 May. Section 8.5.3 says ordered chains with primary, ranged, and weak questions were in place by 12 May.

**Question for you:** Was this first iteration drawn before March, or was it simply not connected to the engine yet?

**Your answer:**

### 7-02 🟡 "Continually reconciled" or "not kept up to date"

- [ ] Settled

> **7.2.1:** as a working reference that was continually reconciled with the implementation
> **7.2.3:** It was not kept up to date afterward

**Why it may mislead:** The first is about the net and the second about the document derived from it, but a reader will see a contradiction. Section 7.5 repeats "continually reconciled" for the reference itself.

**Your answer:** *(Claude, from the files)* Your system design notes say the state-machine reference was not kept up to date and was abandoned once the base architecture existed in Unity. So "continually reconciled" in 7.5 is wrong for the reference. Your notes describe the net only as a base you could check during implementation.

Suggested for 7.2.1: "a working reference consulted during implementation". In 7.5, drop "was continually reconciled with the implementation".

### 7-03 🟡 Statecharts against Petri nets

- [ ] Settled

> **7.2.2:** Petri nets represent conditions as marked places, so the diagram stays legible without drawing every combination of states (Araújo & Roque, 2009).

**Why it may mislead:** Araújo and Roque make a milder claim, in one sentence and "in general". The same paper warns that Petri net diagrams also become hard to read as they grow. Statecharts were created partly to control this growth, through nesting and parallel states, so an examiner who knows them may object.

**Question for you:** Was part of the real reason simply that Petri nets already had published use in game design, or that you knew them better? That would be a fair thing to say.

**Your answer:** *(Claude, from the files)* Yes, there was a simpler reason, and your notes give it: a mind map was too limiting, your advisor suggested the Araújo and Roque article, and you did not look into the other notations.

Suggested: "Petri nets were adopted on the advisor's recommendation, after mind maps proved too limited; other notations were not tested."

### 7-04 🟡 Ink and Yarn Spinner as branching tools

- [ ] Settled

> **7.3.1:** Tools such as Ink, Yarn Spinner, and commercial dialogue assets are built around that branching model

**Why it may mislead:** No source is given, and both tools also support variables and conditional content. The narrower point, that none evaluates a two-item proposal out of the box, is safer and is what the argument needs. Check their current documentation.

**Your answer:**

### 7-05 🟡 Trade-offs "so that the evaluation can test them"

- [ ] Settled

> **7.3.3:** The design accepts five trade-offs, stated here so that the evaluation can test them.

**Why it may mislead:** Chapter 9 gives them one paragraph in the summary, and no questionnaire item was written for them. They were reflected on, not tested.

**Your answer:** *(Claude, from the files)* Confirmed: 9.10 gives the trade-offs one paragraph. Change "so that the evaluation can test them" to "so that the evaluation can reflect on them".

### 7-06 ⚪ A system for "any narrative"

- [ ] Settled

> **7.3:** it was designed as a general system that could serve any narrative built on the Two-Slot Epistemic Interaction System, not only this case

**Why it may mislead:** It has only been used with this case. As a design aim it is fine; as a property it is untested.

**Your answer:** *(Claude, from the files)* Your notes frame this as an aim: a system that can be configured later for other dialogue. Suggested: "it was designed so that it could serve other narratives..., although it has only been used with this case."

### 7-07 🟡 Reports redated to 26 October

- [ ] Settled

> **7.1.1:** Reports the player obtains through Miller, such as the trace analysis, the timing correlation, the crime pattern analysis, and Rico's statement, were redated to 26 October

**Why it may mislead:** The crime pattern analysis (F1) and Rico's statement (L1) already carry 26 October in the versions of 18 February, before the rehearsals. Only the trace analysis and the timing correlation (E7R) changed.

**Question for you:** Limit the sentence to those two reports?

**Your answer:** *(Claude, from the files)* Yes, limit it. In the 18 February PDFs, F1 and L1 are already dated 26 October, while TR-189-04 and E7R are still dated mid-October. Your note also lists F1, L1, and MEMO as redated, which may have happened before 18 February, after the unofficial rehearsal of 6 February.

Suggested: "The trace analysis and the timing correlation were redated to 26 October."

---

## Chapter 8: Digital Prototyping

### 8-01 🔴 Most of the data comes from a different build

- [ ] Settled

> **8:** the build used in the second playtesting phase
> **9:** This chapter reports how players engaged with the digital prototype described in Chapter 8.

**Why it may mislead:** Chapter 8 describes Build 2.7. Seven of the ten questionnaires and five of the eight main sessions used Builds 1.9 to 1.9.7, before the question ranking, the strength system, and more than 150 interactions were added. The second phase used Builds 2.4 to 2.6, so no session played 2.7 either. "The evaluated build" (8.5, 8.6) hides this.

**Question for you:** Which build did PT-06 and PT-07 play? Could the opening of Chapter 9 say that most sessions used earlier builds?

**Your answer:** *(Claude, partly answered)* Yes, the opening of Chapter 9 can say it: five of the eight main sessions and seven of the ten respondents used Builds 1.9 to 1.9.7. By 9.1.1, PT-06 and PT-07 also lacked the two fixes made for PT-08, so they did not play exactly the build in Chapter 8.

**Your answer (30 December):** PT-06 played Build 2.4, PT-07 Build 2.5, and PT-08 Build 2.6. The full list is in G.5 of ★ APPENDIX.

### 8-02 🔴 Can a weak question appear outside a chain?

- [ ] Settled

> **8.1.3:** Because weak questions exist only inside chains, patience is spent only when the player has committed to a line of reasoning and failed to support it.
> **8.5.3:** A chain can show its weak question on entry, so the author can respond to a near miss that would otherwise produce nothing.

**Why it may mislead:** If a weak question can appear on entry, choosing it may cost patience before the player is inside a chain. That would weaken the rule repeated in 4.2.3, 7.3.2, and 10.3.1: arguing badly costs, looking does not.

**Question for you:** Does an entry weak question cost patience?

**Your answer:** *(Claude, from the files)* Yes, it costs patience. In the Build 2.7 code, every weak question goes through `HandleWeak`, which reduces patience, including one shown on entry. This only happens on chains with `allowWeakQuestionOnEntryPoint` switched on; I did not find which chains have it. Your note 4.14 says patience is spent only inside an active chain, which the code does not fully match.

Suggested: "Patience is spent only when the player chooses a weak question, which appears inside a chain or, in some chains, at its entry." Check the same rule in 4.2.3, 7.3.2, and 10.3.1.

### 8-03 🔴 "Accepts every theory"

- [ ] Settled

> **8.2.4:** The accusation accepts every theory in Section 5.5.2 that the evidence can support
> **8.6:** The accusation lets the player commit to any theory the evidence can support

**Why it may mislead:** Two paragraphs after the first quote, the same section says the options do not cover every reasonable combination. In play, PT-06's defensible step 3 was refused. Appendix G.9 counts four of seven accusations where an intended pair was not accepted.

**Question for you:** Would "is designed to accept" be accurate?

**Your answer:** *(Claude, from the files)* Yes. Your narrative notes say the accusation options do not yet cover all the evidence a player can use. Use "is designed to accept" in 8.2.4 and "is designed to let the player commit" in 8.6.

### 8-04 🟡 The gesture players "carry across the whole precinct"

- [ ] Settled

> **8.1.2:** the player learns one gesture, equipping up to two items to express an intention, and carries it across the whole precinct

**Why it may mislead:** It states a design intention as something players do. Section 9.6.1 found the opposite: "In the world it broke."

**Your answer:** *(Claude, from the files)* 9.6.1 found that the gesture stayed inside the panels. Suggested: "the player is asked to learn one gesture... and to carry it across the whole precinct."

### 8-05 🟡 Flags as "the software realization of the Petri net"

- [ ] Settled

> **8.1.5:** The flag model is the software realization of the Petri net of Section 7.2.

**Why it may mislead:** Named true/false flags do not consume or produce tokens, which is what defines a Petri net in 7.2.2. The table below the sentence shows the differences, and Section 7.2 says "Petri net–inspired", which is safer.

**Your answer:** *(Claude, from the files)* Yes. Suggested: "The flag model is how the build implements the Petri net–inspired design of Section 7.2."

### 8-06 ⚪ Voice acting

- [ ] Settled

> **8.3.7:** voiced dialogue, and read-aloud reports are planned for future versions
> **9.6.3:** Comments praised the colors, ambience, and voice acting

**Why it may mislead:** A reader of Chapter 8 will think the build has no voices. The comment (PT-02 P2) is about the cutscenes, which Chapter 8 never says are voiced. If the voice is synthetic, it also belongs in X-02.

**Your answer:** *(Claude, from the files)* The build does have a voice: your environment notes say the intro video was voiced with ElevenLabs, so it is synthetic. Chapter 8 should say so, and keep "voiced dialogue" as future work for in-game lines. It also belongs in the AI declaration (X-02).

### 8-07 🔴 Music credited in the game

- [ ] Settled

> **8.1.7:** each credited in the game's credits

**Why it may mislead:** The credits in Build 2.7 are still placeholder text and name no music.

**Question for you:** Update the credits before submission, or change the sentence?

**Your answer:** *(Claude, from the files)* The `Ending_Sequence` scene still holds filler credits from an invented studio. Your notes say you will replace them before finishing the thesis. Update the credits with the music, or change the sentence until you do.

---

## Chapter 9: Playtesting and Evaluation

### 9-01 🔴 PT-06 "deserved" the ending

- [ ] Settled

> **9.6.2:** They rated F-Q17 at 6 and said they deserved the ending
> **9.9:** PT-06 accepted their dismissal as deserved
> **10.3.1:** the PT-06 pair accepted a dismissal as deserved

**Why it may mislead:** Your note reads: "They still said they had a lot of fun, and still made it so they would see the ending since they deserved it." That seems to mean *you* let them see the ending because they had earned it, not that they said the dismissal was fair. If so, three passages rest on a misreading, including evidence for criterion 4. The F-Q17 rating of 6 is correct either way.

**Question for you:** What did you mean by that note? Did they say anything about the dismissal being fair?

**Your answer:**

### 9-02 🔴 "Met Kae's refusal"

- [ ] Settled

> **9.10:** The confession worked as a trap in every session that reached it: players doubted it, met Kae's refusal, and still accepted it
> **9.6.2:** Players doubted it, tried to test it, and met the refusal that leaves the decision to them

**Why it may mislead:** The build did not contain the refusal. According to 9.1.5, you told PT-01 and PT-04 what Kae would have said. PT-05 got a weak question. PT-07 did not challenge the confession at all (9.6.2). So the full sequence happened in at most two of four sessions, and there it was spoken by the author.

**Your answer:** *(Claude, from the files)* The summary overstates it. Four sessions obtained the confession (PT-01, PT-04, PT-05, PT-07), and you spoke the refusal only in PT-01 and PT-04.

Suggested for 9.10: "In all four sessions that reached it, players accepted the confession, some after doubting it; the refusal was supplied by the author in two, because the build did not yet contain it."

### 9-03 🔴 "Not through credulity"

- [ ] Settled

> **9.6.2:** The record does not support reading this as players trusting the wrong witness.
> **9.6.2:** So the false confession works as Section 5.5.3 intended, but not through credulity.

**Why it may mislead:** Your PT-04 conclusion says that the confession, together with not being able to question him on his lies, "led them to believe his false confession". In the same session P2 argued that the confession was enough to convict, and PT-07 never challenged it.

**Question for you:** Can you say this for all four sessions, or is it mixed?

**Your answer:** *(Claude, from the files)* No, it is mixed. Your PT-04 conclusion says the confession, and not being able to question Kae on his lies, led them to believe it. PT-07 never challenged it.

Suggested: "The record does not show a single way of accepting it: some players doubted it first, one did not challenge it, and in PT-04 it led the pair to believe him."

### 9-04 🔴 Random play was rewarded at the terminal

- [ ] Settled

> **9.6.1:** The two-slot grammar did not reward random play.
> **9.9:** random pairing produced almost nothing (PT-08)
> **10.5:** random pairing was not rewarded

**Why it may mislead:** The same paragraph in 9.6.1 says PT-02, PT-04, PT-06, and PT-07 tested every tape against every item. The next table says three of them got the August complaint, which the accusation requires, that way. The terminal uses the same two slots. The claim rests on one disengaged session, PT-08, and holds only for dialogue.

**Your answer:** *(Claude, from the files)* Confirmed: the claim holds for dialogue only, and rests on PT-08.

Suggested: "In dialogue, random pairing was not rewarded (PT-08); at the terminal, exhaustive testing was." Apply the same limit in 9.9 and 10.5.

### 9-05 🔴 The second phase as "more their own"

- [ ] Settled

> **9.4:** The second-phase respondents rated refusals as fairer and the interpretation as more their own

**Why it may mislead:** It is true of F-Q18 and F-Q20. It is not true of the other two items about ownership. F-Q12 ("my own reasoning") fell slightly, from 5.9 to 5.7, and is missing from the table. F-Q13 ("searching for the combination the game expected") got worse, from 3.9 to 4.7; it is in the table, but the text does not mention it. That rise came after 150 new pairs were added. With three respondents, none of this is firm.

**Your answer:** *(Claude, from the files)* Confirmed from the responses: F-Q12 averages 5.9 then 5.7, and F-Q13 averages 3.9 then 4.7.

Suggested: "The second-phase respondents rated refusals as fairer and felt more responsible for the evidence (F-Q18, F-Q20), but did not rate the reasoning as more their own (F-Q12), and reported more searching for the expected combination (F-Q13)."

### 9-06 🔴 What F-Q13 measures

- [ ] Settled

> **9.6.1:** That is the experience F-Q13 measures: a player who has formed a hypothesis and cannot express it, not a player guessing without one.

**Why it may mislead:** The item reads: "I felt I was searching for the combination the game expected rather than testing my own explanation." Agreeing with it means the player was *not* testing their own explanation, which is close to the opposite. Five of ten agreed. Section 9.9 uses the kinder reading to conclude that criterion 1 does not count against the proposition.

**Question for you:** Did respondents tell you what they meant? If not, the item should be taken at its wording and your reading offered as one possibility.

**Your answer:**

### 9-07 🔴 "Every answer that named something"

- [ ] Settled

> **9.6.1:** Every answer that named something corresponds to a pair the build failed to recognize
> **10.1.2:** Every answer to what players had wanted to pursue but could not corresponds to a pair the build did not recognize

**Why it may mislead:** Five answers are listed. PT-01 also named something, "The spent bullet and Elara's reaction to it", and is left out without comment. PT-05's second point, linking Elara's wandering to the anonymous call, is a theory the case never authored rather than one missing pair.

**Your answer:** *(Claude, from the files)* Six respondents named something, and five are listed. PT-01's spent bullet is the missing one.

Suggested: "Five of the six answers that named something correspond to pairs the build failed to recognize; PT-01 named the spent bullet and Elara's reaction to it." Call PT-05's anonymous call a theory the case never authored. Make the same change in 10.1.2.

### 9-08 🔴 The dream: could players find it?

- [ ] Settled

> **9.6.2:** Invited by a suspect and equipped with the means, no player in those five sessions chose to enter

**Why it may mislead:** "Chose" assumes players knew it was possible. PT-04 P1, from one of those five sessions, answered F-Q29: "I wish the possibility of us finding and testing the moon drug on the detective was easier to find." The chapter does not report this. It suggests an onboarding problem (type B), while the finding is classed as type C. Section 10.2.1 does mention that some players did not think it was implemented.

PT-03's answer to F-Q11 is also missing: he did not enter the dream this time, but wrote that, from his rehearsal session, he understood an entity takes over the user's body.

**Your answer:** *(Claude, from the files)* Not all of them knew how. PT-04 P1 wrote that the option should be easier to find, and your rehearsal notes also name missing affordances as a possible cause. PT-03's F-Q11 answer is confirmed too.

Suggested: replace "no player in those five sessions chose to enter" with "none of the five sessions entered, although at least one player had not found how". Report it as partly type B.

### 9-09 🔴 A quote cut before the criticism

- [ ] Settled

> **9.6.2:** "The two characters and their stories feel real" (PT-05)

**Why it may mislead:** The full sentence continues: "(even though the dialogues still feel like AI)". The cut turns a mixed comment into praise, on the topic most relevant to a dialogue-based game. The criticism does not appear anywhere in the chapter. This is the easiest one for an examiner to find once the responses are in the appendix.

**Your answer:** *(Claude, from the files)* Confirmed in the responses. Quote it in full: "The two characters and their stories feel real (even though the dialogues still feel like AI)" (PT-05).

### 9-10 🔴 A "minor spoiler" before the questionnaire

- [ ] Settled

> **9.8:** It was completed after play and after an informal debrief

**Why it may mislead:** PT-06 P1 begins the F-Q7 answer with "Before the minor spoiler I thought that…". So at least one respondent learned something about the solution before answering what they thought happened. The limitation mentions the debrief but not that it could reveal the case.

**Question for you:** What was the spoiler, and did you discuss the solution with others before they answered? It affects F-Q7, F-Q8, F-Q12, and F-Q15.

**Your answer:**

### 9-11 🟡 Results without the least engaged pair

- [ ] Settled

> **9.4:** All ten respondents would play again (F-Q28).

**Why it may mislead:** The PT-08 pair, the only ones who lost interest, were not asked to answer. Section 9.1.3 says so, but 9.4 and the sample limitation in 9.8 do not. Every positive result (play again, absorption, style) leaves out the two people most likely to disagree.

**Your answer:** *(Claude, from the files)* Confirmed: 9.1.3 says the PT-08 pair were not asked. Add to 9.4 and the sample limitation in 9.8: "The PT-08 pair, the only players who lost interest, did not answer."

### 9-12 🟡 Fairness in the second phase

- [ ] Settled

> **9.9:** refusals felt fairer in the second phase (F-Q17)

**Why it may mislead:** This is three respondents, two of them from the same pair (scores 6, 6, 5). Section 9.4 warns that such comparisons only show directions; here the warning is gone and the result counts as evidence for criterion 5.

**Your answer:** *(Claude, from the files)* Confirmed: the scores are 6 and 6 (PT-06) and 5 (PT-07). Suggested for 9.9: "refusals were rated fairer by the three second-phase respondents, two of them one pair (F-Q17), which shows a direction only."

### 9-13 🟡 Tags that were rarely or never used

- [ ] Settled

> **9.1.4:** The tags most used here are ISSUE (a problem affecting play), COMBINATION […] and ABDUCTION, DEDUCTION, and INDUCTION for the participant's reasoning

**Why it may mislead:** In the main-session notes, ABDUCTION appears seven times and DEDUCTION twice. INDUCTION is never used as a tag. PT-01, PT-03, PT-07, and PT-08 have none of the three. The induction example in 9.6.2 comes from an untagged line.

**Question for you:** Were these tags added during play or later?

**Your answer:**

### 9-14 🟡 Three sources that overlap

- [ ] Settled

> **9.1.4:** Each set of notes ends with the participant's theory in their own words

**Why it may mislead:** Those theories are the F-Q7 answers copied into the notes, typos included. The notes also contain sections written later from the logs. So when the text "triangulates" the three sources, the notes are not fully independent of the other two, and "written during play" covers only part of them.

**Your answer:** *(Claude, from the files)* Confirmed: the theories match the F-Q7 answers word for word, and the notes have sections written from the logs.

Suggested for 9.1.4: "Each set of notes was later completed with the participant's F-Q7 answer and a summary from the log, so the three sources are not fully independent."

### 9-15 🟡 Inquiry and Confrontation in the second phase

- [ ] Settled

> **9.6.1:** Neither engaged second-phase session showed the first phase's confusion

**Why it may mislead:** Your PT-06 notes say that, as in other sessions, they asked many inquiries, "never really switching to the confrontation mode". The logs count 15 of 22 conversations ending in Confrontation. Both may be true at different points, but the chapter gives only the log figure.

**Your answer:** *(Claude, from the files)* Both are true, at different times. The log shows that of the first nine suspect conversations in PT-06, six ended in Inquiry; of the last thirteen, twelve ended in Confrontation.

Suggested: "PT-06 stayed mostly in Inquiry early on and moved to Confrontation later."

### 9-16 🟡 Help close to PT-07's confession

- [ ] Settled

> **9.6.2:** in PT-07, the confession came 47 minutes after the trace analysis

**Why it may mislead:** The interval is offered as a sign that the new strength system made the confession less easy. Your notes, right after "He was able to get Kae's Confession", record that you had to supply E4R + E4-TRACE. Section 9.6.2 says the confession is reached through exactly that evidence.

**Question for you:** Did the pair you supplied trigger the confession? If so, this section should say it.

**Your answer:** *(Claude, from the files)* Yes, say it. The last question in that conversation with Kae was E4-TRACE + E4R, the pair your notes say you helped with, and the confession tape was logged about 100 seconds later.

Suggested addition to 9.6.2: "In PT-07, the author pointed to the pair of the last question before the confession (E4-TRACE + E4R)." The 47-minute interval should not be read as unaided.

### 9-17 🟡 A PT-05 intervention that is not in the notes

- [ ] Settled

> **9.1.5:** Content-gap interventions followed Kae's confession in three sessions (PT-01, PT-04, PT-05)

**Why it may mislead:** The section says it covers every intervention *tagged in the notes*. PT-05's notes tag two: check the table, and talk to Buckley. Neither is about the confession.

**Question for you:** Did it happen without being noted? Appendix G.8 lists it too.

**Your answer:**

### 9-18 🟡 When the music was fixed

- [ ] Settled

> **9.1.1:** Within the first phase, the one change that affected play was a fix after PT-01: the music had looped

**Why it may mislead:** The commit that stops tracks from looping is dated 31 October (`af2680a`), after PT-05 on 28 October. Either the fix was in the builds before it was committed, or PT-02 to PT-05 also heard looping music, and the F-Q21 caveat in 9.5 covers the wrong sessions.

**Your answer (30 December):** The fix was already in the build PT-02 played (Build 1.9.1), and was committed later.

### 9-19 🟡 What the 150 new interactions were for

- [ ] Settled

> **9.2:** More than 150 pair interactions and alibi chains for both suspects targeted the pairs players had tried and the build had missed (Appendix X).

**Why it may mislead:** The first-phase notes tag 77 combinations, with repeats. The git history shows the interactions were created with a batch-generation tool, and they include Miller. Many were probably written ahead of need, which is good practice but not what the sentence says.

**Your answer:** *(Claude, from the files)* The history shows a batch-generation tool and interactions for Elara, Kae, and Miller.

Suggested (count corrected on 30 December from the editor script, which creates 149): "About 150 interactions for Elara, Kae, and Miller, and alibi chains for both suspects, were added, including pairs players had tried and the build had missed."

### 9-20 🟡 How PT-06's first accusation ended

- [ ] Settled

> **9.6.2:** They left to investigate further.

**Why it may mislead:** It reads as a free choice. The log summary in your notes says this confrontation "ended in patience depletion", and the table in 9.3 gives Miller one depletion. Your handwritten part says they left. It matters because it changes how much the refused pair cost them.

**Your answer:** *(Claude, from the files)* The log confirms both halves: Miller's patience ran out during that accusation, which closed it, and the pair then went back to investigate. The table in 9.3 is right.

Suggested: replace "They left to investigate further" with "Miller's patience ran out, and they went back to investigate."

### 9-21 🟡 The PT-08 save

- [ ] Settled

> **9.6.1:** the save lock worked as intended (Section 8.1.8): PT-08's save stayed on the forced sequence, so reloading could not undo the dismissal

**Why it may mislead:** Your notes describe a problem: you tried to get them back into the game, "but the save was stuck on the forced sequence". Section 8.1.8 locks saving when the player enters the ending, and the table in 9.3 says this save missed its last two flags.

**Question for you:** Intended behavior or a bug that happened to have the right effect?

**Your answer:** *(Claude, partly answered)* The lock itself is deliberate: the code locks saving as soon as any ending triggers, including a dismissal, which would also explain the two flags missing from the final save.

**Still needs you:** did you mean for a player to be unable to recover from a forced dismissal?

### 9-22 🟡 Which Pereira and Roque paper

- [ ] Settled

> **9:** the Participation-Centered Model of Pereira and Roque (2012), which approaches game design at three operational levels

**Why it may mislead:** The PDF in your references folder is named "(2012)", but it is the paper from the *Proceedings of DiGRA 2013*, and that is where the three operational levels are set out. Your bibliography note already asks this.

**Your answer:** *(Claude, from the files)* Not an error. `★ CITATION CHECK.md` (Y10) found that both the 2012 and 2013 papers are in your folder, and both set out the three levels. Keep one, or cite both. Chapter 3 cites 2013.

### 9-23 ⚪ Your new sentence in 9.1.6

- [ ] Settled

> **9.1.6:** Unlike the rehearsals (Section 6.4.1), the playtests were not analyzed thematically

**Why it may mislead:** The sentence itself is accurate. It now sits between "(Table X)" and the table, so the table looks as if it belongs to it. It would read better after the table. The AI sentence that used to follow is gone (X-02), and the bibliography still lists Braun and Clarke as cited in 9.1.6.

**Your answer:** *(Claude, from the files)* Move the sentence below the table. `★ BIBLIOGRAPHY.md` also still lists Braun and Clarke (2006) as cited in 9.1.6, which no longer cites them.

### 9-24 ⚪ "Adapt constructs of the Player Experience Inventory"

- [ ] Settled

> **9.1.6:** Most items adapt constructs of the Player Experience Inventory (Vanden Abeele et al., 2020)

**Why it may mislead:** A reader may assume the questionnaire inherits the inventory's validation. The items were reworded and mixed with your own, so it does not. One clause would settle it.

**Your answer:** *(Claude, from the files)* Suggested addition: "...(Vanden Abeele et al., 2020), reworded for this study, so the inventory's validation does not carry over."

### 9-25 ⚪ ET-01's folder

- [ ] Settled

> **9.6.2:** collected her arrest report, medical record, toxicology and lab reports, and portrait

**Why it may mislead:** The notes list E3R, ARE, E4R, E13R, E15R, and PE. Elara's toxicology report (E5R) is not among them.

**Your answer:** *(Claude, from the files)* Confirmed: E5R is not in ET-01's folder. Suggested: "collected her arrest report, portrait, medical record, the lab reports on her medication and the vials, and the clothing record."

### 9-26 ⚪ "Some regretted it"

- [ ] Settled

> **9.6.2:** Some regretted it afterwards

**Why it may mislead:** One person is quoted, PT-02 P2. If PT-04 P1's comment (9-08) is the second, it should be cited.

**Your answer:** *(Claude, from the files)* PT-04 P1's F-Q29 comment is about the dream being hard to find, not about regret. Change "Some regretted it" to "One regretted it".

---

## Chapter 10: Discussion and Implications

Flags X-01, X-03, 9-01, 9-04, and 9-07 also affect this chapter.

### 10-01 🔴 "Three results point the same way"

- [ ] Settled

> **10.1.1:** Three results point the same way.

**Why it may mislead:** The three favorable results are listed, and the unfavorable one is not. Half the respondents agreed that they were searching for the combination the game expected (F-Q13). Chapter 10 never mentions that item, although it answers RQ1.

**Your answer:** *(Claude, from the files)* Confirmed: five of ten agreed with F-Q13.

Suggested, after the three results: "Against them, half the respondents agreed that they were searching for the combination the game expected (F-Q13)."

### 10-02 🔴 Who the penalty hits

- [ ] Settled

> **10.3.1:** it does so most often to the players who reason furthest, because they are the ones who reach the edge of the authored content

**Why it may mislead:** The table in 9.3 does not show this. PT-07 and PT-04 set the most flags (78 and 64) and had three patience depletions each, the fewest of the engaged sessions. PT-01 and PT-03, with the fewest flags of those sessions (50 and 51), had four. It is a reasonable argument, but it is written as an observation.

**Your answer:** *(Claude, from the files)* The table does not show it. PT-07 and PT-04 set the most flags and had three depletions each, while PT-01 and PT-03 had four. State it as an expectation.

Suggested: "and it is likely to do so to players who reason furthest, although these sessions do not show it."

### 10-03 🟡 Three rehearsals against none

- [ ] Settled

> **10.4:** Elara's challenge was the same in both settings, and it was accepted in three rehearsals and in none of the playtests that reached it.

**Why it may mislead:** Section 6.4.5 also records rehearsals where the challenge was refused or dismissed (S03, S06, S12). The comparison is at least three of six against none of five, which is less dramatic than it sounds. "The same" is also doubtful, since one was improvised by a person and the other was a written line.

**Your answer:** *(Claude, from the files)* Confirmed from 6.4.5: the challenge led to the dream in S02, S07, and S11, and was declined or dismissed in S03, S06, and S12.

Suggested: "A similar challenge was accepted in three of six rehearsal sessions and in none of the five playtests that reached it."

### 10-04 🟡 What the facilitator's answers did

- [ ] Settled

> **10.4:** Apart from the errors listed above, these answers filled gaps in the materials rather than steering the participants' theories.

**Why it may mislead:** The same paragraph says the facilitator's behavior was not carefully recorded, so this cannot be shown. Section 6.3.1 says you helped participants rephrase questions and pointed out what they could use.

**Your answer:** *(Claude, from the files)* It did sometimes steer. Your rehearsal notes say you intervened a lot more to help people think of better questions, and 6.3.1 says you helped rephrase them.

Suggested: "These answers mostly filled gaps in the materials, but the facilitator also helped participants shape their questions (Section 6.3.1), and how far this steered them was not recorded."

### 10-05 🟡 The build "applied the same rules throughout"

- [ ] Settled

> **10.4:** within a session it applied the same rules throughout, and it did not adjust them to the player in front of it

**Why it may mislead:** The build did not adjust, but you did: translation interventions in five sessions, Elara's patience restored in PT-02, and reloads after two deaths. The contrast with the facilitator is less clean than the paragraph suggests.

**Your answer:** *(Claude, from the files)* Confirmed by 9.1.5: translation interventions and reloads were part of the playtests.

Suggested: "The build applied the same rules throughout and did not adjust them to the player, although the author stepped in where it failed (Section 9.1.5)."

### 10-06 🟡 "Shifted part of the work of deduction"

- [ ] Settled

> **10.8:** The prototype shifted part of the work of deduction from the game to the player.

**Why it may mislead:** "Shifted" implies a comparison, and Section 10.7 says there was none. Section 10.1 uses the careful version ("suggests that this shift is possible"). The summary is what many people will read first.

**Your answer:** *(Claude, from the files)* Yes, soften it to match 10.1 and 10.7: "The results suggest the prototype can shift part of the work of deduction from the game to the player."

### 10-07 ⚪ Stang (2013)

- [x] Settled

> **10.1.2:** A digital system can respond only to the inputs it was designed to recognize (Stang, 2013)

**Why it may mislead:** Your bibliography now gives 2019. Section 5.5.1 has a similar mismatch: it cites Worthen (2019), and the bibliography says 2024.

**Your answer:** *(Claude, already fixed)* Fixed. 10.1.2 now cites Stang (2019), and 5.5.1 cites Worthen (2024).
