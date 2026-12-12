<!-- Scene context dump. Simple fields (number/bool/string/enum/vector/mask) that are NOT listed equal the
component's default (field initializer / Reset, as when freshly added) - Diff/Signal modes. References and non-empty
arrays are always listed. Unwired (null) refs are summarized at the end, not inline. [...] = omitted on purpose. -->
_Mode: SignalOnly | walked: 125 | collapsed: 333 | custom scripts: 159 | missing scripts: 0 | unexpected nulls: 19 | expected nulls: 13 | referenced assets: 108_

# SCENE: GeometryAttempt   (Assets/Scenes/GeometryAttempt.unity)

- **GameManagers_Persistent**  tag:GameController
  - **PersistentRoot** (Assets/Scripts/Core/PersistentRoot.cs)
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
  - **EndingManager**
    - **EndingManager** (Assets/Scripts/Narrative/EndingSequence/EndingManager.cs)
      - `Ending Paths` [4]: `Assets/Data/Ending Paths/` -> 01_ENDING_KAE_MURDER_ELARA_FREE, 02_ENDING_KAE_MURDER_ELARA_ACCOMPLICE, 03_ENDING_ELARA_MURDER_KAE_ACCOMPLICE, 04_ENDING_ELARA_MURDER_KAE_GUN_ONLY
      - `Global Dialogue Overrides` [2]: `Assets/Data/Ending Paths/DialogueOverrideData/` -> KAE_REACTION_ELARA_SHOOTER_KAE_PRESSURED, KAE_REACTION_KAE_SHOOTER_ROBBERY_CONVICTION
  - **GameStateManager**
    - **GameStateManager** (Assets/Scripts/Core/GameStateManager.cs)
  - **PendingEvidenceManager**
    - **PendingEvidenceManager** (Assets/Scripts/Evidence/PendingEvidenceManager.cs)
  - **SFXManager**
    - **SFXManager** (Assets/Scripts/Audio/SFXManager.cs)
      - `Database` = **SFXDatabase** `Assets/Sound/SFX_Data/SFXDatabase.asset`
      - `Sfx Mixer Group` = **SFX** `Assets/MasterMixer.mixer`
  - **MusicManager**
    - **MusicManager** (Assets/Scripts/Audio/MusicManager.cs)
      - `Cue Database` = **MusicCueDatabase** `Assets/Sound/Cues_Data/MusicCueDatabase.asset`
      - `Music Mixer Group` = **Music** `Assets/MasterMixer.mixer`
      - `Debug Log` = false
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
        - `Scalable UI Documents` [4]: UIDocument @ UI/ArchiveUI, UIDocument @ UI/DialogueUI, UIDocument @ UI/FreeRoamUI, UIDocument @ UI/ComputerTerminalUI
  - **SaveManager**
    - **SaveManager** (Assets/Scripts/SaveManager.cs)
      - `Enable Debug Logs` = false
  - **RuntimeDebugConsole**
    - **RuntimeDebugConsole** (Assets/Scripts/Debug/RuntimeDebugConsole.cs)
      - `Toggle Key` = F3
  - **NarrativeSuppressionManager**
    - **NarrativeSuppressionManager** (Assets/Scripts/Dialogue/NarrativeSuppressionManager.cs)
      - `Database` = **NarrativeSuppressionDatabase** `Assets/Data/Chains/SuppressionRules/NarrativeSuppressionDatabase.asset`
  - PlaytestLogger [INACTIVE] _(inert; 1 objs)_
- **GameManagers_Scene**  tag:GameController
  - **SceneLocalBootstrap** (Assets/Scripts/Core/SceneLocalBootstrap.cs)
    - `Evidence ID Retriever` = EvidenceIDRetriever @ GameManagers_Scene/EvidenceIDRetriever
    - `Dialogue UI` = DialogueUI @ UI/DialogueUI
  - **GameBootstrapValidator** (Assets/Scripts/Debug/GameBootstrapValidator.cs)
  - **IRSeatManager**
    - **IRSeatManager** (Assets/Scripts/Core/IRSeatManager.cs)
      - `Repeatable Seat Flags` [2]
        - [0] "FLAG_KAE_IN_IR"
        - [1] "FLAG_ELARA_IN_IR"
  - **CombinationEvaluator**
    - **CombinationEvaluator** (Assets/Scripts/Slots/CombinationEvaluator.cs)
      - `Slot Manager` = SlotManager @ GameManagers_Persistent/SlotManager
      - `Chain Database` = **LogicChainDatabase** `Assets/Data/Chains/LogicChainDatabase.asset`
      - `Interaction Database` = **EvidenceInteractionDatabase** `Assets/Data/Interactions/EvidenceInteractionDatabase.asset`
  - **EvidenceIDRetriever**
    - **EvidenceIDRetriever** (Assets/Scripts/Dialogue/EvidenceIDRetriever.cs)
      - `Narrative Manager` = NarrativeStateManager @ GameManagers_Persistent/NarrativeStateManager
  - **SlipEventHandler**
    - **SlipEventHandler** (Assets/Scripts/Dialogue/SlipEventHandler.cs)
      - `Slip Event Database` = **SlipEventDatabase** `Assets/Data/Slips/SlipEventDatabase.asset`
  - **DevToolsPanel**
    - **DevToolsPanel** (Assets/Scripts/Debug/DevToolsPanel.cs)
      - `Toggle Key` = F2
      - `Flags To Set` [7]
        - [0] "FLAG_KAE_FALSE_ALIBI"
        - [1] "FLAG_ELARA_BAREFOOT_1"
        - [2] "FLAG_BR_DOOR_OPEN"
        - [3] "FLAG_E4-TRACE_ACQUIRED"
        - [4] "FLAG_ELARA_DREAM"
        - [5] "FLAG_N1_ACQUIRED"
        - [6] "FLAG_SECOND_WARNING"
      - `Slip Events To Fire` [4]
        - [0] "SLIP_STEP3_VERDICT_ELARA_ALONE"
        - [1] "SLIP_STEP3_VERDICT_KAE_AT_SCENE"
        - [2] "SLIP_STEP3_VERDICT_KAE_ALONE"
        - [3] "SLIP_STEP3_VERDICT_ELARA_AT_SCENE"
      - `Evidence To Grant` [14]: `Assets/Data/Evidence/` -> Evidence_KEYS, Evidence_E4-TRACE, Evidence_E4R, Evidence_E19R, Evidence_E23R, Evidence_N1, Evidence_F1, Evidence_L1, Evidence_E9R, Evidence_X4, Evidence_X2, Evidence_E4-C, Evidence_E21R, Evidence_E15
    - **DebugTimeSkip** (Assets/Scripts/Debug/DebugTimeSkip.cs)
      - `Key Small` = F5
      - `Key Medium` = F6
      - `Key Large` = F7
      - `Key Force Start` = F8
      - `Show On Screen Buttons` = false
    - **DebugEvidenceGranter** (Assets/Scripts/Debug/DebugEvidenceGranter.cs)
      - `Grant Key` = F11
      - `All Debug Evidence` [59] -> EvidenceData refs [...]
    - **DebugEvidenceGranter**
      - `Grant Key` = F1
      - `All Debug Evidence` [23] -> EvidenceData refs [...]
  - **ControlStateDebug**
    - **ControlStateDebugger** (Assets/Scripts/Debug/ControlStateDebugger.cs)
      - `Player` = PlayerController @ CharacterObjects/JulianRoot/Detective_Model_Mixamo
      - `Enable Debug Logs` = false
  - **EndingSequenceController**
    - **EndingSequenceController** (Assets/Scripts/Narrative/EndingSequenceController.cs)
  - **WorldObjectInteractionManager**
    - **WorldObjectInteractionManager** (Assets/Scripts/WorldObjects/WorldObjectInteractionManager.cs)
      - `Interact Key` = E
  - **DreamSequenceManager **
    - **DreamSequenceController** (Assets/Scripts/Narrative/DreamSequence/DreamSequenceController.cs)
      - `Fall Sequence Controller` = FallSequenceController @ CharacterObjects/JulianRoot/Detective_Model_Mixamo
      - `Return Spawn Point` = Transform @ CharacterObjects/JulianReturnSpawnPoint
      - `Dream Scene Name` = "Dream_Sequence"
    - **SceneReturnHandler** (Assets/Scripts/Narrative/DreamSequence/SceneReturnHandler.cs)
      - `Flag If Not Bathroom` = "FLAG_MILLER_ANGRY_SEQUENCE"
      - `Flag If Bathroom` = "BATHROOM_DREAM_EXPERIENCED"
  - **IntroController**
    - **IntroSequenceController** (Assets/Scripts/Narrative/IntroSequenceController.cs)
      - `Miller Brief 00` = **MILLER_BRIEF_00** `Assets/Data/Narrative Dialogue/MILLER_BRIEF_00.asset`
      - `Miller Brief 01` = **MILLER_BRIEF_01** `Assets/Data/Narrative Dialogue/MILLER_BRIEF_01.asset`
      - `Starter Inventory` = **StarterInventory** `Assets/Data/StarterInventory.asset`
  - **DreamInjectionTrigger **
    - **DreamSequenceTrigger** (Assets/Scripts/Narrative/DreamSequence/DreamSequenceTrigger.cs)
      - `Transition Controller` = DreamSequenceController @ GameManagers_Scene/DreamSequenceManager 
      - `Interact Key` = E
      - `Proximity Radius` = 14.92
  - **EvidenceFlagBridge**
    - **EvidenceFlagBridge** (Assets/Scripts/Core/EvidenceFlagBridge.cs)
      - `Mappings` [8]
        - [0]
          - `Evidence ID` = "E2R"
          - `Flag ID` = "FLAG_E2R_ACQUIRED"
          - `Set On Acquire` = true
        - [1]
          - `Evidence ID` = "E3R"
          - `Flag ID` = "FLAG_E3R_ACQUIRED"
          - `Set On Acquire` = true
        - [2]
          - `Evidence ID` = "E1R"
          - `Flag ID` = "FLAG_E1R_ACQUIRED"
          - `Set On Acquire` = true
        - [3]
          - `Evidence ID` = "E4-TRACE"
          - `Flag ID` = "FLAG_E4-TRACE_ACQUIRED"
          - `Set On Acquire` = true
        - [4]
          - `Evidence ID` = "N1"
          - `Flag ID` = "FLAG_N1_ACQUIRED"
          - `Set On Acquire` = true
        - [5]
          - `Evidence ID` = "E9R"
          - `Flag ID` = "FLAG_E9R_ACQUIRED"
          - `Set On Acquire` = true
        - [6]
          - `Evidence ID` = "F1"
          - `Flag ID` = "FLAG_F1_ACQUIRED"
          - `Set On Acquire` = true
        - [7]
          - `Evidence ID` = "L1"
          - `Flag ID` = "FLAG_L1_ACQUIRED"
          - `Set On Acquire` = true
      - `Log Events` = false
  - **FlagNarrativeManager**
    - **FlagNarrativeManager** (Assets/Scripts/Narrative/FlagNarrativeManager.cs)
      - `Rules` [3]: **FlagNarrativeRule_CONFESSION** `Assets/Data/Narrative Dialogue/Flag Narrative Rules/CONFESSION KAE/FlagNarrativeRule_CONFESSION.asset`, **FlagNarrativeRule_E14R_ACQUIRED** `Assets/Data/Narrative Dialogue/Flag Narrative Rules/E14R/FlagNarrativeRule_E14R_ACQUIRED.asset`, **FlagNarrativeRule_OBTANING_F1_EVENT_TIME** `Assets/Data/Narrative Dialogue/Flag Narrative Rules/OBTAINING_F1/FlagNarrativeRule_OBTANING_F1_EVENT_TIME.asset`
