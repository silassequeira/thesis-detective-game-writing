
> What were the changes in the prototype made based on the feedback from playtesting in each phase.  
## Early Playtesting Phase - Diffs from September ‎27 to October 22

> ET - Build 1.5 to ET - Build 1.6

These were the changes that were made before the start of the first phase, based on the feedback from the Early Playtesting Phase: 

1. Case Content, Evidence & World Interactions

- **Locked Room ("Mirror Lake") Case Reports (`ccca96a`, Sept 29)**: Imported multi-page forensic and witness reports (`456-19-872_MIRROR_LAKE-OVERVIEW`, `MISSING PERSON INCIDENT REPORT`, `SUPPLEMENTAL INVESTIGATIVE MEMORANDUM`, `WELFARE-CHECK REPORT`, and witness statements from Rosa and Walter). Updated `Evidence_CASE-19` and `Evidence_CASE-47` page counts (`5234017`, Oct 19).
- **Miller Evidence Requests (`17f57ef`, `5234017`, Oct 19)**: Added special interaction assets and slip events allowing the player to request specific evidence from Miller (`REQUEST_MILLER_KEYS`, `REQUEST_MILLER_MAP`, `REQUEST_MILLER_N1`, `REQUEST_MILLER_E20R`, `REQUEST_MILLER_E4-TRACE`, `REQUEST_MILLER_E7`, `REQUEST_MILLER_F1`, `REQUEST_MILLER_L1`, `REQUEST_MILLER_LDN`, `REQUEST_MILLER_PE`, `REQUEST_MILLER_PK`). Also added combination interactions (`MILLER_AI_AV`, `MILLER_AI_E15`).
- **Environmental & NPC Interactions (`8c7a3a1`, `aa719be`, `6de74fb`, `a1c0073`)**:
    - Added **Buckley** as a world object (`WorldObject_Buckley`) with greeting actions (`Action_Greeting_Buckley`).
    - Added interactive toilet actions (`Action_Toilet_Flush`, `Action_Toilet_Piss`) and bathroom key actions (`Action_Bathrooom_KEYS`), and updated the bathroom door label to `"Force Door Open"`.
    - Rewrote Kae's evidence interaction lines (`6de74fb`, Oct 11) and Elara's dialogue assets (`bf6536c`, Oct 8) for improved emotional depth and consistency.

---

2. Narrative Systems, Patience & Suppression Logic

- **Flag Narrative Manager (`ece12b4`, Oct 15)**: Created `FlagNarrativeManager` and `FlagNarrativeRule` to automatically trigger narrative dialogue sequences when specific game flags are set (e.g., `FlagNarrativeRule_E14R_ACQUIRED` triggering `NarrativeDialogue_E14_SEQUENCE`).
- **Deferred Slip Events (`ece12b4`, Oct 15)**: Updated `EvidenceIDRetriever` and `DialogueUI` so slip events wait until a character finishes their response before firing.
- **Patience Depletion & Warning Chains (`c7be4e0`, `fc62525`, Oct 9–12)**:
    - Refactored `PatienceCooldownHandler` to track patience depletions and warning limits rather than just restores.
    - Added warning chains (`MILLER_WARNING`, `MILLER_WARNING_ELARA`, `MILLER_WARNING_KAE`, `MILLER_TIME_WARNING`, `MILLER_CONFRONTATION_FAIL`) and low-patience dialogues for Kae and Miller.
- **Narrative Suppression Database (`0b9dd16`, `a64bcfb`, Oct 19)**: Refactored narrative suppression into a centralized `NarrativeSuppressionDatabase` and `NarrativeSuppressionManager`, adding interaction-level suppression rules (`MILLER_CONFRONTATION_FAIL`, `MILLER_KEYS_AVAILABLE`).
- **Chain & Reset Fixes (`6abd407`, `ef2901c`, `2114993`, `6bdbdba`, `bd3e005`)**: Added weak questions and responses across Elara and Kae's logic chains, introduced `Chain_CHAIN_ELARA_BLACKOUT_CONFRONTATION`, fixed `ChainResetPackage` assets, and organized dialogue slips into dedicated `Interaction Slips` and `Requests` folders.

---

3. Camera, UI & Audio Enhancements

