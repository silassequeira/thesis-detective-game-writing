<!-- Scene context dump. Simple fields (number/bool/string/enum/vector/mask) that are NOT listed equal the
component's default (field initializer / Reset, as when freshly added) - Diff/Signal modes. References and non-empty
arrays are always listed. Unwired (null) refs are summarized at the end, not inline. [...] = omitted on purpose. -->
_Mode: SignalOnly | walked: 19 | collapsed: 4 | custom scripts: 20 | missing scripts: 0 | unexpected nulls: 4 | expected nulls: 0 | referenced assets: 71_

# SCENE: MainMenu   (Assets/Scenes/MainMenu.unity)

- **GameManagers_Persistent**  tag:GameController
  - **PersistentRoot** (Assets/Scripts/Core/PersistentRoot.cs)
  - **DevModeGate** (Assets/Scripts/Debug/DevModeGate.cs)
    - `Password Sha 256` = "8da14e7ea28ecf512984e118857d22292cb0b42936b4a6b2c80c4c96f6c52f82"
    - `Allowed Scene Name` = ""
    - `Enforce In Editor And Dev Builds` = true
    - `Message Seconds` = 5
  - **NarrativeStateManager**
    - **NarrativeStateManager** (Assets/Scripts/Narrative/NarrativeStateManager.cs)
  - **EvidenceStateManager**
    - **EvidenceStateManager** (Assets/Scripts/Evidence/EvidenceStateManager.cs)
      - `All Evidence` [61] -> EvidenceData refs [...]
  - **EvidenceFolderManager**
    - **EvidenceFolderManager** (Assets/Scripts/Evidence/EvidenceFolderManager.cs)
      - `Starter Folders` [1]: **StarterFolder** `Assets/Data/StarterFolder.asset`
  - **SlotManager**
    - **SlotManager** (Assets/Scripts/Slots/SlotManager.cs)
  - **InternalClockManager**
    - **InternalClockManager** (Assets/Scripts/Core/InternalClockManager.cs)
      - `Total Hours` = 24
      - `Warning At Hours Remaining` = 12
      - `Expired Flags` [4]
        - [0] "FLAG_MILLER_ANGRY_SEQUENCE"
        - [1] "FLAG_CASE_NOT_READY"
        - [2] "FLAG_MILLER_WARNING_DONE"
        - [3] "FLAG_MILLER_WARNING_RESTORE"
  - **GameStateManager**
    - **GameStateManager** (Assets/Scripts/Core/GameStateManager.cs)
  - **PendingEvidenceManager**
    - **PendingEvidenceManager** (Assets/Scripts/Evidence/PendingEvidenceManager.cs)
  - **EndingManager**
    - **EndingManager** (Assets/Scripts/Narrative/EndingSequence/EndingManager.cs)
      - `Ending Paths` [4]: `Assets/Data/Ending Paths/` -> 01_ENDING_KAE_MURDER_ELARA_FREE, 02_ENDING_KAE_MURDER_ELARA_ACCOMPLICE, 03_ENDING_ELARA_MURDER_KAE_ACCOMPLICE, 04_ENDING_ELARA_MURDER_KAE_GUN_ONLY
      - `Global Dialogue Overrides` [2]: `Assets/Data/Ending Paths/DialogueOverrideData/` -> KAE_REACTION_ELARA_SHOOTER_KAE_PRESSURED, KAE_REACTION_KAE_SHOOTER_ROBBERY_CONVICTION
  - **SFXManager**
    - **SFXManager** (Assets/Scripts/Audio/SFXManager.cs)
      - `Database` = **SFXDatabase** `Assets/Sound/SFX_Data/SFXDatabase.asset`
      - `Sfx Mixer Group` = **SFX** `Assets/MasterMixer.mixer`
  - **MusicManager**
    - **MusicManager** (Assets/Scripts/Audio/MusicManager.cs)
      - `Cue Database` = **MusicCueDatabase** `Assets/Sound/Cues_Data/MusicCueDatabase.asset`
      - `Music Mixer Group` = **Music** `Assets/MasterMixer.mixer`
      - `Debug Log` = false
      - `Spend Loops When Conditions Lapse` = true
  - UIManager
    - **PauseMenu**
      - UIDocument: Panel Settings=PanelSettings; Source Asset=PauseMenu; Sorting Order=10
      - **PauseMenuController** (Assets/Scripts/UI/PauseMenuController.cs)
        - `Ui Document` = UIDocument @ GameManagers_Persistent/UIManager/PauseMenu
        - `Settings Panel` = SettingsPanelController @ GameManagers_Persistent/UIManager/SettingsPanel
      - **GlobalEscapeManager** (Assets/Scripts/UI/GlobalEscapeManager.cs)
        - `Pause Menu` = PauseMenuController @ GameManagers_Persistent/UIManager/PauseMenu
        - `Escape Key` = Escape
    - **SettingsPanel**
      - UIDocument: Panel Settings=PanelSettings; Source Asset=SettingsPanel; Sorting Order=20
      - **SettingsPanelController** (Assets/Scripts/UI/SettingsPanelController.cs)
        - `Ui Document` = UIDocument @ GameManagers_Persistent/UIManager/SettingsPanel
        - `Audio Mixer` = **MasterMixer** `Assets/MasterMixer.mixer`
        - `Scalable UI Documents` [4]: 
  - **SaveManager**
    - **SaveManager** (Assets/Scripts/SaveManager.cs)
      - `Enable Debug Logs` = false
  - **RuntimeDebugConsole**
    - **RuntimeDebugConsole** (Assets/Scripts/Debug/RuntimeDebugConsole.cs)
      - `Toggle Key` = F3
  - **NarrativeSuppressionManager**
    - **NarrativeSuppressionManager** (Assets/Scripts/Dialogue/NarrativeSuppressionManager.cs)
      - `Database` = **NarrativeSuppressionDatabase** `Assets/Data/Chains/SuppressionRules/NarrativeSuppressionDatabase.asset`
  - PlaytestLogger _(inert; 1 objs)_