- **UI**  layer:UI
  - **GlobalUIInputHandler** (Assets/Scripts/UI/GlobalUIInputHandler.cs)
    - `Inspect Key` = F
    - `Read Key` = R
    - `Inspect Mode` = InspectModeController @ UI/InspectModeUI
    - `Read Mode` = ReadModeController @ UI/ReadModeUI
  - **DialogueUI**  layer:UI
    - UIDocument: Panel Settings=ScalePanelSettings; Source Asset=DialoguePanel; Sorting Order=5
    - **DialogueUI** (Assets/Scripts/UI/DialogueUI.cs)
      - `Retriever` = EvidenceIDRetriever @ GameManagers_Scene/EvidenceIDRetriever
      - `Evaluator` = CombinationEvaluator @ GameManagers_Scene/CombinationEvaluator
  - **ArchiveUI**  tag:MainCamera  layer:UI
    - UIDocument: Panel Settings=ScalePanelSettings; Source Asset=ArchiveUI; Sorting Order=7
    - **ArchiveUI** (Assets/Scripts/UI/ArchiveUI.cs)
      - `Ui Document` = UIDocument @ UI/ArchiveUI
      - `Open Archive Key` = L
      - `Close Key` = L
  - **InvetoryUI**  layer:UI
    - UIDocument: Panel Settings=PanelSettings; Source Asset=InventoryPanel; Sorting Order=10
    - **InventoryPanelController** (Assets/Scripts/UI/InventoryPanelController.cs)
      - `Ui Document` = UIDocument @ UI/InvetoryUI
      - `Inspect Mode` = InspectModeController @ UI/InspectModeUI
      - `Read Mode` = ReadModeController @ UI/ReadModeUI
      - `Free Roam HUD` = FreeRoamHUDController @ UI/FreeRoamUI
      - `Logo Sprite` = **InventorySprite** `Assets/Art/Images/InventorySprite.png`
      - `Folder Logo Sprite` = **FolderSprite** `Assets/Art/Images/FolderSprite.png`
      - `Background Texture` = **DarkBackground** `Assets/Art/Images/DarkBackground.png`
      - `Open Key` = I
      - `Read Key` = R
      - `Slot A Key` = A
      - `Slot B Key` = S
      - `Open Folder Key` = Tab
      - `Close Key` = I
      - `Inspect Key` = F
      - `Remove Key` = X
      - `New Folder Key` = N
      - `Delete Folder Key` = L
      - `Rename Folder Key` = T
      - `Next Folder Key` = Q
      - `Prev Folder Key` = E
      - `Variant Toggle Key` = W
  - **ReadModeUI**  layer:UI
    - UIDocument: Panel Settings=PanelSettings; Source Asset=ReadMode; Sorting Order=30
    - **ReadModeController** (Assets/Scripts/UI/ReadModeController.cs)
      - `Ui Document` = UIDocument @ UI/ReadModeUI
      - `Background Texture` = **DarkBackground** `Assets/Art/Images/DarkBackground.png`
      - `Close Key` = R
      - `Back To Inspect Key` = F
      - `Prev Page Key` = LeftArrow
      - `Next Page Key` = RightArrow
      - `Prev Evidence Key` = Q
      - `Next Evidence Key` = E
      - `Reset View Key` = V
  - **InspectModeUI**  layer:UI
    - UIDocument: Panel Settings=PanelSettings; Source Asset=InspectMode; Sorting Order=20
    - **InspectModeController** (Assets/Scripts/UI/InspectModeController.cs)
      - `Ui Document` = UIDocument @ UI/InspectModeUI
      - `Read Mode` = ReadModeController @ UI/ReadModeUI
      - `Note Texture` = **NoteTexture** `Assets/Art/Images/NoteTexture.png`
      - `Close Key` = F
      - `Read Mode Key` = R
      - `Equip Folder Key` = W
      - `Equip Slot A Key` = A
      - `Equip Slot B Key` = S
      - `Edit Note Key` = N
      - `Save Note Key` = Enter
      - `Prev Evidence Key` = Q
      - `Next Evidence Key` = E
      - `Persist Notes` = true
  - **FreeRoamUI**  layer:UI
    - UIDocument: Panel Settings=ScalePanelSettings; Source Asset=FreeRoamHUD; Sorting Order=3
    - **FreeRoamHUDController** (Assets/Scripts/UI/FreeRoamHUDController.cs)
      - `Inventory Icon Sprite` = **InventorySprite** `Assets/Art/Images/InventorySprite.png`
      - `Inventory Icon New Sprite` = **InventoryNewSprite** `Assets/Art/Images/InventoryNewSprite.png`
      - `Folder Icon Sprite` = **FolderSprite** `Assets/Art/Images/FolderSprite.png`
      - `Archive Icon Sprite` = **ArchiveSprite** `Assets/Art/Images/ArchiveSprite.png`
      - `Inventory Panel` = InventoryPanelController @ UI/InvetoryUI
      - `Archive Panel` = ArchiveUI @ UI/ArchiveUI
      - `Quick Menu` = FreeRoamQuickMenuController @ UI/FreeRoamUI
    - **FreeRoamQuickMenuController** (Assets/Scripts/UI/FreeRoamQuickMenuController.cs)
      - `Ui Document` = UIDocument @ UI/FreeRoamUI
      - `Hud Controller` = FreeRoamHUDController @ UI/FreeRoamUI
      - `Cycle Tabs Key` = H
  - **ComputerTerminalUI**  layer:UI
    - UIDocument: Panel Settings=ScalePanelSettings; Source Asset=ComputerTerminal; Sorting Order=5
    - **ComputerTerminalUI** (Assets/Scripts/UI/ComputerTerminalUI.cs)
      - `Ui Document` = UIDocument @ UI/ComputerTerminalUI
      - `Unlock Database` = **ComputerUnlockDatabase** `Assets/Data/Computer/ComputerUnlockDatabase.asset`
      - `Excluded Evidence` [5]: `Assets/Data/Evidence/` -> Evidence_AI, Evidence_AV, Evidence_TN, Evidence_KEYS, Evidence_LDN
      - `Close Key` = Tab
  - **TimeAdvanceUI**  layer:UI
    - UIDocument: Panel Settings=PanelSettings; Source Asset=TimeAdvancePanel; Sorting Order=7
    - **TimeAdvanceController** (Assets/Scripts/UI/TimeAdvanceController.cs)
      - `Ui Document` = UIDocument @ UI/TimeAdvanceUI
      - `Close Key` = C
      - `Fade Out Duration` = 1.6
      - `Fade In Duration` = 1.6
  - **SaveIndicatorUI**  layer:UI
    - UIDocument: Panel Settings=PanelSettings; Source Asset=SaveIndicator; Sorting Order=99
    - **SaveIndicatorController** (Assets/Scripts/UI/SaveIndicatorController.cs)