- **Isometric Camera Framing (`bf6536c`, `ece12b4`, Oct 8–15)**: Enhanced `IsometricCamera` to support interaction framing and zooming during conversations (`DialogueUI` chain zoom).
- **Read Mode & Archive UI (`78f0dab`, `bf6536c`, `8c7a3a1`, `ccca96a`)**:
    - Added evidence cycling directly inside `ReadModeController` (`ReadMode.uxml` / `ReadMode.uss`).
    - Added double-click functionality on evidence cards (`EvidenceCardFactory`, `GlobalUIInputHandler`) to quickly open them in Read Mode.
    - Allowed closing the `DialoguePanel` directly from character responses rather than only via detective questions.
    - Fixed layout and styling bugs in `ArchiveUI` and improved speech bubble formatting in `DialoguePanel.uss`.
- **Audio Cue Overhaul (`7a3cd8f`, `75ff8cc`, Oct 19)**: Introduced `MusicCueDatabase` to centralize music cues, removed unused tracks, rebalanced cue volumes, and added 13 new event-driven cues (such as `CUE_ELARA_DREAM`, `CUE_KAE_CONFESSION`, `CUE_MILLER_ANGRY_SEQUENCE`, and ending-specific cues).

---

4. Developer Tooling, Playtesting & LLM Context Scripts

- **Playtest Logger (`ccca96a`, Sept 29)**: Implemented `PlaytestLogger.cs` to record player behavior and narrative progression during playtests.
- **LLM Context Extractors & Shell Scripts (`bf6536c`, `aa719be`, `fc62525`, `b26dc72`, `17f57ef`)**:
    - Created `EvidenceInteractionExtractor.cs` and `SuppressionRuleExtractor.cs` to export Unity ScriptableObject data into readable text files (`*_LLM_Context.txt`).
    - Added bash scripts (`gather_context.sh`, `gather_depth2.sh`) and Aider automation scripts (`aider-fix.sh`, `aider-queue.sh`, `aider-verify.sh`, `audit-ui-bindings.sh`) to index C# scripts, UXML bindings, and dependencies for AI-assisted workflows.
    - Enhanced `ControlStateDebugger` with emergency unlock functionality and extra logging.



## First Playtesting Phase - Diffs from October 22 to November 17

> PT - Build 1.7 to PT - Build 2.0

These were the changes that were made before the start of the second phase, based on the feedback from the First Playtesting Phase: 

1. Dialogue Hierarchy, Character Strength & Logic Chain Mechanics

- **9-Tier Dialogue Priority Hierarchy (`ea2e382`, `c50f9bb`, `6ee11e9`, `9787887`, Nov 3–4)**:
    - Refactored `CombinationEvaluator`, `LogicChainDatabase`, and `DialogueNodeData` so detective questions follow a strict 9-level priority order (_Resume -> Combination Primary -> Combination Ranged -> Single Primary/Ranged -> Narrative -> Zero-Trigger Interactions -> Combination Interactions -> Single Interactions -> Weak Questions_).
    - Added `hideWhileInChain`, `isConsumable`, `doesNotAdvanceChain`, and in-chain escape actions in `DialogueUI`.
- **Character Strength System (`5d3bc99`, `b0fc742`, Nov 9)**:
    - Replaced static `strengthThreshold` values with a dynamic `strengthContribution` system tracked in `CharacterKnowledgeLog` and persisted in `SaveData`.
    - Integrated strength thresholds into `FlagNarrativeManager` and `FlagNarrativeRule` to trigger key story sequences (such as `FlagNarrativeRule_CONFESSION`, `E14R_ACQUIRED`, and `OBTANING_F1_EVENT_TIME`).
- **Massive Combination Interaction Expansion (`30f9ef0`, `93c5bb6`, `841f72e`, `b62c8c9`, Nov 4–8)**:
    - Built a batch-generation editor tool (`CreateNewEvidenceInteractions.cs`) and generated **over 150 two-evidence combination interactions** across Elara, Kae, and Miller (e.g., `ELARA_E1_E2`, `KAE_CONF_TAPE_L1`, `MILLER_X4_N1`, `REQUEST_MILLER_F1_USING_L1`).
- **Alibi Chains & Buckley Hints (`af2680a`, `42e3838`, Oct 31 & Nov 16)**:
    - Added `Chain_CHAIN_ELARA_ALIBI` and `Chain_CHAIN_KAE_ALIBI`.
    - Added help interactions for Officer Buckley (`Action_Help_Lost_Buckley`, `Action_Help_Suspects_Buckley`).

---

2. 3D Character Models, Animations & Scene Polish