- **MainMenuUI**
  - UIDocument: Panel Settings=PanelSettings; Source Asset=MainMenu
  - **MainMenuController** (Assets/Scripts/UI/MainMenuController.cs)
    - `Settings Panel` = SettingsPanelController @ GameManagers_Persistent/UIManager/SettingsPanel
    - `Video Player` = VideoPlayer @ MainMenuUI
    - `Skip Key` = Escape
- **SaveIndicatorUI**  layer:UI
  - UIDocument: Panel Settings=PanelSettings; Source Asset=SaveIndicator; Sorting Order=30
  - **SaveIndicatorController** (Assets/Scripts/UI/SaveIndicatorController.cs)
- Main Camera _(inert; 1 objs)_
- MainMenuTheme [INACTIVE] _(inert; 1 objs)_
- RainLoop [INACTIVE] _(inert; 1 objs)_

---
# APPENDIX: Referenced assets (digest, read the asset for full content)

## EvidenceData x61
asset | Evidence ID | Display Name | Unlock Condition ID | Combination Tags
Evidence_AI | "AI" | "Julian's Auto Injector" | "" | [0]
Evidence_AV | "AV" | "Julian's Adrenaline Vial" | "" | [0]
Evidence_LDN | "LDN" | "Locked Room Note" | "" | [3] "drug", "luminaquel", "elara"
Evidence_KEYS | "KEYS" | "KEYS" | "" | [0]
Evidence_CONF_TAPE | "CONF_TAPE" | "Confession Tape" | "KAE_CONFESSES_ELARA" | [3] "kae", "confession", "elara"
Evidence_TN | "TN" | "Thorne's Note" | "" | [0]
Evidence_MEMO | "MEMO" | "Official Police Memo" | "" | [0]
Evidence_IR | "IR" | "Incident Report" | "" | [0]
Evidence_ARE | "ARE" | "Arrest Report — Elara Vance" | "" | [2] "elara", "arrest"
Evidence_PE | "PE" | "Portrait — Elara Vance" | "" | [2] "portrait", "elara"
Evidence_ARK | "ARK" | "Arrest Report — Kae Ward" | "" | [4] "kae", "arrest", "felon", "gun"
Evidence_PK | "PK" | "Portrait — Kae Ward" | "" | [2] "portrait", "kae"
Evidence_E1 | "E1" | "9mm Taurus Revolver" | "" | [3] "weapon", "firearm", "kae"
Evidence_E1R | "E1R" | "Firearm Evidence Record" | "UNLOCK_E1R" | [3] "kae", "weapon", "custody"
Evidence_E2 | "E2" | "Fired Projectile" | "" | [3] "weapon", "ballistics", "scene"
Evidence_E2R | "E2R" | "Ballistics Examination Report - LAB-07-42-189-E2" | "UNLOCK_E2R" | [3] "forensics", "ballistics", "weapon"
Evidence_E3 | "E3" | "Black Hoodie" | "" | [3] "clothing", "scene", "elara"
Evidence_E3R | "E3R" | "Clothing Evidence Record" | "UNLOCK_E3R" | [3] "forensics", "elara", "scene"
Evidence_E4-C | "E4-C" | "Medical Record — Certified Copy (E4-C)" | "UNLOCK_E4C" | [4] "elara", "medical", "barefoot", "certified"
Evidence_E4-TRACE | "E4-TRACE" | "Foot Trace Analysis (TR-189-04)" | "UNLOCK_E4TRACE" | [4] "elara", "scene", "forensics", "barefoot"
Evidence_E4R | "E4R" | "Elara Medical Record" | "UNLOCK_E4" | [4] "elara", "barefoot", "scene", "medical"
Evidence_E5R | "E5R" | "Elara Toxicology Report - LAB-07-42-189-TOX1" | "UNLOCK_E5" | [4] "elara", "drug", "moon", "timeline"
Evidence_E6R | "E6R" | "Kae Toxicology Report - LAB-07-42-189-TOX2" | "UNLOCK_E6" | [4] "kae", "drug", "moon", "timeline"
Evidence_E7R | "E7R" | "Forensic Correlation Summary - LAB-07-42-189-E7" | "UNLOCK_E7" | [4] "timeline", "forensics", "elara", "kae"
Evidence_E8R | "E8R" | "Meredith Gable Witness Statement" | "UNLOCK_E8" | [4] "witness", "barefoot", "scene", "elara"
Evidence_E8A | "E8A" | "Meredith Gable 911 Call" | "UNLOCK_E8A" | [4] "witness", "barefoot", "scene", "elara"
Evidence_E9R | "E9R" | "Prior Incident Report — Penhaligon" | "UNLOCK_E9" | [4] "victim", "kae", "robbery", "motive"
Evidence_E10 | "E10" | "Surveillance Reconnaissance Report" | "" | [3] "scene", "timeline", "surveillance"
Evidence_E10-B | "E10-B" | "Surveillance Clip GC-AL-01" | "UNLOCK_E10-B" | [3] "scene", "surveillance", "elara"
Evidence_E10R | "E10R" | "Surveillance Reconnaissance - LAB-07-42-189-E10" | "UNLOCK_E10R" | [3] "scene", "surveillance", "custody"
Evidence_E11R | "E11R" | "Kaelen Ward Criminal History" | "UNLOCK_E11R" | [4] "kae", "criminal", "felon", "gun"
Evidence_E12R | "E12R" | "Kaelen Ward Medical Intake" | "UNLOCK_E12R" | [3] "kae", "medical", "drug"
Evidence_E13 | "E13" | "Elara Prescription — Luminaquel" | "" | [3] "elara", "drug", "mental-health"
Evidence_E13R | "E13R" | "Luminaquel — CSU Lab Analysis" | "UNLOCK_E13R" | [4] "drug", "luminaquel", "elara", "forensics"
Evidence_X4 | "X4" | "CSU Substance Brief — Luminaquel" | "UNLOCK_X4" | [3] "drug", "luminaquel", "elara"
Evidence_E14R | "E14R" | "Anonymous Tip — Alley Activity" | "UNLOCK_E14" | [4] "witness", "scene", "elara", "kae"
Evidence_E15 | "E15" | "Somnoryl-μ Vials" | "" | [5] "drug", "moon", "apartment", "elara", "kae"
Evidence_E15R | "E15R" | "Vials — CSU Lab Analysis" | "UNLOCK_E15R" | [3] "drug", "moon", "forensics"
Evidence_X2 | "X2" | "CSU Substance Brief — Moon Drug" | "UNLOCK_X2" | [3] "drug", "moon", "street"
Evidence_E16R | "E16R" | "Autopsy Report —  ME-189-01" | "UNLOCK_E16R" | [3] "victim", "forensics", "ballistics"
Evidence_E17 | "E17" | "Victim Wallet" | "" | [3] "victim", "robbery", "scene"
Evidence_E17R | "E17R" | "Victim Wallet — Custody Chain Record" | "UNLOCK_E17R" | [3] "victim", "custody", "robbery"
Evidence_E18 | "E18" | "Crime Scene Photo" | "" | [2] "scene", "victim"
Evidence_E18R | "E18R" | "Crime Scene Photo — Custody Chain Record" | "UNLOCK_E18R" | [2] "scene", "custody"
Evidence_E19R | "E19R" | "Kaelen Ward Initial Statement" | "UNLOCK_E19" | [3] "kae", "lie", "elara"
Evidence_E20R | "E20R" | "Arthur Toxicology Report" | "UNLOCK_E21R" | [1] "forensics"
Evidence_E21 | "E21" | "Footwear Impressions" | "" | [4] "scene", "kae", "elara", "forensics"
Evidence_E21R | "E21R" | "Footwear Impression Lab Report" | "UNLOCK_E21R" | [4] "forensics", "kae", "elara", "scene"
Evidence_E22R | "E22R" | "Victim Background — Penhaligon" | "" | [2] "victim", "motive"
Evidence_E23R | "E23R" | "Elara Employment Verification" | "UNLOCK_E23" | [3] "elara", "timeline", "alibi"
Evidence_F1 | "F1" | "Wharf Street Robbery Pattern" | "UNLOCK_F1" | [4] "kae", "robbery", "pattern", "motive"
Evidence_L1 | "L1" | "Marco Rico Custodial Statement" | "KAE_ADMITS_RICO_DEBT" | [4] "kae", "location", "alibi", "timeline"
Evidence_N1 | "N1" | "NIN Clinical Memorandum — Somnoryl-μ" | "UNLOCK_N1" | [4] "drug", "moon", "medical", "elara"
Evidence_MAP | "MAP" | "Crime Scene Satelite Map" | "UNLOCK_MAP" | [3] "drug", "luminaquel", "elara"
Evidence_FL | "FL" | "Forensics Laboratory Tape" | "UNLOCK_FL" | [2] "tape", "computer"
Evidence_EC | "EC" | "Evidence and Custody Tape" | "UNLOCK_EC" | [2] "tape", "computer"
Evidence_MU | "MU" | "Medical Unit Tape" | "UNLOCK_MU" | [2] "tape", "computer"
Evidence_CSU | "CSU" | "Controlled Substances Unit Tape" | "UNLOCK_CSU" | [2] "tape", "computer"
Evidence_PA | "PA" | "Portrait — Arthur Penhaligon" | "" | [2] "portrait", "victim"
Evidence_CASE-19 | "CASE-19" | "Case Folder n: 456-19-872" | "" | [0]
Evidence_CASE-47 | "CASE-19-2" | "Case Folder n: 456-19-872" | "" | [0]