- **ScreenFader**
  - UIDocument: Panel Settings=PanelSettings; Source Asset=Fader; Sorting Order=98
  - **ScreenFader** (Assets/Scripts/UI/ScreenFader.cs)
    - `Ui Document` = UIDocument @ ScreenFader
- **Main Camera**  tag:MainCamera
  - **IsometricCamera** (Assets/Scripts/Core/IsometricCamera.cs)
    - `Follow Target` = Transform @ CharacterObjects/JulianRoot/Detective_Model_Mixamo
    - `Position Offset` = (-20,20,0)
    - `Zoomed Out Size` = 5
    - `Zoom Smooth Time` = 0.15
- MainArchitecture
  - NavMeshSurface: Collect Objects=Children; Layer Mask=Default; Use Geometry=PhysicsColliders; Nav Mesh Data=NavMesh-MainArchitecture
  - Doors
    - **Door_LR_HIGHLIGHT**  [INACTIVE]
      - **InteractableProximityOutline** (Assets/Scripts/Prototype/InteractableProximityOutline.cs)  [DISABLED]
        - `Detection Radius` = 0.4
        - `Target Object` = GO MainArchitecture/Doors/Door_LR_HIGHLIGHT
    - **DoorHinge_LR**
      - **FlagDrivenDoor** (Assets/Scripts/Core/FlagDrivenDoor.cs)
        - `Open On Flag` = "FLAG_LOCKEDDOOR_OPEN"
        - `Open Angle` = -90
      - **LockedRoomSequenceController** (Assets/Scripts/Narrative/LockedRoomSequenceController.cs)
        - `Countdown Duration` = 25
        - `Fall Sequence Controller` = FallSequenceController @ CharacterObjects/JulianRoot/Detective_Model_Mixamo
        - `Inject Key` = E
      - **Door_LR**
        - **WorldObjectInteractor** (Assets/Scripts/WorldObjects/WorldObjectInteractor.cs)
          - `Object Data` = **WorldObject_LockedDoor** `Assets/Data/WorldObjectData/WorldObject_LockedDoor.asset`
          - `Proximity Radius` = 1.5
          - `Disable When Exhausted` = true
          - `Disable Flag` = "FLAG_LOCKEDDOOR_OPEN"
          - `Outline` = InteractableProximityOutline @ MainArchitecture/Doors/DoorHinge_LR/Door_LR
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.7
    - **DoorHinge_IR**
      - **FlagDrivenDoor**
        - `Open On Flag` = "FLAG_SUSPECT_IN_IR"
        - `Open Angle` = -90
        - `Outline` = InteractableProximityOutline @ MainArchitecture/Doors/DoorHinge_IR/Door_IR
      - **Door_IR**
        - **WorldObjectInteractor**
          - `Object Data` = **WorldObject_Interrogation_Door** `Assets/Data/WorldObjectData/WorldObject_Interrogation_Door.asset`
          - `Proximity Radius` = 1.5
          - `Disable When Exhausted` = false
          - `Disable Flag` = "FLAG_SUSPECT_IN_IR"
          - `Outline` = InteractableProximityOutline @ MainArchitecture/Doors/DoorHinge_IR/Door_IR
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.8
    - **DoorHinge_BR**
      - **FlagDrivenDoor**
        - `Open On Flag` = "FLAG_BR_DOOR_OPEN"
        - `Outline` = InteractableProximityOutline @ MainArchitecture/Doors/DoorHinge_BR/Door_BR
      - **Door_BR**
        - **WorldObjectInteractor**
          - `Object Data` = **WorldObject_Bathroom_Door** `Assets/Data/WorldObjectData/WorldObject_Bathroom_Door.asset`
          - `Proximity Radius` = 1.5
          - `Disable When Exhausted` = false
          - `Disable Flag` = "FLAG_BR_DOOR_OPEN"
          - `Outline` = InteractableProximityOutline @ MainArchitecture/Doors/DoorHinge_BR/Door_BR
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.5
    - **Door_STAIRS**
      - **WorldObjectInteractor**
        - `Object Data` = **WorldObject_Stairs_Door** `Assets/Data/WorldObjectData/WorldObject_Stairs_Door.asset`
        - `Proximity Radius` = 1.5
        - `Disable When Exhausted` = false
        - `Disable Flag` = ""
      - **StairsDoorHandler** (Assets/Scripts/Narrative/EndingSequence/StairsDoorHandler.cs)
        - `Ending Scene Name` = "Ending_Sequence"
        - `Fade Out Duration` = 1.2
        - `Not Ready Object Data` = **WorldObject_Stairs_Door** `Assets/Data/WorldObjectData/WorldObject_Stairs_Door.asset`
      - **Door_01_CR_STAIRS**
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.5
      - **Door_02_CR_STAIRS**
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.5
    - **Door_Trigger_LR_SEQUENCE**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,2)
      - **LockedRoomEntranceTrigger** (Assets/Scripts/Narrative/LockedRoomEntranceTrigger.cs)
        - `Sequence Controller` = LockedRoomSequenceController @ MainArchitecture/Doors/DoorHinge_LR
        - `Required Flag` = "FLAG_LOCKEDDOOR_OPEN"
        - `Sequence Started Flag` = "FLAG_LOCKED_ROOM_SEQUENCE_STARTED"
    - Door_ER _(inert; 1 objs)_
    - Door_02_OR _(inert; 1 objs)_
    - Door_OR _(inert; 1 objs)_
  - Walls _(inert; 44 objs)_
  - Floors _(inert; 8 objs)_
  - WallsDark _(inert; 9 objs)_
  - Sounds _(inert; 2 objs)_