- **Final Rigged Character Models (`5b5f339`, `42e3838`, Nov 11–16)**:
    - Replaced placeholder meshes in `GeometryAttempt` and `Ending_Sequence` with textured Mixamo models for all main characters: **Elara** (`WindbreakerChar_Mixamo`), **Kae** (`SkeletonChar_Mixamo`), **Miller** (`NavySuitChar_Mixamo`), **Julian** (`Detective_Model_Mixamo`), and **Buckley** (`PoliceOfficer_Mixamo`).
- **Fall Sequence & Lighting Optimization (`b1e9941`, `3f68b59`, `113ec33`, `12af61c`, Nov 6–16)**:
    - Refined `FallSequenceController`, `LockedRoomSequenceController`, and `PlayerController` during fall animations.
    - Re-baked `GeometryAttempt` lightmaps (`LightingData.asset`) and tuned `InteractableProximityOutline` detection radii and outline layer indices (`20acd11`).

---

3. Audio System Overhaul & New Soundtrack

- **Flag-Driven SFX System (`5b5f339`, `33b1161`, Nov 11)**:
    - Revamped `SFXDatabase` and `SFXManager` to support flag-driven sound effects and universal slip event variants.
    - Added 12 new foley and environmental SFX assets (`computerstart`, `key`, `openingdoor` 1–3, `pickup`, `pickup_paper`, `rattlinglockeddoor`, `tapeeject`, `taperecording`, `toiletflush`).
- **Music Manager & Jazz Track Curation (`af2680a`, `b62c8c9`, `d0c2f4c`, `2ed778f`, Oct 31 – Nov 6)**:
    - Updated `MusicManager` so tracks stop naturally rather than looping indefinitely, and added pause/resume support tied to `PauseMenuController` and `SettingsPanelController`.
    - Added new jazz/noir tracks (_"Moon Dreams"_, _"Strange Fruit"_, _"Here's That Rainy Day"_, _"When I Fall In Love"_, _"Solitude"_, _"A Flower Is A Lovesome Thing"_, _"Alone Together"_, and _"Ambience Menus"_) alongside 7 new narrative cues (`CUE_MENUS`, `CUE_TIME_WARNING`, `CUE_ELARA_GUN_REACTION`, `CUE_ELARA_SLEEPWALKING`, `CUE_FINANCIAL_ISSUES`, `CUE_KAE_CRIMINAL`, `CUE_TWO_SHAPES_THEORY`).

---

4. Save System Completeness & UI/UX Polish

- **Deep State Serialization (`4e506fe`, `274fce9`, Nov 2–6)**:
    - Expanded `SaveData` and `SaveManager` to serialize and restore `CharacterKnowledgeLog` states, `PatienceCooldownHandler` timers, `EvidenceIDRetriever` interaction histories, seen/pending evidence lists, equipped `SlotManager` items, and consumable world actions.
    - Locked saving during ending sequences to prevent state corruption.
- **UI Controls, Tooltips & Cursors (`74b6ea7`, `0db880c`, `df7606d`, `f52e7e2`, `ec3e19e`, `91c71a9`, Nov 2–16)**:
    - Added `EvidenceTooltip.cs` for hovering over evidence cards.
    - Implemented custom interactive `Click.png` cursors for the conversation stream in `DialogueUI`.
    - Added Escape-key text edit cancellation (`ArchiveUI`, `InspectModeController`, `InventoryPanelController`), HUD slot drag-capture (`FreeRoamQuickMenuController`), unequipping on drop (`DragGhostHandler`), and a shortcut toggle view in the Inventory panel.

---

5. Build Pipeline & Context Extraction Tooling

- **Build Configuration (`af2680a`, Oct 31)**: Added `Windows` and `macOS` Build Profiles and `BuildZipperSettings.asset` for automated build packaging.
- **Editor Extractors & Code Mapping (`cdd2f8d`, `865acd8`, `376a111`, `5b5f339`, Oct 31 – Nov 11)**:
    
    - Built `NarrativeDialogueExtractor`, `NarrativeFlagRuleExtractor`, `SlipEventExtractor`, `WorldObjectExtractor`, and `SceneContextExporter` (organized under `Assets/Editor/Extractors/`).
    - Created `unity_code_map.sh` and `unity_script_tree.sh` to generate full codebase maps (`code_map.txt`, `script_tree.txt`), and archived unused scenes (`Attempt_2`, `Intro`, `Test_Scene`) into `Unused Scenes`.

---

## Second Playtesting Phase - Diffs from **November 17** to **November 18**

> This was the last phase of playtesting, where the playtesters from this phase experienced the last design changes iteration mentioned in the previous phase, meaning that it was the most stable most polished phase of the prototype. 