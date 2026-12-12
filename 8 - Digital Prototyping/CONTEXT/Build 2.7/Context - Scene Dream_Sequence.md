<!-- Scene context dump. Simple fields (number/bool/string/enum/vector/mask) that are NOT listed equal the
component's default (field initializer / Reset, as when freshly added) - Diff/Signal modes. References and non-empty
arrays are always listed. Unwired (null) refs are summarized at the end, not inline. [...] = omitted on purpose. -->
_Mode: SignalOnly | walked: 7 | collapsed: 77 | custom scripts: 9 | missing scripts: 0 | unexpected nulls: 2 | expected nulls: 0 | referenced assets: 1_

# SCENE: Dream_Sequence   (Assets/Scenes/Dream_Sequence.unity)

- **DreamBootstrap **
  - **DreamSceneBootstrap** (Assets/Scripts/Narrative/DreamSequence/DreamSceneBootstrap.cs)
- **DreamEnding **
  - **DreamCompleteSignaller** (Assets/Scripts/Narrative/DreamSequence/DreamCompleteSignaller.cs)
- **DialogueUI**  layer:UI
  - UIDocument: Panel Settings=ScalePanelSettings; Source Asset=DialoguePanel
  - **DialogueUI** (Assets/Scripts/UI/DialogueUI.cs)
- **SaveIndicatorUI**  layer:UI
  - UIDocument: Panel Settings=PanelSettings; Source Asset=SaveIndicator; Sorting Order=30
  - **SaveIndicatorController** (Assets/Scripts/UI/SaveIndicatorController.cs)
- **Main Camera**  tag:MainCamera
  - **IsometricCamera** (Assets/Scripts/Core/IsometricCamera.cs)
    - `Follow Target` = Transform @ Detective_Model_Mixamo
    - `Position Offset` = (-20,20,0)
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
  - **FootstepAudio** (Assets/Scripts/Audio/FootstepAudio.cs)
    - `Walk Clips` [6]: `Assets/Sound/SFX/Footsteps/Water/` -> step_water_00, step_water_01, step_water_02, step_water_03, step_water_04, step_water_05
    - `Run Clips` [6]: `Assets/Sound/SFX/Footsteps/Water/` -> step_water_00, step_water_01, step_water_02, step_water_03, step_water_04, step_water_05
    - `Base Volume` = 0.2
    - `Volume Range` = (0.85,1)
    - `Sfx Mixer Group` = **SFX** `Assets/MasterMixer.mixer`
    - `Spatial` = true
  - Detective_Body _(inert; 1 objs)_
  - Detective_Glasses _(inert; 1 objs)_
- **Entity**
  - CapsuleCollider: Is Trigger=true; Height=1.8; Center=(0,1,0)
  - **NarrativeSequenceTrigger** (Assets/Scripts/Narrative/NarrativeSequenceTrigger.cs)
    - `Sequence Data` = **ENTITY_DIALOGUE** `Assets/Data/Narrative Dialogue/ENTITY_DIALOGUE.asset`
    - `Interact Key` = E
    - `Prompt Label` = "Talk"
    - `Required Flag` = ""
    - `Flag Missing Message` = "Nothing to do here yet."
    - `Override Repeat` = false
  - Beta_Joints _(inert; 1 objs)_
  - Beta_Surface _(inert; 1 objs)_
  - mixamorig:Hips _(inert; 65 objs)_
- Point Light _(inert; 1 objs)_
- Floor_02_DS _(inert; 1 objs)_
- Wall_01_DS _(inert; 1 objs)_
- Wall_03_DS _(inert; 1 objs)_
- Wall_02_DS _(inert; 1 objs)_
- Wall_00_DS _(inert; 1 objs)_
- Audio_Source_Ambience _(inert; 1 objs)_
- Light Probe Group _(inert; 1 objs)_

---
# APPENDIX: Referenced assets (digest, read the asset for full content)

## NarrativeDialogueData x1
asset | Sequence ID | Pages | On Complete Set Flag | Is Repeatable
ENTITY_DIALOGUE | "ENTITY_DIALOGUE" | [3] | "FLAG_DREAM_EXPERIENCED" | false

---
# UNWIRED REFS (null, not marked as expected)
- `DialogueUI.Evaluator` x1 @ DialogueUI
- `DialogueUI.Retriever` x1 @ DialogueUI