- **RoomGroup_ER**
  - **RoomRootRegistrar** (Assets/Scripts/Core/RoomRootRegistrar.cs)
    - `Room` = EvidenceRoom
    - `Enable Debug Logs` = false
  - Architecture_ER
    - **Door_Trigger_ER_CR**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,1)
      - **RoomTrigger** (Assets/Scripts/Core/RoomTrigger.cs)
        - `Target Room` = CorridorRoom
        - `Show Gizmo` = true
    - Door_Trigger_LR _(inert; 1 objs)_
  - Props_ER
    - **slavictv**
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.5
        - `Target Object` = GO RoomGroup_ER/Props_ER/slavictv/Slavic_Tv_Mesh
      - **Slavic_Tv_Mesh**
        - **ComputerTerminalInteractable** (Assets/Scripts/Computer/ComputerTerminalInteractable.cs)
          - `Interact Key` = E
          - `Proximity Radius` = 1.5
          - `Prompt Label` = "Use Terminal"
          - `Outline` = InteractableProximityOutline @ RoomGroup_ER/Props_ER/slavictv
          - `Terminal UI` = ComputerTerminalUI @ UI/ComputerTerminalUI
        - BoxCollider: Is Trigger=true; Size=(0.72,0.49,0.51); Center=(0,0.25,0.01)
    - **chair_ER_00**
      - BoxCollider: Is Trigger=true; Size=(0.51,0.94,0.56); Center=(0.01,0.47,-0.03)
      - **TimeAdvanceTrigger** (Assets/Scripts/Core/TimeAdvanceTrigger.cs)
        - `Interact Key` = E
        - `Proximity Radius` = 1
        - `Prompt Label` = "Wait / Rest"
        - `Required Flag` = ""
        - `Flag Missing Message` = "You can't rest right now."
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.8
    - **paperstack_ER**
      - **InteractableProximityOutline**  [DISABLED]
        - `Detection Radius` = 0.5
        - `Target Object` = GO RoomGroup_ER/Props_ER/paperstack_ER
      - **PickupInteractable** (Assets/Scripts/Core/PickupInteractable.cs)  [DISABLED]
        - `Interact Key` = E
        - `Proximity Radius` = 1
        - `Prompt Label` = "Pick up Starter Evidence"
        - `Outline` = InteractableProximityOutline @ RoomGroup_ER/Props_ER/carboardbox/storage_box_TOP
        - `Evidence List` [11]: `Assets/Data/Evidence/` -> Evidence_ARE, Evidence_ARK, Evidence_E8R, Evidence_IR, Evidence_E21, Evidence_E10, Evidence_PA, Evidence_PE, Evidence_PK, Evidence_TN, Evidence_E18
    - **Desk_Computer_ER**
      - **ComputerTerminalInteractable**
        - `Interact Key` = E
        - `Proximity Radius` = 1
        - `Prompt Label` = "Use Terminal"
        - `Terminal UI` = ComputerTerminalUI @ UI/ComputerTerminalUI
    - **TapeContainer_ER (1)**
      - **PickupInteractable**
        - `Interact Key` = E
        - `Proximity Radius` = 1.2
        - `Prompt Label` = "Pick up Tapes"
        - `Evidence List` [4]: `Assets/Data/Evidence/` -> Evidence_FL, Evidence_MU, Evidence_EC, Evidence_CSU
        - `Flag On Pickup` = "FLAG_PICKUP"
      - **CassetteTape_EC**
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.5
          - `Target Object` = GO RoomGroup_ER/Props_ER/TapeContainer_ER (1)/CassetteTape_EC
      - **CassetteTape_CSU**
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.5
          - `Target Object` = GO RoomGroup_ER/Props_ER/TapeContainer_ER (1)/CassetteTape_CSU
      - **CassetteTape_FL**
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.5
          - `Target Object` = GO RoomGroup_ER/Props_ER/TapeContainer_ER (1)/CassetteTape_FL
      - **CassetteTape_MU**
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.5
          - `Target Object` = GO RoomGroup_ER/Props_ER/TapeContainer_ER (1)/CassetteTape_MU
    - **Door_Trigger_ER_LR**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,1)
      - **RoomTrigger**
        - `Target Room` = LockedRoom
        - `Co Visible Rooms` [1]
          - [0] EvidenceRoom
        - `Objects To Hide` [1]: GO RoomGroup_ER/FOW
        - `Show Gizmo` = true
    - **THIS**
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.5
        - `Target Object` = GO RoomGroup_ER/Props_ER/THIS
      - **ReadModeQuickAccessInteractable** (Assets/Scripts/WorldObjects/ReadModeQuickAccessInteractable.cs)
        - `Interact Key` = R
        - `Proximity Radius` = 1
        - `Prompt Label` = "Read"
        - `Read Mode Controller` = ReadModeController @ UI/ReadModeUI
    - carboardbox
      - **storage_box_TOP**
        - **PickupInteractable**
          - `Interact Key` = E
          - `Proximity Radius` = 1
          - `Prompt Label` = "Pick up Physical Evidence"
          - `Outline` = InteractableProximityOutline @ RoomGroup_ER/Props_ER/carboardbox/storage_box_TOP
          - `Evidence List` [6]: `Assets/Data/Evidence/` -> Evidence_E1, Evidence_E2, Evidence_E3, Evidence_E15, Evidence_E13, Evidence_E17
          - `Flag On Pickup` = "FLAG_PICKUP"
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.5
          - `Target Object` = GO RoomGroup_ER/Props_ER/carboardbox/storage_box_TOP
      - storage_box_BOT _(inert; 1 objs)_
    - table_ER _(inert; 1 objs)_
    - printer_ER _(inert; 1 objs)_
    - chair_ER_00_COLLISION _(inert; 1 objs)_
    - chair_ER x2 _(inert; 2 objs)_
    - keyboard_ER _(inert; 1 objs)_
    - coffeecup_ER _(inert; 1 objs)_
    - paperstack_ER _(inert; 1 objs)_
    - StorageProp_ER x6 _(inert; 6 objs)_
    - ComputerTower_ER _(inert; 1 objs)_
  - Sounds_ER _(inert; 2 objs)_
  - Lights_ER _(inert; 3 objs)_
  - FOW _(inert; 2 objs)_
- **RoomGroup_CR**
  - **RoomRootRegistrar**
    - `Room` = CorridorRoom
    - `Enable Debug Logs` = false
  - Architecture_CR
    - **Door_Trigger_CR_IR**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,1)
      - **RoomTrigger**
        - `Target Room` = InterrogationRoom
        - `Co Visible Rooms` [1]
          - [0] ObservationRoom
        - `Objects To Hide` [1]: GO RoomGroup_OR/FOW
        - `Show Gizmo` = true
    - **Door_Trigger_CR_BR**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,1)
      - **RoomTrigger**
        - `Target Room` = BathroomRoom
        - `Co Visible Rooms` [1]
          - [0] CorridorRoom
        - `Objects To Hide` [1]: GO RoomGroup_CR/FOW
        - `Show Gizmo` = true
  - Props_CR
    - **Door_Trigger_CR_OR**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,1)
      - **RoomTrigger**
        - `Target Room` = ObservationRoom
        - `Show Gizmo` = true
    - **Door_ER_HIGHLIGHT**
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.6
        - `Target Object` = GO RoomGroup_CR/Props_CR/Door_ER_HIGHLIGHT
    - **Door_Trigger_CR_ER**
      - BoxCollider: Is Trigger=true; Size=(0.3,1,1)
      - **RoomTrigger**
        - `Target Room` = EvidenceRoom
        - `Show Gizmo` = true
    - **Door_BR_HIGHLIGHT (1)**
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.5
        - `Target Object` = GO RoomGroup_CR/Props_CR/Door_BR_HIGHLIGHT (1)
    - **Door_IR_HIGHLIGHT (1)**
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.4
        - `Target Object` = GO RoomGroup_CR/Props_CR/Door_IR_HIGHLIGHT (1)
  - Sounds _(inert; 2 objs)_
  - Lights_CR _(inert; 4 objs)_
  - FOW _(inert; 5 objs)_
- **RoomGroup_IR**
  - **RoomRootRegistrar**
    - `Room` = InterrogationRoom
    - `Enable Debug Logs` = false
  - Architecture_IR
    - **Door_Trigger_CR_IR**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,1)
      - **RoomTrigger**
        - `Target Room` = CorridorRoom
        - `Objects To Hide` [1]: GO RoomGroup_OR
        - `Show Gizmo` = true
  - Props_IR
    - **Door_IR_HIGHLIGHT**
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.4
        - `Target Object` = GO RoomGroup_IR/Props_IR/Door_IR_HIGHLIGHT
    - **documentsfolder_IR (1)**
      - **InteractableProximityOutline**
        - `Detection Radius` = 1
        - `Target Object` = GO RoomGroup_IR/Props_IR/documentsfolder_IR (1)
      - **ReadModeQuickAccessInteractable**
        - `Interact Key` = R
        - `Proximity Radius` = 1
        - `Prompt Label` = "Read"
        - `Read Mode Controller` = ReadModeController @ UI/ReadModeUI
    - chair_IR x2 _(inert; 2 objs)_
    - table2_IR _(inert; 1 objs)_
    - cassetterecorder_IR _(inert; 2 objs)_
    - coffeecup_IR _(inert; 1 objs)_
  - Lights_IR _(inert; 2 objs)_
  - FOW _(inert; 3 objs)_
  - Sounds _(inert; 2 objs)_