## EvidenceFolderData x1
`Assets/Data`: StarterFolder  _(no rule: add to Rules to expand)_

## EndingPathData x4
- **01_ENDING_KAE_MURDER_ELARA_FREE**: Path ID="01_ENDING_KAE_MURDER_ELARA_FREE"; Display Name="01_ENDING_KAE_MURDER_ELARA_FREE"; Priority=100; Condition Groups=[2]
- **02_ENDING_KAE_MURDER_ELARA_ACCOMPLICE**: Path ID="02_ENDING_KAE_MURDER_ELARA_ACCOMPLICE"; Display Name="02_ENDING_KAE_MURDER_ELARA_ACCOMPLICE"; Priority=95; Condition Groups=[2]
- **03_ENDING_ELARA_MURDER_KAE_ACCOMPLICE**: Path ID="03_ENDING_ELARA_MURDER_KAE_ACCOMPLICE"; Display Name="03_ENDING_ELARA_MURDER_KAE_ACCOMPLICE"; Priority=90; Condition Groups=[2]
- **04_ENDING_ELARA_MURDER_KAE_GUN_ONLY**: Path ID="04_ENDING_ELARA_MURDER_KAE_GUN_ONLY"; Display Name="04_ENDING_ELARA_MURDER_KAE_GUN_ONLY"; Priority=85; Condition Groups=[2]

## EndingDialogueOverrideData x2
`Assets/Data/Ending Paths/DialogueOverrideData`: KAE_REACTION_ELARA_SHOOTER_KAE_PRESSURED, KAE_REACTION_KAE_SHOOTER_ROBBERY_CONVICTION  _(no rule: add to Rules to expand)_

## SFXDatabase x1
`Assets/Sound/SFX_Data`: SFXDatabase  _(no rule: add to Rules to expand)_

## MusicCueDatabase x1
`Assets/Sound/Cues_Data`: MusicCueDatabase  _(no rule: add to Rules to expand)_

## NarrativeSuppressionDatabase x1
`Assets/Data/Chains/SuppressionRules`: NarrativeSuppressionDatabase  _(no rule: add to Rules to expand)_

---
# UNWIRED REFS (null, not marked as expected)
- `SettingsPanelController.Scalable UI Documents[]` x4 @ GameManagers_Persistent/UIManager/SettingsPanel