- **RoomGroup_OR**
  - **RoomRootRegistrar**
    - `Room` = ObservationRoom
    - `Enable Debug Logs` = false
  - Architecture_OR
    - **Door_Trigger_OR_CR**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,1)
      - **RoomTrigger**
        - `Target Room` = CorridorRoom
        - `Show Gizmo` = true
  - Props_OR
    - **printer_OR**
      - BoxCollider: Is Trigger=true; Size=(0.92,1.22,0.71); Center=(0.12,0.63,0.03)
      - **TimeAdvanceTrigger**
        - `Interact Key` = E
        - `Proximity Radius` = 1
        - `Prompt Label` = "Wait / Rest"
        - `Required Flag` = ""
        - `Flag Missing Message` = "You can't rest right now."
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.8
        - `Target Object` = GO RoomGroup_OR/Props_OR/printer_OR
    - **documentsfolder_OR (1)**
      - **InteractableProximityOutline**
        - `Detection Radius` = 1
        - `Target Object` = GO RoomGroup_OR/Props_OR/documentsfolder_OR (1)
      - **ReadModeQuickAccessInteractable**
        - `Interact Key` = R
        - `Proximity Radius` = 1
        - `Prompt Label` = "Read"
        - `Read Mode Controller` = ReadModeController @ UI/ReadModeUI
    - printer_OR_COLLISION _(inert; 1 objs)_
    - chair_OR x2 _(inert; 2 objs)_
    - Desk_OR _(inert; 1 objs)_
  - Lights_OR _(inert; 3 objs)_
  - FOW _(inert; 4 objs)_
- **RoomGroup_BR**
  - **RoomRootRegistrar**
    - `Room` = BathroomRoom
    - `Enable Debug Logs` = false
  - Architecture_BR
    - **Door_Trigger_BR_CR**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,1)
      - **RoomTrigger**
        - `Target Room` = CorridorRoom
        - `Show Gizmo` = true
  - Props_BR
    - **Door_BR_HIGHLIGHT**
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.5
        - `Target Object` = GO RoomGroup_BR/Props_BR/Door_BR_HIGHLIGHT
    - tiolet_BR
      - **body**
        - **WorldObjectInteractor**
          - `Object Data` = **WorldObject_Toilet** `Assets/Data/WorldObjectData/WorldObject_Toilet.asset`
          - `Proximity Radius` = 0.8
          - `Disable When Exhausted` = false
          - `Disable Flag` = ""
          - `Outline` = InteractableProximityOutline @ RoomGroup_BR/Props_BR/tiolet_BR/body
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.5
    - Sink_BR [INACTIVE] _(inert; 1 objs)_
  - Sounds_BR _(inert; 2 objs)_
  - Lights_BR _(inert; 2 objs)_
  - FOW _(inert; 6 objs)_
- **RoomGroup_LR**
  - **RoomRootRegistrar**
    - `Room` = LockedRoom
    - `Enable Debug Logs` = false
  - Architecture_LR
    - **Door_Trigger_LR_ER**
      - BoxCollider: Is Trigger=true; Size=(0.1,1,1)
      - **RoomTrigger**
        - `Target Room` = EvidenceRoom
        - `Co Visible Rooms` [1]
          - [0] None
        - `Show Gizmo` = true
  - Props_LR
    - carboardbox_LR
      - **storage_box_TOP_3**
        - **PickupInteractable**
          - `Interact Key` = E
          - `Proximity Radius` = 1.2
          - `Prompt Label` = "Pick up 456-19-872"
          - `Evidence List` [1]: **Evidence_CASE-19** `Assets/Data/Evidence/Evidence_CASE-19.asset`
          - `Flag On Pickup` = "FLAG_PICKUP"
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.8
          - `Target Object` = GO RoomGroup_LR/Props_LR/carboardbox_LR/storage_box_TOP_3
      - storage_box _(inert; 1 objs)_
    - carboardbox_LR (1)
      - **storage_box_BOT_02**
        - **PickupInteractable**
          - `Interact Key` = E
          - `Proximity Radius` = 1.2
          - `Prompt Label` = "Pick up Stoker's Case 07-42-189"
          - `Evidence List` [25]: `Assets/Data/Evidence/` -> Evidence_E1R, Evidence_E2R, Evidence_E3R, Evidence_E4-C, Evidence_E4R, Evidence_E5R, Evidence_E6R, Evidence_E8A, Evidence_E8R, Evidence_E9R, Evidence_E10, Evidence_E10R, Evidence_E10-B, Evidence_E11R, Evidence_E12R, Evidence_E13R, Evidence_E15R, Evidence_E16R, Evidence_E17R, Evidence_E18R, Evidence_E19R, Evidence_E21R, Evidence_E22R, Evidence_E23R, _+1 more_
          - `Flag On Pickup` = "FLAG_PICKUP"
        - **InteractableProximityOutline**
          - `Detection Radius` = 0.8
          - `Target Object` = GO RoomGroup_LR/Props_LR/carboardbox_LR (1)/storage_box_BOT_02
      - storage_box_TOP _(inert; 1 objs)_
    - **documentsfolder_LR**
      - **PickupInteractable**
        - `Interact Key` = E
        - `Proximity Radius` = 1
        - `Prompt Label` = "Pick up Stoker's Case 456-19-872"
        - `Evidence List` [1]: **Evidence_CASE-47** `Assets/Data/Evidence/Evidence_CASE-47.asset`
        - `Flag On Pickup` = "FLAG_PICKUP_PAPER"
      - **InteractableProximityOutline**
        - `Detection Radius` = 0.8
        - `Target Object` = GO RoomGroup_LR/Props_LR/documentsfolder_LR
    - **AmbientDust**
      - **AtmosphericDustController** (Assets/Art/Effects/AtmosphericDustController.cs)
        - `Normal Density` = 220.9
        - `Disturbed Density` = 710.5
    - Shelf _(inert; 8 objs)_
    - carboardbox_LR x8 _(inert; 24 objs)_
    - paperstack_LR _(inert; 1 objs)_
    - FileCabinet_LR _(inert; 1 objs)_
    - StorageProp_LR x2 _(inert; 2 objs)_
  - Lights_LR _(inert; 3 objs)_
  - FOW _(inert; 4 objs)_
- CharacterObjects
  - **MillerRoot**
    - **CharacterShadowController** (Assets/Scripts/Core/CharacterShadowController.cs)
      - `Target` = Transform @ CharacterObjects/MillerRoot/NavySuitChar_Mixamo (1)
      - `Shadow Transform` = Transform @ CharacterObjects/MillerRoot/BlobShadow_Miller 
      - `Ground Mask` = groundMask
    - **NavySuitChar_Mixamo (1)**
      - **CharacterKnowledgeLog** (Assets/Scripts/Characters/CharacterKnowledgeLog.cs)
        - `Character ID` = "MILLER"
        - `Patience Decrement` = 0.5
        - `Patience Low Threshold` = 0.5
      - **CharacterInteractor** (Assets/Scripts/Characters/CharacterInteractor.cs)
        - `Inquiry Key` = E
        - `Confront Key` = C
        - `Cancel Key` = Escape
        - `Proximity Radius` = 1
        - `Evaluator` = CombinationEvaluator @ GameManagers_Scene/CombinationEvaluator
      - NavMeshAgent: Radius=0.24; Speed=1.4; Acceleration=3; Angular Speed=60; Height=1.6
      - **CharacterRoomPresence** (Assets/Scripts/Core/CharacterRoomPresence.cs)
        - `Trigger Flag` = "FLAG_INTERNAL_CLOCK_STARTS"
        - `Exit Marker` = Transform @ CharacterObjects/MillerPoints/MillerExitPoint
        - `Arrival Threshold` = 0.5
        - `Destination Marker` = Transform @ CharacterObjects/MillerPoints/MillerSpawnPoint 
        - `Walked In Flag` = "FLAG_MILLER_WALKED_IN"
        - `Walk Speed` = 0.5
        - `Walk Acceleration` = 1.5
        - `Angular Speed` = 70
        - `Register With Seat Manager` = false
      - **NPCLocomotionDriver** (Assets/Scripts/Animation/NPCLocomotionDriver.cs)
        - `Rotation Speed` = 4
        - `Turn Trigger Threshold` = 4
        - `Walk Anim Speed` = 0.5
      - **NPCApproachPlayer** (Assets/Scripts/Core/NPCApproachPlayer.cs)
        - `Trigger Flag` = "FLAG_MILLER_ANGRY_SEQUENCE"
        - `Completion Flag` = "FLAG_MILLER_CONFRONTATION_DONE"
        - `On Arrival Set Flag` = "FLAG_MILLER_AT_PLAYER"
        - `Unlock Player On Flag` = "FLAG_MILLER_CONFRONTATION_DONE"
        - `Free Roam HUD` = FreeRoamHUDController @ UI/FreeRoamUI
      - **NPCForcedConfrontation** (Assets/Scripts/Narrative/MillerAngrySequence/NPCForcedConfrontation.cs)
        - `Trigger Flag` = "FLAG_MILLER_AT_PLAYER"
        - `Completion Flag` = "FLAG_MILLER_CONFRONTATION_DONE"
        - `Blocked Chain I Ds` [1]
          - [0] "MILLER_CONFRONTATION_01_EXIT"
        - `Dialogue UI` = DialogueUI @ UI/DialogueUI
        - `Evaluator` = CombinationEvaluator @ GameManagers_Scene/CombinationEvaluator
        - `Free Roam HUD` = FreeRoamHUDController @ UI/FreeRoamUI
      - **MillerPatienceWatcher** (Assets/Scripts/Narrative/MillerAngrySequence/MillerPatienceWatcher.cs)
        - `Confrontation Active Flag` = "FLAG_MILLER_AT_PLAYER"
        - `Confrontation Success Flag` = "FLAG_MILLER_CONFRONTATION_DONE"
        - `Dismissal Dialogue` = **MILLER_PLAYER_FIRED** `Assets/Data/Narrative Dialogue/MILLER_PLAYER_FIRED.asset`
        - `On Fired Set Flag` = "FLAG_MILLER_CONFRONTATION_FAILED"
      - **MillerFiredEndingListener** (Assets/Scripts/Narrative/MillerAngrySequence/MillerFiredEndingListener.cs)
      - **ChainResetListener** (Assets/Scripts/Narrative/ChainResetListener.cs)
        - `Reset Packages` [5]: `Assets/Data/` -> ChainResetPackageMillerConfrontation, ChainResetPackageMillerConfrontation_EXIT, ChainResetPackageMillerAngrySequence, ChainResetPackageWarningDone, ChainResetPackageWarningMillerAtPlayer
      - **PatienceCooldownHandler** (Assets/Scripts/Characters/PatienceCooldownHandler.cs)
        - `Cooldown Hours` = 3
        - `On Cooldown Complete Fire Flag` = "FLAG_MILLER_COOLDOWN_COMPLETE"
        - `Depletions Before Warning` = 2
        - `On Depletion Warning Flag` = "FLAG_MILLER_WARNING_SEQUENCE"
        - `Max Depletions` = 3
        - `On Depletion Limit Reached Flag` = "FLAG_MILLER_ANGRY_SEQUENCE"
        - `Cooldown Dialogue` = **MILLER_LOW_PATIENCE** `Assets/Data/Narrative Dialogue/MILLER_LOW_PATIENCE.asset`
      - **FootstepAudio** (Assets/Scripts/Audio/FootstepAudio.cs)
        - `Walk Clips` [4]: `Assets/Sound/SFX/Footsteps/` -> step_00, step_01, step_02, step_03
        - `Base Volume` = 0.05
        - `Volume Range` = (0.85,1)
        - `Sfx Mixer Group` = **SFX** `Assets/MasterMixer.mixer`
        - `Spatial` = true
      - **NPCApproachPlayer**
        - `Trigger Flag` = "FLAG_MILLER_WARNING_SEQUENCE"
        - `Completion Flag` = "FLAG_MILLER_WARNING_DONE"
        - `On Arrival Set Flag` = "FLAG_WARNING_MILLER_AT_PLAYER"
        - `Unlock Player On Flag` = "FLAG_MILLER_WARNING_DONE"
        - `Free Roam HUD` = FreeRoamHUDController @ UI/FreeRoamUI
      - **NPCApproachPlayer**
        - `Trigger Flag` = "FLAG_MILLER_KAE_WARNING_SEQUENCE"
        - `Completion Flag` = "FLAG_MILLER_WARNING_DONE"
        - `On Arrival Set Flag` = "FLAG_WARNING_MILLER_AT_PLAYER"
        - `Unlock Player On Flag` = "FLAG_MILLER_WARNING_DONE"
        - `Free Roam HUD` = FreeRoamHUDController @ UI/FreeRoamUI
      - **NPCApproachPlayer**
        - `Trigger Flag` = "FLAG_MILLER_ELARA_WARNING_SEQUENCE"
        - `Completion Flag` = "FLAG_MILLER_WARNING_DONE"
        - `On Arrival Set Flag` = "FLAG_WARNING_MILLER_AT_PLAYER"
        - `Unlock Player On Flag` = "FLAG_MILLER_WARNING_DONE"
        - `Free Roam HUD` = FreeRoamHUDController @ UI/FreeRoamUI
      - **NPCForcedConfrontation**
        - `Trigger Flag` = "FLAG_WARNING_MILLER_AT_PLAYER"
        - `Completion Flag` = "FLAG_MILLER_WARNING_DONE"
        - `Blocked Chain I Ds` [5]
          - [0] "MILLER_CONFRONTATION_00"
          - [1] "MILLER_CONFRONTATION_01"
          - [2] "MILLER_STEP1_SHOOTER"
          - [3] "MILLER_CONFRONTATION_01_EXIT"
          - [4] "MILLER_CONFRONTATION_FAIL"
        - `Dialogue UI` = DialogueUI @ UI/DialogueUI
        - `Evaluator` = CombinationEvaluator @ GameManagers_Scene/CombinationEvaluator
        - `Free Roam HUD` = FreeRoamHUDController @ UI/FreeRoamUI
      - **CharacterRoomPresence**
        - `Trigger Flag` = "FLAG_MILLER_WARNING_DONE"
        - `Exit Marker` = Transform @ CharacterObjects/MillerPoints/MillerExitPoint
        - `Arrival Threshold` = 0.5
        - `Destination Marker` = Transform @ CharacterObjects/MillerPoints/MillerSpawnPoint 
        - `Walked In Flag` = "FLAG_MILLER_WALKED_IN"
        - `Walk Speed` = 0.5
        - `Walk Acceleration` = 1.5
        - `Angular Speed` = 70
        - `Register With Seat Manager` = false
      - **NPCApproachPlayer**
        - `Trigger Flag` = "FLAG_TIME_WARNING"
        - `Completion Flag` = "FLAG_MILLER_WARNING_DONE"
        - `On Arrival Set Flag` = "FLAG_WARNING_MILLER_AT_PLAYER"
        - `Unlock Player On Flag` = "FLAG_MILLER_WARNING_DONE"
        - `Free Roam HUD` = FreeRoamHUDController @ UI/FreeRoamUI
      - mixamorig:Hips _(inert; 25 objs)_
      - NavySuitChar_Body _(inert; 1 objs)_
    - BlobShadow_Miller  _(inert; 2 objs)_
  - **ElaraRoot**
    - **CharacterShadowController**
      - `Target` = Transform @ CharacterObjects/ElaraRoot/WindbreakerChar_Mixamo (1)
      - `Shadow Transform` = Transform @ CharacterObjects/ElaraRoot/BlobShadow_Elara
      - `Ground Mask` = groundMask
    - **WindbreakerChar_Mixamo (1)**
      - **CharacterKnowledgeLog**
        - `Character ID` = "ELARA"
        - `Patience Decrement` = 0.25
        - `Inquiry Patience Decrement` = 0.125
      - **CharacterInteractor**
        - `Inquiry Key` = E
        - `Confront Key` = C
        - `Cancel Key` = Escape
        - `Proximity Radius` = 1
        - `Evaluator` = CombinationEvaluator @ GameManagers_Scene/CombinationEvaluator
      - NavMeshAgent: Radius=0.2; Speed=1.4; Acceleration=6; Angular Speed=60; Height=1.8
      - **CharacterRoomPresence**
        - `Trigger Flag` = "FLAG_ELARA_IN_IR"
        - `Exit Marker` = Transform @ CharacterObjects/SuspectsPoints/SuspectExitPoint
        - `Destination Marker` = Transform @ CharacterObjects/SuspectsPoints/SuspectSpawnPoint 
        - `Origin Marker` = Transform @ CharacterObjects/SuspectsPoints/SuspectEvictionPoint
        - `Walk Speed` = 3
        - `Walk Acceleration` = 6
      - **NPCSeatedBehaviour** (Assets/Scripts/Animation/NPCSeatedBehaviour.cs)
        - `Type To Sit Clip` = **Sitting** `Assets/Animations/Sitted/Sitting.fbx`
        - `Seated Idle Clip` = **Sitting Idle** `Assets/Animations/Sitted/Sitting Idle.fbx`
        - `Stand Up Clip` = **Stand Up** `Assets/Animations/Sitted/Stand Up.fbx`
      - **PatienceCooldownHandler**
        - `Cooldown Hours` = 2
        - `Depletions Before Warning` = 2
        - `On Depletion Warning Flag` = "FLAG_MILLER_ELARA_WARNING_SEQUENCE"
        - `Max Depletions` = 3
        - `On Depletion Limit Reached Flag` = "FLAG_MILLER_ANGRY_SEQUENCE"
        - `Cooldown Dialogue` = **ELARA_LOW_PATIENCE** `Assets/Data/Narrative Dialogue/ELARA_LOW_PATIENCE.asset`
      - **CharacterAnimationHandler** (Assets/Scripts/Animation/CharacterAnimationHandler.cs)
        - `Config` = **Elara** `Assets/Animations/Elara.asset`
      - mixamorig:Hips _(inert; 41 objs)_
      - WindbreakerChar_Body _(inert; 1 objs)_
      - WindbreakerChar_Hair _(inert; 1 objs)_
    - BlobShadow_Elara _(inert; 2 objs)_
  - **KaeRoot**
    - **CharacterShadowController**
      - `Target` = Transform @ CharacterObjects/KaeRoot/SkeletonChar_Mixamo (2)
      - `Shadow Transform` = Transform @ CharacterObjects/KaeRoot/BlobShadow_Kae
      - `Ground Mask` = groundMask
    - **SkeletonChar_Mixamo (2)**
      - **CharacterKnowledgeLog**
        - `Character ID` = "KAE"
        - `Patience Decrement` = 0.25
        - `Inquiry Patience Decrement` = 0.125
        - `On Patience Depleted Flag` = "FLAG_KAE_PATIENCE_DEPLETED"
      - **CharacterInteractor**
        - `Inquiry Key` = E
        - `Confront Key` = C
        - `Cancel Key` = Escape
        - `Proximity Radius` = 1
        - `Evaluator` = CombinationEvaluator @ GameManagers_Scene/CombinationEvaluator
      - NavMeshAgent: Radius=0.2; Speed=1.4; Acceleration=3; Angular Speed=60; Height=1.8
      - **CharacterRoomPresence**
        - `Trigger Flag` = "FLAG_KAE_IN_IR"
        - `Exit Marker` = Transform @ CharacterObjects/SuspectsPoints/SuspectExitPoint
        - `Destination Marker` = Transform @ CharacterObjects/SuspectsPoints/SuspectSpawnPoint 
        - `Origin Marker` = Transform @ CharacterObjects/SuspectsPoints/SuspectEvictionPoint
        - `Walk Speed` = 3
        - `Walk Acceleration` = 6
      - **NPCSeatedBehaviour**
        - `Type To Sit Clip` = **Sitting** `Assets/Animations/Sitted/Sitting.fbx`
        - `Seated Idle Clip` = **Sitting Idle** `Assets/Animations/Sitted/Sitting Idle.fbx`
        - `Stand Up Clip` = **Stand Up** `Assets/Animations/Sitted/Stand Up.fbx`
      - **PatienceCooldownHandler**
        - `Cooldown Hours` = 2
        - `Depletions Before Warning` = 2
        - `On Depletion Warning Flag` = "FLAG_MILLER_KAE_WARNING_SEQUENCE"
        - `Max Depletions` = 4
        - `On Depletion Limit Reached Flag` = "FLAG_MILLER_ANGRY_SEQUENCE"
        - `Cooldown Dialogue` = **KAE_LOW_PATIENCE** `Assets/Data/Narrative Dialogue/KAE_LOW_PATIENCE.asset`
      - **CharacterAnimationHandler**
        - `Config` = **Kae** `Assets/Animations/Kae.asset`
      - mixamorig:Hips _(inert; 25 objs)_
      - SkeletonChar_Body _(inert; 2 objs)_
    - BlobShadow_Kae _(inert; 2 objs)_
  - **BuckleyRoot**
    - **CharacterShadowController**
      - `Target` = Transform @ CharacterObjects/BuckleyRoot/PoliceOfficer_Mixamo (1)
      - `Shadow Transform` = Transform @ CharacterObjects/BuckleyRoot/BlobShadow_Buckley
      - `Ground Mask` = groundMask
    - **PoliceOfficer_Mixamo (1)**
      - NavMeshAgent: Radius=0.2; Speed=1.4; Acceleration=3; Angular Speed=60; Height=1.8
      - **CharacterRoomPresence**
        - `Trigger Flag` = "FLAG_SUSPECT_IN_IR"
        - `Exit Marker` = Transform @ CharacterObjects/BuckleyPoints/BuckleyExitPoint
        - `Destination Marker` = Transform @ CharacterObjects/BuckleyPoints/BuckleySpawnPoint
        - `Register With Seat Manager` = false
      - **NPCLocomotionDriver**
      - **FootstepAudio**
        - `Walk Clips` [4]: `Assets/Sound/SFX/Footsteps/` -> step_00, step_01, step_02, step_03
        - `Base Volume` = 0.03
        - `Sfx Mixer Group` = **SFX** `Assets/MasterMixer.mixer`
        - `Spatial` = true
      - **WorldObjectInteractor**
        - `Object Data` = **WorldObject_Buckley** `Assets/Data/WorldObjectData/WorldObject_Buckley.asset`
        - `Proximity Radius` = 1
        - `Disable When Exhausted` = false
        - `Disable Flag` = ""
      - mixamorig:Hips _(inert; 25 objs)_
      - PoliceOfficer_Body _(inert; 1 objs)_
    - BlobShadow_Buckley _(inert; 2 objs)_
  - **JulianRoot**
    - **CharacterShadowController**
      - `Target` = Transform @ CharacterObjects/JulianRoot/Detective_Model_Mixamo
      - `Shadow Transform` = Transform @ CharacterObjects/JulianRoot/BlobShadow_Julian 
      - `Max Distance` = 2
      - `Ground Mask` = groundMask
      - `Max Alpha` = 1
      - `Min Alpha` = 0.5
    - **Detective_Model_Mixamo**  tag:Player
      - CharacterController: Height=1.8; Radius=0.2; Center=(0,1,0)
      - **PlayerController** (Assets/Scripts/Core/PlayerController.cs)
        - `Move Speed` = 2.5
        - `Run Speed` = 4
        - `Rotation Speed` = 8
        - `Speed Smooth Time` = 0.15
        - `Turn Trigger Threshold` = 12
      - **FallSequenceController** (Assets/Scripts/Animation/FallSequenceController.cs)
        - `Trigger Slip Event ID` = "FLAG_LOCKED_ROOM_SEQUENCE_STARTED"
        - `Falling Down Clip` = **FallingDown** `Assets/Animations/Falling/Y Bot@FallingDown.fbx`
        - `Fallen Idle Clip` = **Sleeping Idle** `Assets/Animations/Falling/Y Bot@Sleeping Idle.fbx`
        - `Standing Up Clip` = **Standing Up** `Assets/Animations/Falling/Y Bot@Standing Up.fbx`
      - **FootstepAudio**
        - `Walk Clips` [4]: `Assets/Sound/SFX/Footsteps/` -> step_00, step_01, step_02, step_03
        - `Run Clips` [4]: `Assets/Sound/SFX/Footsteps/` -> step_00, step_01, step_02, step_03
        - `Base Volume` = 0.05
        - `Volume Range` = (0.85,1)
        - `Sfx Mixer Group` = **SFX** `Assets/MasterMixer.mixer`
        - `Spatial` = true
      - Detective_Body _(inert; 1 objs)_
      - Detective_Glasses _(inert; 1 objs)_
    - BlobShadow_Julian  _(inert; 2 objs)_
  - MillerPoints _(inert; 3 objs)_
  - BuckleyPoints _(inert; 3 objs)_
  - SuspectsPoints _(inert; 4 objs)_
  - JulianReturnSpawnPoint _(inert; 1 objs)_
- **Door_Trigger_CR_ER_OUTLINE**
  - **InteractableProximityOutline**
    - `Detection Radius` = 0.8
    - `Target Object` = GO Door_Trigger_CR_ER_OUTLINE
- Blueprint_Floor [INACTIVE] _(inert; 1 objs)_
- Light Probe Group_LR _(inert; 1 objs)_
- Light Probe Group_ER _(inert; 1 objs)_
- Light Probe Group_CR _(inert; 1 objs)_
- Light Probe Group_IR _(inert; 1 objs)_
- Light Probe Group _(inert; 1 objs)_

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

## LogicChainDatabase x1
`Assets/Data/Chains`: LogicChainDatabase  _(no rule: add to Rules to expand)_

## EvidenceInteractionDatabase x1
`Assets/Data/Interactions`: EvidenceInteractionDatabase  _(no rule: add to Rules to expand)_

## SlipEventDatabase x1
`Assets/Data/Slips`: SlipEventDatabase  _(no rule: add to Rules to expand)_

## NarrativeDialogueData x6
asset | Sequence ID | Pages | On Complete Set Flag | Is Repeatable
MILLER_BRIEF_00 | "MILLER_BRIEF_00" | [3] | "MILLER_BRIEF_00_COMPLETE" | false
MILLER_BRIEF_01 | "MILLER_BRIEF_01" | [5] | "MILLER_BRIEF_01_COMPLETE" | false
MILLER_PLAYER_FIRED | "MILLER_PLAYER_FIRED" | [1] | "FLAG_MILLER_PLAYER_FIRED" | false
MILLER_LOW_PATIENCE | "MILLER_LOW_PATIENCE" | [2] | "" | true
ELARA_LOW_PATIENCE | "ELARA_LOW_PATIENCE" | [2] | "" | true
KAE_LOW_PATIENCE | "ELARA_LOW_PATIENCE" | [2] | "" | true

## StarterInventoryLoader x1
`Assets/Data`: StarterInventory  _(no rule: add to Rules to expand)_

## FlagNarrativeRule x3
`Assets/Data/Narrative Dialogue/Flag Narrative Rules/CONFESSION KAE`: FlagNarrativeRule_CONFESSION, FlagNarrativeRule_E14R_ACQUIRED, FlagNarrativeRule_OBTANING_F1_EVENT_TIME  _(no rule: add to Rules to expand)_

## ComputerUnlockDatabase x1
`Assets/Data/Computer`: ComputerUnlockDatabase  _(no rule: add to Rules to expand)_

## WorldObjectData x6
- **WorldObject_LockedDoor**: Object ID="LOCKED_DOOR"; Display Name="LOCKED DOOR"; Actions=[2]; Required Flag=""
- **WorldObject_Interrogation_Door**: Object ID="INTERROG_DOOR"; Display Name="INTERROGATION DOOR"; Actions=[1]; Required Flag=""
- **WorldObject_Bathroom_Door**: Object ID="BR_DOOR"; Display Name="Bathroom Door"; Actions=[2]; Required Flag=""
- **WorldObject_Stairs_Door**: Object ID="STAIRS_DOOR"; Display Name="Stairs"; Actions=[1]; Required Flag=""
- **WorldObject_Toilet**: Object ID="TOILET"; Display Name="Toilet"; Actions=[1]; Required Flag=""
- **WorldObject_Buckley**: Object ID="NPC_BUCKLEY"; Display Name="Officer Buckley"; Actions=[3]; Required Flag=""

## ChainResetPackage x5
- **BASE ChainResetPackageMillerConfrontation**: Trigger Flag[1]; Chains To Reactivate[8]; Flags To Clear[8]; Clear Trigger Flag After Reset[1]; Slip Events To Restore[8]
- ChainResetPackageMillerConfrontation_EXIT (trigger="FLAG_MILLER_CHAIN_RESTORE"): Trigger Flag: +["FLAG_MILLER_CHAIN_RESTORE"] -["FLAG_MILLER_COOLDOWN_COMPLETE"]
- ChainResetPackageMillerAngrySequence (trigger="FLAG_MILLER_ANGRY_SEQUENCE"): Trigger Flag: +["FLAG_MILLER_ANGRY_SEQUENCE"] -["FLAG_MILLER_COOLDOWN_COMPLETE"]; Clear Trigger Flag After Reset: +[false] -[true]
- ChainResetPackageWarningDone (trigger="FLAG_MILLER_WARNING_RESTORE"): Trigger Flag: +["FLAG_MILLER_WARNING_RESTORE"] -["FLAG_MILLER_COOLDOWN_COMPLETE"]; Flags To Clear: +["FLAG_MILLER_WARNING_DONE", "FLAG_MILLER_WALKED_IN", "FLAG_WARNING_MILLER_AT_PLAYER"] ; Slip Events To Restore: +[MILLER_WARNING_DONE] 
- ChainResetPackageWarningMillerAtPlayer (trigger="FLAG_WARNING_MILLER_AT_PLAYER"): Trigger Flag: +["FLAG_WARNING_MILLER_AT_PLAYER"] -["FLAG_MILLER_COOLDOWN_COMPLETE"]; Chains To Reactivate: -[MILLER_CONFRONTATION_00]

## CharacterAnimationConfig x2
- **Elara**: Flag Bindings=[9] "FLAG_ELARA_GUN_REACTION"/Sitting Disbelief, "FLAG_ELARA_MOON_ADDICTION"/Sitting Rubbing Arm, "FLAG_ELARA_DREAM"/Sitting Talking, "FLAG_ELARA_NOT_USING_MEDICATION"/Sitting Idle Variation, "FLAG_ELARA_NOT_USING_MEDICATION"/Sitting Idle Variation, "FLAG_ELARA_AWARE_KAE_CRIMINAL_AREA"/Sitting Disbelief, "FLAG_ELARA_AWARE_KAE_CONFESSED"/Sitting Disbelief, "FLAG_ELARA_AWARE_KAE_CRIMINAL_HISTORY"/Sitting Rubbing Arm, "FLAG_HOODIE_OWNERSHIP"/Sitting Idle Variation
- _empty after filtering: Kae_

## WorldObjectActionData x10
asset | Action ID | Action Label | Required Evidence I Ds | On Success Fire Slip Event | On Success Set Flag | Consume On Success
Action_LockedRoom_Open | "LOCKEDDOOR_OPEN" | "Open Door" | [1] "KEYS" | "" | "FLAG_LOCKEDDOOR_OPEN" | true
Action_Locked_Room_LDN | "LOCKEDDOOR_LDN" | "Write Note to Captain" | [0] | "FLAG_LDN_ACQUIRED" | "" | true
Action_IntDoor_Open | "INTDOOR_OPEN" | "Open Door" | [0] | "" | "" | false
Action_Bathrooom_Dream | "BATHROOM_DREAMSEQ" | "Force Door Open" | [2] "E15", "AI" | "" | "FLAG_BR_DOOR_OPEN" | true
Action_Bathrooom_KEYS | "BATHROOM_KEYS" | "Open Door" | [1] "KEYS" | "" | "FLAG_BR_DOOR_OPEN" | true
Action_StairsDoor_Open | "STAIRSDOOR_OPEN" | "Open Door" | [0] | "" | "" | false
Action_Toilet_Flush | "TOILET_FLUSH" | "Flush Toilet" | [0] | "" | "FLAG_TOILET_FLUSH" | false
Action_Greeting_Buckley | "GREET_BUCKLEY" | "Greet Officer" | [0] | "" | "" | true
Action_Help_Lost_Buckley | "HELP_LOST_BUCKLEY" | "I feel lost not really knowing what to do... " | [0] | "" | "" | false
Action_Help_Suspects_Buckley | "HELP_SUSPECTS_BUCKLEY" | "Any tips on how to deal with the suspects ? " | [0] | "" | "" | false

---
# UNWIRED REFS (null, not marked as expected)
- `CharacterRoomPresence.Character Renderer` x5 @ CharacterObjects/MillerRoot/NavySuitChar_Mixamo (1), CharacterObjects/ElaraRoot/WindbreakerChar_Mixamo (1), CharacterObjects/KaeRoot/SkeletonChar_Mixamo (2), _+1 more_
- `CharacterRoomPresence.Origin Marker` x3 @ CharacterObjects/MillerRoot/NavySuitChar_Mixamo (1), CharacterObjects/BuckleyRoot/PoliceOfficer_Mixamo (1)
- `GlobalUIInputHandler.Inventory Panel` x1 @ UI
- `InteractableProximityOutline.Target Object` x7 @ MainArchitecture/Doors/DoorHinge_LR/Door_LR, MainArchitecture/Doors/DoorHinge_IR/Door_IR, MainArchitecture/Doors/DoorHinge_BR/Door_BR, _+4 more_
- `ReadModeQuickAccessInteractable.Inventory Panel` x3 @ RoomGroup_ER/Props_ER/THIS, RoomGroup_IR/Props_IR/documentsfolder_IR (1), RoomGroup_OR/Props_OR/documentsfolder_OR (1)
- _13 more nulls on fields in ExpectedNullFields (ignored)_
