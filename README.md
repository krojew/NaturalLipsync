# Natural Lipsync

Natural Lipsync animates the mouths of MetaHuman and other face rigs from speech. Each voice-over line is baked once per language, in the editor or during the cook, and then plays in sync with its audio. Lines without a bake, live audio such as voice chat or a microphone, and text with no audio at all are animated at runtime.

## Contents

- [Terms](#terms)
- [Requirements](#requirements)
- [Installation](#installation)
- [Your first line on a MetaHuman](#your-first-line-on-a-metahuman)
- [Other faces: ARKit, morph targets and jaw bones](#other-faces-arkit-morph-targets-and-jaw-bones)
- [The pose-map editor](#the-pose-map-editor)
- [Layer profiles](#layer-profiles)
- [Playing lines](#playing-lines)
- [Transcripts](#transcripts)
- [Choosing how lines are baked](#choosing-how-lines-are-baked)
- [Bake scope, storage and the cache](#bake-scope-storage-and-the-cache)
- [Reviewing lines](#reviewing-lines)
- [Validators](#validators)
- [Baking from the command line](#baking-from-the-command-line)
- [Localization](#localization)
- [Languages and language packs](#languages-and-language-packs)
- [Text without audio](#text-without-audio)
- [Live audio](#live-audio)
- [Face modes](#face-modes)
- [Emotions](#emotions)
- [Line events](#line-events)
- [Extra face layers](#extra-face-layers)
- [Sequencer](#sequencer)
- [Generated line cues](#generated-line-cues)
- [Body gestures](#body-gestures)
- [Cutting gesture clips from takes](#cutting-gesture-clips-from-takes)
- [StreamingADA: live A3 and B3 bakes](#streamingada-live-a3-and-b3-bakes)
- [Cooking and shipping](#cooking-and-shipping)
- [Performance](#performance)
- [Console variables](#console-variables)
- [Troubleshooting](#troubleshooting)
- [Third-party notices](#third-party-notices)

## Terms

- **Line**: one piece of voice-over, usually a sound wave. A localized line has one wave per culture.
- **Culture**: the language a wave is in, such as `en`, `en-us` or `pl`. Natural Lipsync settings write cultures in lowercase, with `-` between the parts.
- **Transcript**: the words spoken in a line, as text.
- **Phone**: one speech sound, such as the "m" in "mat". Natural Lipsync shapes the mouth from phones.
- **Bake**: the analysis that turns a line's audio and transcript into a lip-sync **track**. Bakes are kept in the derived-data cache (DDC), the engine's cache of built data, so a line bakes again only when something it was made from changes.
- **Backend**: the method a bake uses. Each has a short ID that starts with `B`, such as `B2`. A baked line gets a **tier**: `Bronze`, `Light`, `Silver` or `Gold`, from lowest to highest.
- **Live analysis**: animation made from audio while it plays, for audio without a bake. Its tiers are `A1` and `A3`.
- **Bake paths**: the content folders whose waves get lip sync. A wave anywhere else gets none unless you lock it (see "Locking a line").
- **Phone sets**: the alphabets phones are written in. IPA is the International Phonetic Alphabet, MFA the phone set of the Montreal Forced Aligner and ARPAbet the one of the CMU Pronouncing Dictionary.
- **Mouth channels**: the 26 values Natural Lipsync drives a face with, such as `JawOpen`, `LipsPucker` and `TongueTipUp`. Property names call them LSA channels (`LsaChannels`, `LsaOffsets`, `LP_LsaRigDefault`).
- **GUI controls**, **DNA** and **RigLogic**: a MetaHuman face is moved by GUI controls, the face-board controls an animator keys, such as `CTRL_C_jaw.ty`. The face's DNA file describes its rig, and RigLogic, an Animation Blueprint node, turns the GUI controls into the raw control curves (`CTRL_expressions_*`) that deform the face.
- **Rig profile**: a data asset that describes one face rig (a MetaHuman face, an ARKit-52 face, morph targets or a jaw bone). Its **pose map** is the table that turns the mouth channels into the rig's own controls.
- **Layer profile**: a data asset that decides how speech is layered over your own facial animation, which emotions the face can show and what each LOD of the face leaves out.
- **Face mode**: how much of the face Natural Lipsync takes over at a given moment: `Gameplay`, `Dialogue`, `Cinematic` or `Off`.

## Requirements

- RigLogic, Data Validation and Chooser, which Natural Lipsync enables along with itself.
- NNERuntimeORT and StreamingADA (Beta), which Natural Lipsync also enables when the engine has them, but does not require. NNERuntimeORT's CPU runtime runs the forced aligner of full bakes. StreamingADA is used only by the two opt-in features that run its model, live A3 and B3 bakes (see "StreamingADA: live A3 and B3 bakes"). A project that disables them in Edit > Plugins loses those features and nothing else.
- AudioCapture, only for the microphone source. Enable it yourself in Edit > Plugins.
- For full bakes, an aligner model that you download yourself (step 2 of the walkthrough).

## Installation

1. Install Natural Lipsync from Fab into your engine, or copy the `NaturalLipsync` folder into your project's `Plugins` folder and build the project.
2. Open Edit > Plugins, find Natural Lipsync in the Animation category, enable it and restart the editor.
3. Blueprint needs nothing more. C++ code adds the modules it calls to the dependencies in its `Build.cs`: `NaturalLipsyncRuntime` (the component and clocks), `NaturalLipsyncCore` (tracks, settings and enums), `NaturalLipsyncGestures` for gesture playback, and in editor modules `NaturalLipsyncBake` (the line-metadata adapter and story-line provider interfaces), `NaturalLipsyncEditor` (the editor script functions) and `NaturalLipsyncGesturesEditor` (cutting gesture clips).

The plugin's own content, the language packs with their lexicons and two layer profiles, is under `/NaturalLipsync/`. The Content Browser shows it once Show Plugin Content is on in its Settings menu.

The plugin adds these settings pages:

| Settings page | Location | Stored in |
|---|---|---|
| Natural Lipsync | Project Settings > Plugins | `DefaultGame.ini` |
| Natural Lipsync Bake | Project Settings > Plugins | `DefaultEditor.ini` |
| Natural Lipsync Live | Project Settings > Plugins | `DefaultGame.ini` |
| Natural Lipsync Gestures | Project Settings > Plugins | `DefaultGame.ini` |
| Natural Lipsync Gesture Cuts | Project Settings > Plugins | `DefaultEditor.ini` |
| Natural Lipsync ADA | Project Settings > Game | `DefaultGame.ini` |
| Natural Lipsync Bake (local) | Editor Preferences > General | per user, never shared |

It also adds a Natural Lipsync section to the Tools menu, with Coverage Matrix, Line Editor and Create project copy of the StreamingADA model, and a Natural Lipsync category to the Content Browser's Add menu, with Line Events and Lip-Sync Track assets.

## Your first line on a MetaHuman

One English line on a MetaHuman, baked and playing. You need a MetaHuman character in your project, a voice-over line in English as a WAV file, and the words it says.

### Step 1: Choose the folders that get lip sync

1. Open Edit > Project Settings and select Plugins > Natural Lipsync Bake.
2. Under Scope, click + next to `BakePaths` and pick the folder your voice-over goes into, for example `/Game/Dialogue`. Only waves under these folders get lip-sync data.
3. Check `SourceCulture`. It is the culture of every wave outside a `L10N` folder, `en` by default.
4. Under Backends, click + next to `CulturePolicies` and fill in the new row:
   - `Culture`: `en`.
   - `Backend`: Transcript alignment (B2). This is the full-quality bake: it aligns the transcript to the audio.
   - `LanguagePack`: `/NaturalLipsync/Languages/en-US/LP_en-US`. If the asset picker does not list it, turn on Show Plugin Content in the picker's settings.

A culture uses its own row, else the row of its language (`en` covers `en-us`), else a row whose `Culture` is `*`. Every other backend is described under "Choosing how lines are baked".

### Step 2: Download the aligner model

B2 needs a forced aligner: a phone-recognition model that finds when each phone of the transcript is spoken in the audio. The plugin does not include one. It is written for ZIPA models, which the ZIPA project publishes at https://huggingface.co/anyspeech under their own licenses.

1. On that page, open `zipa-small-crctc-300k` or `zipa-small-crctc-500k`. These are the CTC models the plugin is tested with, licensed CC BY 4.0 (check the terms on the repository page). `zipa-small-crctc-ns-700k` and the other `zipa-small-crctc-ns-` repositories have the same files and phones and load as well, but are licensed CC BY-NC-SA 4.0, for non-commercial use only.
2. Download its `model.onnx` and `tokens.txt` into a folder outside `Content` and `Plugins`, named after the repository, such as `C:/Models/<repository name>`. `model.int8.onnx` and `model.fp16.onnx` load as well. The token file, `tokens.txt` (or `vocab.json`), has to stay next to the model.
3. Open Edit > Editor Preferences, select General > Natural Lipsync Bake (local) and set `AlignerModelFile` to the `.onnx` file. This setting is stored per user, so everyone who bakes sets it on their own machine.
4. Check in Edit > Plugins that NNERuntimeORT is enabled. It runs the model.

The other ZIPA repositories do not work. The `noncausal`, `zipa-cr-` and `zipa-t-` repositories hold no ONNX CTC model the plugin can load.

Every machine that bakes or cooks needs the same model file (see "The derived-data cache"). Nothing else needs it. The model is never cooked, so players never download it, and Light lines, BX phone imports and live analysis work without it. Without a model, a line that would bake with B2 fails with "no aligner" rather than going Light. To bake without a model, send lines to Light with `LightRules` (see "Sending lines to Light").

### Step 3: Import the line

Drag the WAV file into a folder under your bake paths in the Content Browser, or use the Content Browser's Import button. Every wave imported or reimported under the bake paths gets Natural Lipsync Track user data, the asset user data that carries its lip sync. It is listed in the wave's Details panel under Advanced > Asset User Data.

Waves that were in the project before you set the bake paths have no such data yet. Add it to all of them with the commandlet, run from a command prompt in your engine's `Engine/Binaries/Win64` folder:

```
UnrealEditor-Cmd.exe <path to your .uproject> -run=NaturalLipsyncBake -AttachOnly
```

or to one wave at a time with Fix in the line editor (see "The line editor"), saving the wave afterward.

### Step 4: Give the line its transcript

The bake aligns the words of the line to its audio, so the line needs a transcript. It can come from any of these:

- **Subtitles.** Double-click the wave to open it, find `Subtitles` in its Details panel, add an entry and type the words into its `Text`. Save the wave.
- **A Dialogue Wave.** When a Dialogue Wave plays the wave through one of its context mappings, its spoken text is the transcript.
- **The line editor.** Right-click the wave and choose Natural Lipsync: Open Line Editor. Type the words into the box under the Transcript line, press Apply transcript, then use File > Save All. The text is stored as a line override in `/Game/NaturalLipsyncOverrides`.

A line without a transcript still bakes, at the Light tier: a simpler animation made from its audio alone.

### Step 5: Make a rig profile for the face

1. Right-click an empty spot in the Content Browser and choose Miscellaneous > Data Asset. In the class picker, choose `NaturalLipsyncMetaHumanRigProfile`, then name the asset, for example `RP_MyHero`.
2. Open it, set `SourceMesh` to the MetaHuman's face skeletal mesh and save.
3. Right-click the profile in the Content Browser and choose Natural Lipsync: Bake from Source Mesh. It reads the face's control tables from the DNA of the mesh.
4. Right-click it again and choose Natural Lipsync: Seed Initial Pose Map. It fills the empty pose map with the initial MetaHuman mapping of the mouth channels onto the face's controls.
5. Save the profile.

Natural Lipsync: Edit Pose Map opens the pose-map editor, where the mapping can be tuned later (see "The pose-map editor").

### Step 6: Add the node to the face Animation Blueprint

Natural Lipsync writes the face through one Animation Blueprint node, Natural Lipsync Apply. On a MetaHuman it goes right before the RigLogic node of the face's post-process Animation Blueprint.

1. Open the face skeletal mesh. Its Post Process Anim Blueprint, in the Details panel, is the Animation Blueprint to edit.
2. If that Animation Blueprint is engine or engine-plugin content, for example under `/MetaHumanCharacter/`, do not edit it. Duplicate it into a folder under `/Game`, set the face mesh's Post Process Anim Blueprint to the copy, save the mesh, and edit only the copy.
3. Open the Animation Blueprint and go to its AnimGraph. Right-click, search for Natural Lipsync Apply and add the node.
4. Put it between the RigLogic node and whatever fed it: the pose that went into RigLogic goes into the new node, and the new node's output goes directly into the RigLogic node's input pose, with nothing in between.
5. Connect the node's `RigLogicLodThreshold` pin to whatever sets the RigLogic node's LOD Threshold, so both stop at the same LOD. When the RigLogic node has no threshold, leave the pin at -1.
6. Compile and save.

The node can instead live in the face component's own Animation Blueprint, as long as its output feeds RigLogic directly. It drives the Natural Lipsync component of the actor that owns the face mesh. An actor with several Natural Lipsync components picks one with the node's `ComponentName`, in its Details panel.

### Step 7: Add the Natural Lipsync component

1. Open the Blueprint of the character that owns the face mesh. For a MetaHuman, that is the character Blueprint whose Face component holds the face mesh.
2. In the Components panel, click Add, search for Natural Lipsync and add it.
3. Select the new component and set `RigProfile` to the profile from step 5.
4. Leave `LayerProfile` empty. An empty one uses the project default, `/NaturalLipsync/Profiles/LP_MetaHumanDefault`, which is made for MetaHuman faces (see "Layer profiles").
5. Compile and save.

### Step 8: Bake and check the line

1. Open Tools > Natural Lipsync > Coverage Matrix and press Refresh. It lists every line under the bake paths, with a column per culture.
2. Select your line and press Bake selected. A full bake shows `Silver`, the tier of a transcript aligned to its audio. `No user data` means the wave got no lip-sync data in step 3, and `Light` with a reason such as `Light-A: NoTranscript` means the line baked without a transcript (step 4).
3. Double-click the line to open it in the line editor, which shows its waveform, phones and words. Press Play to hear it.

A bake leaves nothing to save: the track lives in the DDC, and the cook bakes the line again if the cache does not have it. In the editor, playing a line that was never baked starts a preview bake, which later plays use.

### Step 9: Play the line

In Blueprint, for example in the character's Event Graph:

1. Drag the Natural Lipsync component from the Components panel into the graph.
2. Drag from its pin and add Play Speech.
3. Set `Sound` to your wave and connect the face mesh component to `Attach To`, so the voice comes from the head.
4. Run Play Speech from an event, such as Begin Play or a key press, and play in the editor.

Play Speech plays the audio itself. It returns a handle for the line, and the audio component it made as `Out Audio`. Keep the handle in a variable to stop the line or ask about it later (see "Playing lines").

The same in C++, where `LineHandle` is an `FNaturalLipsyncHandle` member and `FaceMesh` the face's skeletal mesh component:

```cpp
#include "NaturalLipsyncComponent.h"

void AMyCharacter::Say(USoundBase* Line)
{
    const auto Lipsync = FindComponentByClass<UNaturalLipsyncComponent>();
    UAudioComponent* Audio = nullptr;
    LineHandle = Lipsync->PlaySpeech(Line, FaceMesh, nullptr, 0.f, Audio);
}
```

When the mouth stays still, run Validate Assets on the face mesh, its Animation Blueprint and the rig profile. It names a missing node, profile or bake; "Troubleshooting" has the fix.

## Other faces: ARKit, morph targets and jaw bones

The bake, the component and the Natural Lipsync Apply node work the same on every face. The rig profile and the layer profile are what change:

| Face | Rig profile class | What the node writes |
|---|---|---|
| MetaHuman | `NaturalLipsyncMetaHumanRigProfile` | RigLogic control curves |
| ARKit-52 blendshapes | `NaturalLipsyncArkitRigProfile` | The 52 ARKit curves |
| Other morph targets | `NaturalLipsyncMorphRigProfile` | One curve per morph target the profile lists |
| A jaw bone only | `NaturalLipsyncJawBoneRigProfile` | A rotation of the jaw bone |

Create each of them as in step 5 of the walkthrough: Miscellaneous > Data Asset, then the class from the table.

Faces other than MetaHumans need the other shipped layer profile. Set the component's `LayerProfile` to `/NaturalLipsync/Profiles/LP_LsaRigDefault`, or to your copy of it. The default, `LP_MetaHumanDefault`, groups controls by MetaHuman control name, which matches nothing on an ARKit or morph-target face, so such a face would not move.

These faces have no RigLogic node. Put the Natural Lipsync Apply node late in the face's AnimGraph, after the nodes that play your own facial animation and before Output Pose, so that it receives their curves as its incoming pose and nothing after it overwrites what it writes. Leave `RigLogicLodThreshold` at -1.

### ARKit-52 faces

1. Create a `NaturalLipsyncArkitRigProfile` data asset.
2. Right-click it and choose Natural Lipsync: Seed ARKit Profile. It fills the empty `ArkitCurves` list with the 52 ARKit names in Apple's order, and the empty pose map with an initial ARKit mapping, one entry per mouth channel.
3. If your face names its curves differently, with a prefix for example, rename the entries of `ArkitCurves` in the Details panel. Keep all 52 in Apple's order: the plugin finds shapes such as `jawOpen` by their place in the list. Seeding keeps a list that already holds 52 names, so the list can also be renamed before seeding.
4. Save, then check the pose map on your face (see "The pose-map editor"). Its weights are starting values. ARKit has no lip-to-teeth shape, so `LipsLabioDental` maps to `mouthRollLower` and the two `mouthUpperUp` shapes, and `tongueOut` is the only tongue shape.

The face mesh turns the curves into shapes as it does for any ARKit animation, for example through morph targets of the same names whose curves carry Morph Target curve metadata.

### Morph-target faces

1. Create a `NaturalLipsyncMorphRigProfile` data asset.
2. Under `Poses`, add one entry per morph target the mouth should use. `MorphTarget` is its name and `MaxWeight` the largest weight Natural Lipsync gives it (1 by default).
3. Set `SourceMesh` to the face mesh. It is optional, but with it the Rig profile validator checks that every pose has a curve flagged as a morph target on the mesh or its skeleton. The node writes curves, and the engine applies a curve to a morph target only through that metadata.
4. Right-click the profile, choose Natural Lipsync: Edit Pose Map and add the entries that map mouth channels onto your poses (see "The pose-map editor"). Morph-target profiles have no seed; Import JSON there can start from a file instead.
5. Save the profile.

### Jaw-bone faces

1. Create a `NaturalLipsyncJawBoneRigProfile` data asset.
2. Set `JawBone` to the name of the jaw bone, and `OpenRotation` to the local rotation that opens the mouth fully. Natural Lipsync adds that rotation scaled by `JawOpen`, so measure it on your rig: rotate the bone in the skeletal mesh editor until the mouth is fully open and read off the rotation.
3. Save.

Only `JawOpen` moves the bone, and nothing else is written. A jaw-bone profile has no pose map.

The node's `RigProfileOverride` pin, hidden by default, uses another rig profile than the component's. Show it in the node's Details panel.

## The pose-map editor

The pose map says how each mouth channel moves the rig: which GUI controls of a MetaHuman face, which of the 52 ARKit curves, or which poses of a morph-target face. Each entry maps one channel onto one output with a weight.

Open the editor with Natural Lipsync: Edit Pose Map in the right-click menu of a MetaHuman, ARKit or morph-target rig profile.

- The table has one row per entry: `Channel`, `Half`, `Output` and `Weight` (-2 to 2 on the slider). Four channels run from -1 to 1: `JawForward` (positive is forward), `JawSide` (positive is toward the character's left), `TongueBodyFrontBack` (positive is front) and `TongueWidth` (positive is wide). On those, `Half` 1 maps the positive side and -1 the negative side. Every other channel runs from 0 to 1 and uses `Half` 1.
- **Add entry** appends a row and **Remove selected** deletes the selected rows.
- **Validate** reports duplicate entries, outputs out of range, and outputs whose weights add up to more than 1.5 times their range.
- **Import JSON** replaces the pose map from a file, and **Export JSON** writes it out, sorted so that diffs stay readable. One bad entry fails an import and leaves the map as it was.
- **Seed initial proposal** fills an empty MetaHuman pose map, as Natural Lipsync: Seed Initial Pose Map does.
- The preview has a slider for each mouth channel and a viewport with the profile's `SourceMesh`, played through its post-process Animation Blueprint (with RigLogic on a MetaHuman). An ARKit profile has no source mesh, and a morph-target profile may leave it empty, so for them the viewport stays empty. The text beside it lists the outputs the sliders move. Reset channels puts every slider back to 0.

Every edit can be undone, and the editor saves nothing: save the rig profile to keep your changes.

Editor scripts reach the same actions through `UNaturalLipsyncRigProfileLibrary` (`unreal.NaturalLipsyncRigProfileLibrary` in Python, also in a headless editor): `BakeFromSourceMesh`, `SeedInitialPoseMap`, `ExportPoseMapJson` and `ImportPoseMapJson`. Each is one undo step and saves nothing.

The JSON file looks like this. `rig` is `MetaHuman`, `Arkit52` or `Morph`; `lsa` is a channel name; `output` is a GUI control (MetaHuman), one of the profile's ARKit curve names (ARKit) or a pose's morph target (Morph). Keys and names are case-sensitive.

```json
{
  "format": "naturallipsync-posemap",
  "version": 1,
  "rig": "MetaHuman",
  "entries": [
    { "lsa": "JawOpen", "half": 1, "output": "CTRL_C_jaw.ty", "weight": 1.0 }
  ]
}
```

The mouth channels are `JawOpen`, `JawForward`, `JawSide`, `LipsClose`, `LipsPress`, `LipsLabioDental`, `LipsPucker`, `LipsFunnel`, `LipsSpreadL`, `LipsSpreadR`, `LipsCornerPullL`, `LipsCornerPullR`, `LipsCornerDepressL`, `LipsCornerDepressR`, `LipsUpperLipRaiseL`, `LipsUpperLipRaiseR`, `LipsLowerLipDepressL`, `LipsLowerLipDepressR`, `LipsRollInUpper`, `LipsRollInLower`, `LipsCheekPuff`, `TongueTipUp`, `TongueTipOut`, `TongueBodyUp`, `TongueBodyFrontBack` and `TongueWidth`. `VoiceActivity` and `Loudness` can be read at runtime but not mapped.

## Layer profiles

A layer profile decides how speech and emotion combine with the pose coming into the node, which emotions the face can show, and what each LOD leaves out. The plugin ships two:

- `LP_MetaHumanDefault`, the project default, for MetaHuman faces. Its groups match MetaHuman GUI control names.
- `LP_LsaRigDefault`, for ARKit, morph-target and jaw-bone faces. Its groups list mouth channels.

Both are plugin content. To change one, duplicate it into a folder under `/Game` and edit the copy. Use it by setting it as a component's `LayerProfile`, or for every component without one, as `DefaultLayerProfile` in Project Settings > Plugins > Natural Lipsync.

### Groups

Each entry of `Groups` covers some of the face's controls:

- `GroupName`. The names `Jaw`, `Lips`, `Tongue` and `Teeth` are looked up by the LOD tiers and by Light-A playback, so keep them for those parts of the face.
- `Mode`, which says what reaches the controls:
  - `Override`: speech drives the controls while a line plays. Between lines they show the emotion pose.
  - `AdditiveClamped`: emotion adds on top of speech, during lines and between them, and the sum is clamped to each control's range.
  - `Passthrough`: the controls are left to your animation. Emotions never reach them; blinks are the only thing written there, on the `eye_blink` controls.
- `GuiControlPatterns` on a MetaHuman (with `*` wildcards, case-sensitive), or `LsaChannels` on other rigs. A MetaHuman control belongs to the first group with a matching pattern. On other rigs an output belongs to the group that lists the channel of its first pose-map entry. A control or output that no group covers is never written.
- `bMontageOwned`: the group gives way wherever the incoming pose carries its curves, as a montage's do.
- `bReapplyClosureAfterEmotion`: the lip closures, for sounds such as "m" and "f", are applied again after the emotions, so that an emotion pose cannot hold the lips apart. This happens on lines whose mouth comes from phones; a line played from baked per-frame curves gets it only when fusion ran on its bake (see "B3 bakes").
- `MaskFromLod`: the first LOD at which the group is no longer written; -1 means never.

`LP_MetaHumanDefault` has `Jaw` and `Lips` (`Override`, closures reapplied), `Tongue` (`Override`, masked from LOD 3), `Teeth` (`Override`, masked from LOD 7), `Corners` and `Cheeks` (`AdditiveClamped`), and `Brows` and `Eyes` (`Passthrough`, montage-owned). `LP_LsaRigDefault` has `Jaw` and `Lips` (`Override`, closures reapplied), `Corners` and `Cheeks` (`AdditiveClamped`) and `Tongue` (`Override`, masked from LOD 3).

A layer profile also holds the emotions and their default blend time (see "Emotions"), the LOD tiers (see "Performance") and the four gated layers (see "Extra face layers"). `DefaultRigProfileForValidation`, in Project Settings > Plugins > Natural Lipsync, is the rig profile that layer-profile validation checks against.

## Playing lines

`UNaturalLipsyncComponent` drives its actor's face. Each line it plays is a session with a handle (`FNaturalLipsyncHandle`). Functions run on the game thread unless marked thread-safe, and a handle that names no live session makes a function do nothing.

### Starting and stopping a line

- **Play Speech** (`PlaySpeech(Sound, AttachTo, Attenuation, StartTime, OutAudio)`) creates an audio component for the sound, binds the line to it and plays it. `Attenuation` and `StartTime` are among the node's advanced pins.
- **Play Speech With Params** (`PlaySpeechWithParams`) takes an `FNaturalLipsyncPlaySpeechParams` instead, which adds concurrency, an attach point name, volume and pitch multipliers, and whether the sound stops when the component it is attached to is destroyed.
- **Follow Audio Component** (`FollowAudioComponent(Playing, PlayIssuedSeconds, StartTime)`) follows audio another system plays, such as a dialogue plugin. Pass its audio component, `FPlatformTime::Seconds()` at the moment Play was called (0 when unknown) and the start time Play was given. The component never stops audio it follows.
- **Stop Speech** (`StopSpeech(Handle, BlendOutSeconds = 0.15)`) fades the line out and stops audio the component plays itself.

Without an audio device, as under `-nosound`, a line with a track still moves the mouth on real time, so a speaker nobody can hear stays in sync.

### Asking about a line

- **Get Speech State**: `Pending`, `Playing`, `Paused`, `Virtualized` or `Finished`. A handle the component does not know reports `Finished`.
- **Get Session Seconds**: how far into the line it is.
- **Get Active Tier**: what drives the line's mouth (see "What drives the mouth" below).
- **Get Channel** (thread-safe): one mouth channel of the face's current line as of the last tick, such as `JawOpen`, scaled by the line's weight. An Animation Blueprint can read it to drive something else from the mouth.

### Events

In Blueprint, select the component, find Events at the bottom of its Details panel and click + next to an event to add it to the graph. In C++, bind the dynamic multicast delegates.

- **On Speech Started**: once per line, on the tick it first plays.
- **On Speech Finished**: once per line, on the tick it finishes, or when the component ends play.
- **On Line Event** and **On Line Event Anticipated**: see "Line events".

### Lines without a track

A wave played with Play Speech that has no track is animated by live analysis of its audio (A1, or A3 when enabled; see "Live analysis tiers"). A followed line without one falls back to its text: the wave's subtitles, or the text given with Set Line Text (`SetLineText(Handle, Text, CultureOverride)`).

A MetaSound source or procedural wave never has a track: played ones are analyzed live and followed ones use their text. A Sound Cue resolves to its wave when it has one loaded wave player; with several, playback percent finds the wave that plays.

### What drives the mouth

Get Active Tier (`GetActiveTier(Handle)`) returns what drives a line's mouth, as of the last tick:

| Value | Source |
|---|---|
| `BakedPhones` | The baked phone timeline: B2, BL-T and BX phone imports. |
| `BakedHeavy` | The baked heavy lane, once loaded: per-frame face curves, which B3 bakes and BX ARKit imports produce. A heavy lane loads separately from the rest of its track (see "Performance"). |
| `BakedEnvelope` | A Light-A track's loudness envelope. |
| `TextS` | A phone timeline built from the line's text, or a B1 text bank's track for it, for Speak Text and for lines that fall back to their text. |
| `A1`, `A3` | Live analysis. |
| `A0` | Nothing: the mouth eases to rest. |
| `None` | The handle names no live session. |

`MarksS`, `AlignedS` and `A2` are reserved and do not occur in this version.

### Preloading and bake status

Prefetch Tracks (`PrefetchTracks(Sounds)`) starts loading the heavy lanes of lines a dialogue is about to play. Get Bake Status (`GetBakeStatus(Sound, Culture)`) tells whether a line has a track, with its tier, backend, Light reason, lock and placeholder state and culture; an empty culture means the voice-over culture. A cooked game holds only the culture it plays. In the editor, a line still baking its preview reports no track and the preview is requested, so a later call sees it.

### Other C++ functions

- `FollowVoiceAudio(Playing, Tap)` and `SetVoiceLevel(Handle, Level)` follow voice that your own voice integration plays, as the VOIP talker does (see "Voice chat").
- `UpdateWithoutTick()` does a tick's work for a component in a world that does not tick it, such as an editor world a sequence is scrubbed in.
- `GetTargetFaceMode()` returns the mode the last Set Face Mode asked for at once, where Get Face Mode reports it from the next tick.
- `SampleAt` and `SampleAtLayered` (thread-safe) sample a line's mouth channels at any session time, and `GetFaceSnapshot` copies what the component last published to the anim node.
- `GetSourceTapLevels` and `GetSourceTapDeviceId` report what a line's source tap has heard, for debugging audio routing.

### Multiplayer

Nothing is replicated: each machine starts its own lines, for example from your game's replicated dialogue event. Dedicated servers never load lip-sync data.

## Transcripts

A line takes the first transcript it finds:

1. Its line overrides, set in the line editor.
2. A Dialogue Wave whose context mapping plays the wave.
3. A registered line-metadata adapter (see below).
4. The wave's translated subtitles in the culture's `.locres`.
5. The wave's `Subtitles`.

A culture never falls back to the transcript of another culture.

Transcripts can hold tags:

- `<light>` sends the line to the Light tier.
- `<lang=fr>bonjour</lang>` marks a span in another culture. It uses that culture's language pack, found through `CulturePolicies` as a line's is.
- `<emotion=happy 0.5>` blends the emotion `happy` to weight 0.5 where the tag stands, over the layer profile's `DefaultEmotionBlendSeconds`; without a weight it is 1. The name is one of the layer profile's emotions (see "Emotions"). A line whose line events hold an `Emotion` event ignores its emotion tags.

Stage directions in `[ ]`, `( )` or `* *` on one line, and uppercase speaker labels such as `JOHN:` at the start of a line, are left out, so subtitles like `JOHN: [sighs] Fine.` bake as "Fine.". In text the player reads (adapters, `.locres` and subtitles), a tag is reported as a lint, since it would show on screen; put tags in the line editor's transcript instead.

**Your own dialogue system.** To feed transcripts, line categories, gameplay tags and moods from your own dialogue data, implement `INaturalLipsyncLineMetadataAdapter` (in `NaturalLipsyncBake`) and register it with `IModularFeatures::Get().RegisterModularFeature(INaturalLipsyncLineMetadataAdapter::GetModularFeatureName(), YourAdapter)` from an editor module. `GetLineMetadata` fills `FNaturalLipsyncLineMetadata` for a wave and culture, `GetVersionKey` changes whenever its answers for the same inputs could change (it is part of the bake key), `GetPriority` orders adapters, highest first, and `AppendCookDependencies` lists every package or file it read. Its tags are what `LightRules` tag queries match.

## Choosing how lines are baked

Every line under the bake paths bakes with one backend, chosen per line. The result's tier shows in the Coverage Matrix, per line and culture, and Get Bake Status returns it.

- **Silver**: phones aligned to the audio (B2, B3) or imported from another tool (BX). Every sound gets its own mouth shape where it is spoken, such as closed lips for "m", "b" and "p".
- **Gold**: a Silver line that someone reviewed and set to Gold in the line editor.
- **Light**: a simpler animation, from the text placed on loudness peaks (BL-T) or from the audio alone (BL-A).
- **Bronze**: phones from text alone, timed by the language pack's syllable rate, for text without audio (B1).

### Backends

| Backend | Tier | Needs | Plays as |
|---|---|---|---|
| Transcript alignment (B2) | Silver | Transcript, language pack, aligner model | Aligned phones |
| StreamingADA audio model (B3) | Silver | B2's needs, StreamingADA | MetaHuman face curves; aligned phones on other faces |
| Imported (BX) | Silver | An import file; ARKit files with a transcript also need the aligner model | Imported phones or ARKit curves |
| Light from text (BL-T, Light-T) | Light | Transcript, language pack | Phones placed on loudness peaks |
| Light from audio (BL-A, Light-A) | Light | Audio only | Jaw from loudness, closures at dips |
| Text only (B1) | Bronze | Text, runtime language pack | Phones timed by the pack's syllable rate |

Settings, the line editor and the Coverage Matrix's tooltips show each backend by the name in this table with its short ID after it, such as "Transcript alignment (B2)". Coverage Matrix cells, logs, bake reports, the bake key and the commandlet use the short ID or the names Light-T and Light-A.

### Backends by situation

| Situation | Use |
|---|---|
| Scripted dialogue with transcripts, in a culture with a pack | B2, the default |
| Cinematic or hero lines on MetaHuman faces | B3 per line or per culture; set Status to Gold once reviewed |
| Hero lines on other faces | B2, or BX from an ARKit capture |
| No transcript | Add one for B2; until then BL-A |
| A correct transcript that does not align | Confirm transcript in the line editor: BL-T |
| A culture without a pack | BX from external phone timings, else BL-A |
| Efforts, breaths, laughs, grunts, screams | Set the line's Category: BL-A |
| Barks or crowd lines you choose not to align | `LightRules`: BL-T |
| No aligner model on a baking machine | `LightRules`: BL-T and BL-A need none |
| Known text without audio | B1 text banks |
| Text or speech audio generated at runtime | No bake: Speak Text, or a stream with live analysis |
| Animation from another tool or a capture | BX |

### How a line's backend is picked

The first rule that applies picks the backend:

1. BL-T or BL-A chosen as the line's Backend in the line editor.
2. A `<light>` tag or a matching `LightRules` entry: BL-T if the transcript has phones, else BL-A.
3. An import file: BX.
4. Any other reason under "When a line goes Light" (no transcript, no pack, a non-verbal category, a transcript that does not fit the audio): BL-A.
5. B2 or B3 chosen as the line's Backend in the line editor, else the culture's `CulturePolicies` backend, else B2.

A B2 or B3 line that aligns with too little confidence then bakes BL-A. The commandlet's `-Backend` stands in for the line editor's choice in a report-only bake, and spells the Light backends `BLT` and `BLA`.

### Transcript alignment (B2)

The language pack turns the transcript into phones, and the aligner model finds when each one is spoken.

- **Needs:** a transcript, a policy row with a language pack, and the aligner model with NNERuntimeORT on every machine that bakes or cooks a line the DDC lacks. Without an aligner the line fails with "no aligner"; it never goes Light.
- **Result:** phones that drive every face type, moving the jaw, lips and tongue, or only the jaw on jaw-bone faces.
- **Cost:** an aligner pass per line, on the CPU. The model is never cooked, and switching model files bakes every line again.
- **Use it for:** scripted dialogue in a culture with a pack. It is the default, and it stands in for B3 when B3 cannot start.
- **Not for:** lines without a reliable transcript, cultures without a pack, or baking machines that cannot all have the model (use `LightRules` or a shared DDC).

**The aligner model** is a CTC phone model in ONNX format: a speech-recognition network that scores, for each short frame of audio, how likely every phone is (CTC, connectionist temporal classification, is the way such models are trained). The plugin is written for ZIPA models; step 2 of the walkthrough says which to download and which do not work. The model is never imported or cooked. In Editor Preferences > General > Natural Lipsync Bake (local), `bRefineBoundaries` (off by default) moves each phone boundary to the largest spectral change within half an aligner frame, and `PreferredAligner` names the aligner to use when more than one is registered (empty: the best available one).

### StreamingADA audio model (B3)

At bake time, Epic's StreamingADA network runs over the audio and writes MetaHuman face controls 50 times a second. B3 bakes B2's aligned phones as well.

- **Needs:** everything B2 needs, plus StreamingADA, the project copy of its model and a calibration clip (see "B3 bakes"). A line that goes Light under B2 goes Light under B3 too.
- **Result:** 79 controls of the mouth, jaw, tongue, nose, cheeks, brows and squints (no blinks), where phones drive only the jaw, lips and tongue. The line's Mood shapes them. Only MetaHuman faces have these controls; ARKit, morph-target and jaw-bone faces play the line's aligned phones instead. On a MetaHuman the phones also drive the lip press, lips-toward-teeth and suck-blow controls, which the model does not write.
- **Cost:** B2's work plus a model pass. Each of the `BakeSolverPoolSize` solvers (4 by default) holds its own copy of the model in memory. At runtime the curves load as a heavy lane within `NaturalLipsync.MaxResidentTrackKB`; a cooked game holds the curves, not the model.
- **Chosen:** never by default. Set `Backend` to B3 in a culture's `CulturePolicies` row, or pick it for one line as the line editor's Backend.
- **Use it for:** cinematic, close-up and hero lines on MetaHuman faces, especially lines with a Mood.
- **Not for:** ARKit, morph-target or jaw-bone faces, which get no more from B3 than from B2, or large sets of incidental lines, each of which adds a model pass and a heavy lane. DirectML results can differ between graphics cards, so a cook that must be byte-identical across machines sets `NaturalLipsync.Bake.ForceCpu 1`.

### Imported (BX)

The line takes its animation from a file another tool made. The file alone selects BX; the line editor and `-Backend` cannot. It wins over the automatic Light reasons, but not over a forced Light. Editing the file bakes the line again.

- **Phone timings** (TextGrid, phone CSV or JSON), in IPA, MFA or ARPAbet phones, become the phone timeline as written. No language pack or aligner is needed. `<emotion>` tags are dropped.
- **ARKit-52 curves** (CSV or JSON) become per-frame values of the 26 mouth channels, which every face type plays. ARKit has no lip-to-teeth shape and only `tongueOut` for the tongue. The first sample is the start of the wave. A transcript with phones is aligned as well, which needs the aligner model; without one the line fails.
- **Use it for:** cultures without a pack (TextGrids from the Montreal Forced Aligner, or hand-timed phones), ARKit performance capture, lines another tool already animated, and lines B2 aligns badly.
- **Not for:** lines B2 handles well, since each import is one more file per line and culture to keep in step with the audio.

To import, list one or more folders in `ImportRoots` (Project Settings > Plugins > Natural Lipsync Bake > Backends; relative paths start at the project folder). A line with a file at `<ImportRoots entry>/<culture>/<source package path>` with the extension `.TextGrid`, `.phones.csv`, `.phones.json`, `.arkit.csv` or `.arkit.json` bakes from it. For example, the Polish line of `/Game/Dialogue/Line01` reads `BXImports/pl/Game/Dialogue/Line01.TextGrid`. The folders are searched in order.

- TextGrids need a `phones` tier (optionally also `words`), as the Montreal Forced Aligner writes them.
- Phone CSVs need the columns `start`, `end` and `phone` (in seconds), or `start_ms`, `end_ms` and `phone`, with an optional first line `# phone_set=ipa|mfa|arpabet`.
- ARKit CSVs need a time column (`time`, `timestamp` or `Timecode`) and one column per ARKit-52 blendshape.

### Light from text (BL-T)

The pack times the transcript's phones at its syllable rate, and BL-T stretches that timing so that each vowel lands on a loudness peak of a voiced stretch. No model runs.

- **Needs:** a transcript, the line's language pack and voiced audio. Without them, or when the phones do not fit the line, it bakes BL-A.
- **Result:** phones that play like B2's, tongue included, timed from loudness peaks rather than recognized speech.
- **Chosen:** only on request, by a `<light>` tag, `LightRules`, the line editor's Backend, or Confirm transcript (which appends `<light>`).
- **Use it for:** correct transcripts that do not align, such as singing or shouting; barks and crowd chatter sent Light by folder, sound class or tag; machines without the aligner model.
- **Not for:** story lines. The Light in story validator flags them, and `bLightInStoryIsError` fails a shipping cook on them (see "Cooking and shipping").

### Light from audio (BL-A)

The audio alone: the jaw follows loudness, the lips close at dips between syllables, and with `bSpectralTilt` they also pucker or spread with the voice's balance of low and high frequencies. It is live A1's mapping, baked.

- **Result:** the jaw, lip closures and, with `bSpectralTilt`, lip shape. No tongue, teeth, lip-to-teeth contact, words or phones.
- **Chosen:** automatically for every Light reason except a forced Light with phones, and in place of BL-T when BL-T cannot run.
- **Use it for:** efforts, breaths, laughs, grunts and screams (set the line's Category), scratch voice-over without transcripts, and cultures without a pack.
- **Not for:** lines with a transcript in a culture with a pack, where B2 or BL-T shapes each sound.

### When a line goes Light

Each Light line carries its reason, which the Coverage Matrix shows (`Light-A: NoTranscript`):

| Reason | Cause |
|---|---|
| `ForcedLight` | A `LightRules` entry or a `<light>` tag. |
| `NonVerbal` | A non-verbal category (Effort, Breath, Laugh, Grunt, Scream), or a transcript of interjections only. |
| `NoTranscript` | No transcript from any source. |
| `NoLanguagePack` | No language pack for the culture. |
| `TranscriptMismatch` | The transcript's length does not fit the voiced audio: outside `TranscriptMismatchMinRatio` to `TranscriptMismatchMaxRatio` (0.5 and 3.0 by default). |
| `LowConfidence` | The whole line aligned with a confidence below `LineConfidenceThreshold` (0.1 by default). |

For the last two, fix the transcript, or press Confirm transcript in the line editor to bake the line as Light-T.

### Text only (B1)

The pack times the phones of a text at its syllable rate, with no audio. It is what Speak Text builds at runtime, made ahead of time by the text-bank build for each culture in `RuntimeLanguagePacks` (see "Text without audio"). Lines with audio never bake it.

Bank entries suit known string-table text that a character mouths without voice-over, and play without converting text at runtime. Text formatted at runtime (entries with `{placeholders}` still convert) and text outside string tables go through Speak Text directly.

### Sending lines to Light

`LightRules`, in Project Settings > Plugins > Natural Lipsync Bake > Light, send whole groups of lines to the Light tier without touching each one. Click + to add a rule and fill in any of:

- `Name`: the label bake reports use for the rule.
- `Folders`: content folders; lines under any of them match.
- `SoundClasses`: sound classes; a line whose sound class is one of them, or a child of one, matches.
- `TagQuery`: a gameplay tag query, matched against the tags a line-metadata adapter gives the line.

A rule matches when it uses at least one of these and every one it uses matches: the kinds combine with AND, the entries of one list with OR. A matching line bakes BL-T when its transcript has phones, else BL-A. Raise `LightRulesVersion` when the meaning of the rules changes without their text changing, such as when a sound class gets a new parent, so the affected lines bake again.

The Tuning settings on the same page adjust the bake:

| Setting | Default | What it does |
|---|---|---|
| `LowConfidenceThreshold` | 0.5 | A word or phone confidence below this counts as low. A Light-T track's word and phone confidences always stay below it. |
| `LineConfidenceThreshold` | 0.1 | An aligned line whose whole-line confidence is below this bakes BL-A with `LowConfidence`; 0 turns the check off. |
| `TranscriptMismatchMinRatio`, `TranscriptMismatchMaxRatio` | 0.5, 3.0 | Bounds on the voiced audio's length against the speech time the pack expects for the transcript (1 is an exact match). Slow, breathy takes run long, since breaths and tails count as voiced. |
| `bClosurePulses` | on | BL-A closes the lips at loudness dips of at least `ClosureMinDipDb` (5 dB) with at most `ClosureMaxHighBandShare` (0.3) of their energy above 3.5 kHz. |
| `bSpectralTilt` | off | BL-A shapes the lips from the voice's spectral tilt. |
| `PhoneEditToleranceMs` | 40 ms | A phone edit from the line editor applies again after a new bake only to a phone that starts within this distance of where the edited phone started. |

`HeavyEncoding`, under Format on the same page, is how new bakes store heavy lanes: `Delta8ChannelMajor` (the default) or `Raw8FrameMajor`.

## Bake scope, storage and the cache

### What the bake paths cover

Only waves under `BakePaths` get Natural Lipsync Track user data when imported, and only they bake during the cook. The editor bakes a line outside them only while it is locked or being locked, so a wave elsewhere in the project keeps its track by storing it (see "Locking a line").

A wave outside every `L10N` folder is in the `SourceCulture`; a wave under `L10N/<culture>/` is in that culture (see "Localization").

### Excluding lines

An excluded line never bakes and never moves a face, while its audio plays and its line events fire as usual: a radio voice or a machine with no face, for example. One wave is excluded in its user data, many with rules:

- **One wave:** open the wave, expand its Natural Lipsync Track entry under Advanced > Asset User Data and turn on `No lip sync`. On a source-culture wave it covers the line's localized waves too.
- **Many waves:** add `ExclusionRules` in Project Settings > Plugins > Natural Lipsync Bake > Scope. Each rule has a `Name` for reports and any of `Folders`, `SoundClasses` (a class or any of its children), `Assets` and `Patterns`, combined as in `LightRules`.

A pattern without `/` matches the wave's asset name (`*_Breath`, `Radio_*`); one with `/` matches its whole package name (`/Game/VO/*/Radio_*`). `*` matches any run of characters, `/` included, and `?` one character or none; case is ignored. A localized wave follows its source-culture wave: folders, assets and patterns match either of them, and the sound class is the source-culture wave's.

A cooked build learns about an exclusion only through the wave's lip-sync data, so an excluded wave under the bake paths keeps its user data. The line editor's Fix adds it to an excluded wave too.

### Locking a line

Each wave's Natural Lipsync Track user data has a `StorageMode`:

- `CookTime` (the default): the track is not saved with the wave. The editor and the cooker ask the bake service, which builds a bake key from the line's inputs, looks it up in the DDC and bakes only on a miss.
- `Stored`: the line is locked. Its track is saved in the wave's package, and nothing bakes it again until it is unlocked.

To lock a line, open it in the line editor and press Lock, then save the wave and the line override. Unlock returns it to cook-time bakes. A locked line takes no edits: to change its transcript or settings, Unlock it, edit, and press Bake now again. A wave outside the bake paths keeps its track only while it is locked; for such a wave, Bake now locks the line as it bakes it.

### The derived-data cache

The bake key covers the audio, the transcript, the language pack, the aligner model and token file, the line overrides, the relevant bake settings and the backend versions. For B3 it also covers the StreamingADA model, its measured delay, the lookahead, the runtime the bake runs on and the line's mood.

A shared DDC lets teammates and build machines reuse each other's bakes. Every machine must use the same aligner model file to share them. A cook machine with neither the cached key nor a model fails the lines that need forced alignment (B2) with "no aligner". `NaturalLipsync.Bake.UseDdc 0` bypasses the DDC, for debugging only.

### Placeholder voice-over

Temporary voice-over, such as scratch takes, goes under `PlaceholdersRoot` (Project Settings > Plugins > Natural Lipsync Bake > Scope, `/Game/NaturalLipsyncPlaceholders` by default; the Natural Lipsync Live page names the same folder, so keep the two equal). A cook leaves everything under it out unless it is given `-NaturalLipsyncCookPlaceholders`. A cooked package that references a placeholder is reported, as a warning, or as an error in a shipping cook. Tracks baked from a placeholder are marked as such: Get Bake Status reports `bPlaceholder`, and the Coverage Matrix has a Placeholder status. The bake settings warn when `PlaceholdersRoot` lies inside the bake paths, since lines there must not reach a shipping build.

The text-to-speech fields on the Natural Lipsync Live page (`PollyRegion`, `PollyEngine`, `ElevenLabsModel`, `AzureRegion`) and `PreviewVendorKeys` in the local bake settings are not read by any feature of this version.

## Reviewing lines

### The Coverage Matrix

Tools > Natural Lipsync > Coverage Matrix lists every line under the bake paths, with one column per culture, worst first. Press Refresh to read the lines. It asks the cache only, so it bakes nothing.

Each cell shows one of these, from worst to best:

| Status | Meaning |
|---|---|
| Missing | The line has no wave in that culture. |
| No user data | The wave has no Natural Lipsync Track user data. |
| Failed | The bake failed; the tooltip says why. |
| Stale | No cached bake for the current inputs, or a locked track baked from other inputs. |
| Placeholder | A track baked from placeholder voice-over. |
| Bronze, Light, Silver, Gold | The tier of the cached track. Light cells name their Light backend and reason, such as `Light-A: NoTranscript`. |
| Excluded | The line is excluded from lip sync. |

Locked lines carry `[Locked]`. The columns after the cultures show each line's worst confidence, its closure hit rate and its transcript lints.

- **Bake selected** bakes the selected lines that are not locked and caches their tracks. **Refresh selected** reads only the selected lines again, and **Cancel** stops a refresh.
- **Open in line editor**, or a double-click on a row, opens the first selected line in the culture the filter shows.
- **Export CSV** writes every line the last refresh read, whatever the filters and the selection, to `Saved/NaturalLipsync/Reports/Coverage`, in the bake report's CSV format.
- The search box and the culture, status and Light reason filters narrow the list.

### The line editor

The line editor shows one line in one culture. It opens from:

- Right-click a sound wave and choose Natural Lipsync: Open Line Editor.
- Double-click a line in the Coverage Matrix.
- Open Tools > Natural Lipsync > Line Editor, select a wave in the Content Browser and press Use Selected Wave.

**Toolbar.** The culture picker, the line's status (backend, tier, worst word confidence, or why it did not bake) and the main actions:

- **Bake now** bakes the line at once. A wave without lip-sync data gets it first; save the wave to keep it. Outside the bake paths, an unlocked line is locked as it bakes, since the cook bakes nothing there. Bake now does not add lip-sync data to an excluded wave, a procedural wave or source bus, or engine content outside the bake paths.
- **Play** and **Stop** play the wave in the culture shown.
- **Lock** and **Unlock** (see "Locking a line").
- **Fit** shows the whole line on the timeline.
- **Fix**, beside the status, appears when a wave under the bake paths has no lip-sync data. It adds the data; save the wave to keep it. An excluded wave shows Fix too and stays excluded, since the data is what carries its exclusion into a cooked build.
- **A** and **B** compare backends. "A: as cooked" shows the line as the cook bakes it. Choosing a backend for A, or any backend for B, bakes the line that way for a look only: such bakes are not cached and change nothing the cook does. Side B's curves are drawn dashed.

**Transcript panel.** It shows the transcript and where it came from. Type into the box under it and press Apply transcript to set a line-override transcript, which wins over every other source. When a correct transcript did not fit the audio (`TranscriptMismatch` or `LowConfidence`), Confirm transcript appends `<light>`, so the line bakes as Light-T from its words. Transcript lints are listed under the box.

**Timeline.** Lanes for Waveform, Phones, Words, Prosody, Envelope and Line events. Pick a mouth channel and press Add curve for a lane with its curve; the x on a lane removes it. The mouse wheel zooms and Shift with the wheel pans.

- To retime a phone, drag the boundary between two phones.
- To change a phone, double-click it on the Phones lane. The Phone edit row in the settings panel fills in: choose Replace, Delete or InsertAfter, type the new phone in IPA (for Replace and InsertAfter), optionally a duration in ms (0 keeps the old duration for Replace, or splits the phone in half for InsertAfter), and press Apply.

**Settings panel.** It holds the line overrides:

- **Status**: Auto, or Gold once a person has reviewed a Silver line. Gold raises its tier.
- **Backend**: Auto, or a backend for this line alone (see "How a line's backend is picked").
- **Category**: Unknown, Dialogue, Bark, Effort, Breath, Laugh, Grunt or Scream. Effort, Breath, Laugh, Grunt and Scream bake BL-A.
- **Mood**: the mood a B3 bake gives the model (see "B3 bakes"); empty takes it from the line's metadata.
- **Gain**: pick a channel, set a factor (0 to 15.99) and press Set to scale that channel on this line; Clear removes it.
- **Notes**: free text for your team. It is not a bake input.

All of these edits are line overrides, saved as an asset under `OverridesRoot` (`/Game/NaturalLipsyncOverrides` by default), which is never cooked. Save it (File > Save All) to keep them. Phone edits and retiming apply to side A's track. A locked line takes no edits, and a line outside the bake paths has a track only while it is locked, so these edits work only under the bake paths. A phone edit is applied again after each new bake, as long as its phone is still where it was (see `PhoneEditToleranceMs`).

The line events panel, at the bottom right, places the line's events (see "Line events").

## Validators

Natural Lipsync adds these checks to Data Validation. Run them with Validate Assets in the right-click menu of selected assets, Validate Assets in Folder on a folder, or Tools > Validate Data... for the whole project.

- **Line state**: missing user data (its Fix link in the message log adds the data; save the wave to keep it), line overrides whose Status is Locked on a wave that keeps no locked track, locked tracks baked from other inputs, transcript lints, `LowConfidence` and `TranscriptMismatch` lines, and lines not baked yet. Outside the bake paths it reports only those Locked overrides, and only on a wave with lip-sync data: the editor still bakes such a line, but the cook bakes nothing there, so a cooked build plays it without lip sync.
- **Missing cultures**: a source-culture wave without a wave in a culture of the culture set (see `-Cultures` under "Baking from the command line").
- **Light in story**: a Light track on a line that a package holding a sequence references, or that a registered story-line provider names. To name your dialogue system's story lines, implement `INaturalLipsyncStoryLineProvider` (in `NaturalLipsyncBake`) and register it with `IModularFeatures` under its `GetModularFeatureName()`.
- **Rig profile**: the DNA of a MetaHuman profile's source mesh (unset, or changed since the profile was baked), ARKit curve lists (52 names, none empty or repeated), morph-target curves and pose maps.
- **Anim node**: each face with DNA needs a Natural Lipsync Apply node outside engine content, and each Natural Lipsync component a rig profile.
- **ADA model**: the model the ADA settings point at.
- **Line cues**: a warning for generated cues made from another source-culture bake or transcript than the line has now, or by an older version of the generator; its Fix generates them again. It never bakes, so a line with no cached bake goes unchecked, and it stays quiet while `bGenerateLineCues` is off.

## Baking from the command line

The `NaturalLipsyncBake` commandlet bakes, checks and reports on every line, which suits build machines. Run it with the editor's command-line executable, from `Engine/Binaries/Win64`:

```
UnrealEditor-Cmd.exe <Project>.uproject -run=NaturalLipsyncBake [-Cultures=all|<culture>,...] [-Paths=<content path>,...]
    [-Backend=Auto|B2|B3|BLT|BLA] [-OnlyStale] [-Check] [-Attach] [-AttachOnly] [-Report=<file.json>]
    [-PreviousReport=<file.json>] [-BatchSize=64]
```

- `-Cultures`: `all` by default, the culture set: the source culture, every culture folder under `L10N` of each bake-path mount, and every culture with its own policy row.
- `-Paths`: content paths inside the bake paths; all of them by default.
- `-Backend`: `Auto` bakes through the DDC. `B2` (transcript alignment), `B3` (StreamingADA audio model), `BLT` (Light from text) or `BLA` (Light from audio) takes the place of each line's line-editor Backend, for a report-only bake that is never cached (see "How a line's backend is picked").
- `-Check`: probes the cache and bakes nothing.
- `-Attach` adds missing user data and saves those waves; `-AttachOnly` does that without baking. Without either, no package changes.
- `-OnlyStale` is accepted for `Auto` runs and recorded in the report. An `Auto` run bakes only the lines the cache lacks in any case.
- `-Report`: `Saved/NaturalLipsync/Reports/NaturalLipsyncBake-<UTC time>.json` by default, with a CSV beside it.
- `-PreviousReport`: an earlier report to compare tiers with. Each line of the new report records whether its tier rose since then (such as `LightToSilver`), `None` or `Unknown`. Without it, a report already at the `-Report` path is read, if there is one.

Exit codes: 0 success; 1 a line failed, or a package or the report did not save; 2 wrong arguments; 3 `-Check` found stale lines. `NaturalLipsync.Bake.MaxConcurrent` sets how many lines bake at once (0 by default: half the cores, at least 1), and `NaturalLipsync.Bake.LogKeys 1` logs bake keys at Verbose.

Editor scripts can call Bake Lines (`UNaturalLipsyncEditorBlueprintLibrary::BakeLines`, `unreal.NaturalLipsyncEditorBlueprintLibrary.bake_lines` in Python), which bakes a list of waves as the commandlet does, behind a progress dialog with a cancel button, and returns a result per wave. It saves nothing.

The same commandlet generates line cues (`-GenerateCues`, `-RemoveGeneratedCues`; see "Generated line cues") and text banks (`-TextBanks`; see "Text without audio").

## Localization

1. Keep source-culture waves under the bake paths (`/Game/Dialogue/Line01`) and localized waves where the engine expects them (`/Game/L10N/pl/Dialogue/Line01`). Each localized wave bakes in its own culture.
2. Add a `CulturePolicies` row for each culture, for example `pl` with `/NaturalLipsync/Languages/pl/LP_pl`.
3. Give each culture a transcript: a Dialogue Wave's translated spoken text, subtitles translated in the culture's `.locres`, or the line editor. A culture never falls back to the source-culture transcript.
4. Author line events once, on the source-culture wave. Line-editor edits in other cultures become override rows (see "Line events").
5. Watch the Coverage Matrix and the Missing cultures validator, and run `-run=NaturalLipsyncBake -Check` on a build machine to catch stale lines before a cook.
6. Pass `-NaturalLipsyncShippingCook` to Shipping and Test cooks (see "Cooking and shipping").

Voice-over plays in the current language. To have it follow another culture than the interface, set `VoiceAssetGroup` in Project Settings > Plugins > Natural Lipsync to the asset group whose culture selects the voice-over.

## Languages and language packs

| Culture | Pack |
|---|---|
| English (en-US) | `/NaturalLipsync/Languages/en-US/LP_en-US` |
| Polish (pl) | `/NaturalLipsync/Languages/pl/LP_pl` |

A pack turns text into timed phones: a tokenizer, a pronunciation lexicon, a fallback for words the lexicon lacks, articulation data and a syllable rate. Bakes find a pack through `CulturePolicies`, runtime text through `RuntimeLanguagePacks`. Lines in other cultures bake Light with `NoLanguagePack`, unless they have BX imports, and runtime text in them leaves the mouth at rest.

A word is looked up in the project lexicon of its culture (see below), then in the pack's lexicon, and at bake time also in the pack's bake lexicon. Voice-over bakes gather the pronunciations of all of them, the project lexicon's first, up to the pack's `MaxAlternatesPerWord`, and the aligner picks the one that fits the audio; text-only bakes and runtime text take the first. A word no lexicon lists goes to the pack's model for unknown words, then to its spelling rules. A word nothing converts is aligned as noise, with the warning "no pronunciation for "..."; aligned as noise".

### Project lexicons

A project lexicon adds pronunciations of words a pack does not know or says wrongly, such as the names of your characters and places. Its pronunciation comes first, but in voice-over bakes the pack's own stays among the choices, and the aligner can still pick it when it fits the audio better. For one line, a phone edit in the line editor fixes the word outright.

1. Write the words into a plain text file saved as UTF-8, kept outside `Content` since it is a source file, not an asset. Put one pronunciation per line: the word, a tab character, then its phones. For example, `names.tsv`:

   ```
   kimi	k i#1 m i
   zubin	z u#1 b i n
   ```

   - The separator is a tab, not spaces. The file has no header and no comments: every line that is not blank is an entry.
   - Each phone is written as its IPA symbol, with its modifiers such as a length mark, and phones are separated by spaces. An affricate is one phone and needs its tie bar, or its single ligature letter; without either it reads as two phones and the line fails. The phones the plugin knows are listed in `GNaturalLipsyncPhoneTable` in `Source/NaturalLipsyncCore/Private/NaturalLipsyncPhoneInventory.cpp`.
   - Use the phones the culture's pack uses for the same sound. The English pack writes the English r as the IPA turned r, not as `r`, which is a trill. To see how a pack writes a sound, open a baked line that has it in the line editor and read its Phones lane.
   - `#1` right after a vowel marks primary stress and `#2` secondary stress; tone languages add `#t1` to `#t6` after that.
   - An entry is one word as the pack's tokenizer splits text, so a name of two words needs an entry for each. The case of the word does not matter.
   - A word with several pronunciations gets several lines, the first preferred. An optional third column, after another tab, gives a pronunciation a weight from 0 to 255 (255 when left out).
2. Write a pack spec, a JSON file, next to it. For example, `names-spec.json`:

   ```json
   {
     "format": "naturallipsync-pack-spec",
     "version": 1,
     "culture": "en",
     "packPackage": "/Game/Dialogue/Lexicons/LP_Names_en",
     "lexiconPackage": "/Game/Dialogue/Lexicons/LEX_Names_en",
     "sources": [
       { "path": "names.tsv", "format": "tsv-ipa" }
     ]
   }
   ```

   `culture` is the culture the words are in, and `lexiconPackage` the lexicon asset to write. `format`, `version`, `culture`, `packPackage`, `lexiconPackage` and `sources` are all required, so the commandlet always writes a language pack as well, at `packPackage`. A project lexicon does not use that pack: keep it out of `CulturePolicies` and `RuntimeLanguagePacks`. It can be deleted, though the next import writes it again, and while it exists the validator warns that its syllable rate is the placeholder.
3. Close the editor and open a command prompt in your engine's `Engine/Binaries/Win64` folder. Run the `NaturalLipsyncPackImport` commandlet with `-DryRun` first. Give it absolute paths, in quotes when they contain spaces:

   ```
   UnrealEditor-Cmd.exe "C:/Projects/MyGame/MyGame.uproject" -run=NaturalLipsyncPackImport "-Spec=C:/Lexicons/names-spec.json" -DryRun
   ```

   A dry run reads the sources and builds and validates the lexicon and the pack in memory; it saves nothing and leaves existing assets alone. The log counts the entries of each source. A line that does not parse, for example because of a phone the plugin does not know, is named with the reason, and a source with more than 0.1% of such lines fails the import, so in a short list of names one bad line is enough. When the counts are right, run the same command without `-DryRun`. The commandlet exits with 0 on success and 1 on any failure.
4. In Project Settings > Plugins > Natural Lipsync > Text, add an entry to `ProjectLexicons`: the culture as the key (`en`) and the new lexicon as the value. A culture uses the entry for itself, else the one for its language.

The lexicon's contents are part of the bake key, so the lines of its culture bake again. It is cooked with the game, since runtime text uses it too. Text banks do not notice a lexicon change, so build them again afterward (see "Text without audio"). To change the words, edit the file and run the commandlet again; it writes over the same assets.

### Building a language pack

The same commandlet builds a pack for another language, from pronunciation dictionaries. This version converts only languages that separate words with spaces: the Korean, Japanese and Chinese tokenizers (`HangulRules`, `CompanionJa` and `CompanionZh`) need language engines the plugin does not include yet, so a pack that uses one converts nothing. A pack needs a dictionary that covers most words of the language, and for the rest a model for unknown words, spelling rules or both.

1. Get a pronunciation dictionary for the language, under a license that allows shipping it, such as one of the Montreal Forced Aligner's dictionaries.
2. Optionally, train a model for unknown words (see "The model for unknown words" below).
3. Write a pack spec, with the dictionary's attribution and license in the `pack` object's `DataNotice`, then run the commandlet on it with `-DryRun` and without, as for a project lexicon.
4. Give the culture a `CulturePolicies` row with the new pack as `LanguagePack`, and for runtime text an entry in `RuntimeLanguagePacks`. The pack and its runtime lexicon are cooked only for the cultures in `RuntimeLanguagePacks`.
5. Reproduce the `DataNotice` text in your game's credits.

An example spec. Its two spelling rules show the form: "c" before e, i or y says "s", and any other "c" says "k". Spelling rules convert a word only when every letter of it is covered by one, so a real pack has rules for every letter, and a silent letter gets a rule whose `OutputIpa` is empty.

```json
{
  "format": "naturallipsync-pack-spec",
  "version": 1,
  "culture": "fr",
  "packPackage": "/Game/Languages/fr/LP_fr",
  "lexiconPackage": "/Game/Languages/fr/LEX_fr",
  "sources": [
    { "path": "french_mfa.dict", "format": "mfa", "sha256": "<SHA-256 of the file>" }
  ],
  "fstText": "model.txt",
  "fstISymbols": "isyms.txt",
  "fstOSymbols": "osyms.txt",
  "pack": {
    "PackVersion": 1,
    "Tokenizer": "WhitespaceApostrophe",
    "TokenizerParams": "class.FrontVowel=e i y",
    "Rules": [
      { "Kind": "Spelling", "Graphemes": "c", "RightContext": "{FrontVowel}", "OutputIpa": "s", "Priority": 1 },
      { "Kind": "Spelling", "Graphemes": "c", "OutputIpa": "k" }
    ],
    "Interjections": [ "ah", "oh", "euh" ],
    "DataNotice": "<attribution and license of the dictionary>"
  }
}
```

Spec keys at the top level, in a source and among the `pack` field names are case-sensitive, and an unknown one fails the import. Inside the entries of `Rules` and `PhoneOverrides`, keys are matched without regard to case and an unknown one is ignored, so a misspelled `RightContext` silently drops the context; check those entries by name.

| Key | Meaning |
|---|---|
| `format`, `version` | Required. Always `naturallipsync-pack-spec` and `1`. |
| `culture` | Required. The pack's culture, such as `fr` or `fr-ca`. |
| `packPackage`, `lexiconPackage` | Required. The package paths of the pack and of its lexicon, created, or updated in place when they exist. |
| `bakeLexiconPackage` | The package of a second lexicon, for the sources whose role is `bake`; required when a source has that role. |
| `sources` | Required. One or more dictionaries. The `runtime` sources merge in order into the lexicon, and the `bake` sources likewise into the bake lexicon: a word several of them list keeps the first one's pronunciation as its preferred one and gains the others as alternates. At bake time the pack's lexicon comes before its bake lexicon, whatever the order of the sources. |
| `fstText`, `fstISymbols`, `fstOSymbols` | Optional, all three or none: the model for unknown words (see below). |
| `pack` | The pack's fields, by property name (see below). Fields left out take their defaults. |

Each source has these keys:

- `path`: the dictionary file. A relative path starts at `-SourceRoot`, which is the spec's folder unless given.
- `format`: `cmudict` (the CMU Pronouncing Dictionary as cmusphinx publishes it: the word, then ARPAbet phones with stress digits; `word(2)` for an alternate; `#` starts a comment), `mfa` (a Montreal Forced Aligner dictionary: the word, up to four probability columns, then IPA phones) or `tsv-ipa` (the format of the project lexicon above).
- `role`: `runtime` (the default) puts the words in the pack's lexicon, which serves bakes and runtime text and is cooked with the pack. `bake` puts them in the bake lexicon, which serves bakes only and is never cooked, for a large dictionary a game does not need to ship.
- `sha256`: optional. The import fails when the file's SHA-256 differs, so a spec always builds from the same data. `repository` and `commit` may record where the file came from; the commandlet does not read them.
- `tokenMap`: `mfa` only. A JSON object of the form `{ "<token>": "<IPA>", ... }` that maps the dictionary's own phone tokens to the IPA they stand for. A relative path starts at the spec's folder. A dictionary needs one when the import log warns "diacritic U+... dropped" or "token '...' read as several phones": map each of those tokens to its IPA, with the tie bar for an affricate. The first warning names only the character, so search the dictionary for it to find the tokens that hold it. Tokens that the importer's built-in MFA replacements already rewrite are refused in a map.

An entry that does not parse is left out and named in the log; when more than 0.1% of a source's entries do not parse, the import fails.

Every import sets all of the pack's fields from the spec, with defaults for those it leaves out. Keep every field in the spec, `PackVersion` included: a field edited on the pack asset in the editor is lost at the next import.

The pack fields are documented on `UNaturalLipsyncLanguagePack` in `Source/NaturalLipsyncCore/Public/NaturalLipsyncLanguagePack.h`:

| Field | What it holds |
|---|---|
| `PackVersion` | A number to raise after every change to the pack; it is part of the bake key. |
| `Tokenizer` | How text splits into words. `Whitespace` (the default) splits a word no lexicon lists at its apostrophes. `WhitespaceApostrophe` keeps the apostrophe inside the word, applies the `elision` clitics, and needs a Spelling rule for the apostrophe so that unknown words with one still convert. `HangulRules`, `CompanionJa` and `CompanionZh` are reserved for Korean, Japanese and Chinese and convert nothing in this version. |
| `TokenizerParams` | One `key=value` per line; a line starting with `;` is a comment, and a `;` later in a line is read as part of its value. In the JSON string, lines are separated by `\n`. The flags `split.hyphen` (on by default: an unknown hyphenated word splits into its parts), `fold.yo`, `glottal.optional`, `zh.erhua` and `ko.pos` take `0` or `1`. `elision` lists clitics, each with its apostrophe, and `class.<Name>` and `words.<Name>` list the letters, phones or words that rules refer to; list items are separated by spaces. |
| `Rules` | Each rule has a `Kind`, `Graphemes`, `LeftContext`, `RightContext`, `OutputIpa`, `Priority` (higher wins) and `bOptionalArc`. The kinds: `SpellingRewrite` rewrites the letters of a word no lexicon lists before the model and the Spelling rules see it (its `OutputIpa` holds letters); `Spelling` turns letters into phones, for words no lexicon or model covers; `PhoneRewrite` rewrites phones after that; `PhoneOptional` and `Liaison` add alternate pronunciations for voice-over bakes to choose from. A `Spelling` rule with `bOptionalArc` adds an alternate instead of a spelling. The pattern language of `Graphemes` and the contexts is described in `Source/NaturalLipsyncCore/Public/NaturalLipsyncG2PRules.h`. |
| `PhoneOverrides` | Per-language changes to the `Height`, `Backness` or `Rounding` of a vowel. Each entry has a `PhoneId`, the phone's number in the phone table plus the bits of its modifiers (listed in `Source/NaturalLipsyncCore/Public/NaturalLipsyncPhoneInventory.h`), and `Features`, a list of `Feature` and `Value` pairs from 0 to 1. Height runs from open (0) to close (1), backness from front (0) to back (1). |
| `SyllablesPerSecond` | The mean syllable rate of the language's speech, which times text without audio and Light-T bakes and sets the expected length of a transcript. Measure it on your own voice-over: count the syllables of a few dozen typical lines and divide by their spoken seconds, pauses left out. The validator warns while it is still 6.0, the placeholder. |
| `bMoraTimed`, `MorasPerKanjiFallback` | Timing by morae, for Japanese. |
| `Interjections` | Lowercase words that make a line non-verbal when it holds nothing else. |
| `MaxAlternatesPerWord` | How many pronunciations of a word a bake may choose from (4). |
| `DataNotice` | The attribution and license text of the dictionaries, which a game that cooks the pack reproduces. It is copied to the lexicons. |

The commandlet's arguments:

```
UnrealEditor-Cmd.exe <Project>.uproject -run=NaturalLipsyncPackImport -Spec=<pack spec json> [-SourceRoot=<dir>] [-ExcludeWords=<file>] [-DryRun]
```

It saves the lexicons, then the pack, and logs the number of words and pronunciations. `-ExcludeWords` leaves out the words a file lists, taking the first tab-separated field of each line, for the test below.

#### The model for unknown words

The model is a Phonetisaurus grapheme-to-phoneme model trained on the dictionary. Without one, words no lexicon lists go to the pack's spelling rules only.

1. Split the dictionary into training and held-out words with the `NaturalLipsyncG2PEval` commandlet:

   ```
   UnrealEditor-Cmd.exe <Project>.uproject -run=NaturalLipsyncG2PEval -SplitHoldout -Source=<dictionary> -Format=cmudict|mfa|tsv-ipa [-TokenMap=<json>] [-Count=1000] [-Seed=4] -Out=<folder>
   ```

   It writes `train.tsv` and `heldout.tsv` to the folder, one pronunciation per line in pack phone tokens, with `-Count` words held out. Pronunciations holding `}`, `|` or `_`, which Phonetisaurus reserves, are left out. An `mfa` dictionary that needs a token map (see `tokenMap` above) is refused without `-TokenMap`.
2. Build the training tools once, on Linux or in WSL, with `build-essential`, `gfortran`, `git`, `curl` and `xz-utils` installed. Download OpenFst 1.7.2 (https://www.openfst.org/twiki/pub/FST/FstDownload/openfst-1.7.2.tar.gz) and MITLM 0.4.2 (https://github.com/mitlm/mitlm/releases/download/v0.4.2/mitlm-0.4.2.tar.xz) and unpack them, and clone Phonetisaurus (https://github.com/AdolfVonKleist/Phonetisaurus) at commit `f08d3dfb10b8d619e665a9581d2a327bcc2504f7`. Then build all three into one folder, here `$HOME/g2p`; the `-include cstdint -Wno-template-body` flags are needed with GCC 13 or newer:

   ```
   export LDFLAGS="-Wl,-rpath,$HOME/g2p/lib"
   export CXXFLAGS="-O2 -include cstdint -Wno-template-body"
   cd openfst-1.7.2 && ./configure --prefix="$HOME/g2p" --enable-static --enable-shared --enable-far --enable-ngram-fsts && make && make install && cd ..
   cd mitlm-0.4.2 && ./configure --prefix="$HOME/g2p" && make && make install && cd ..
   cd Phonetisaurus && ./configure --prefix="$HOME/g2p" --with-openfst-includes="$HOME/g2p/include" --with-openfst-libs="$HOME/g2p/lib" && make && make install && cd ..
   export PATH="$HOME/g2p/bin:$PATH"
   ```

   The `LDFLAGS` line lets the tools find the OpenFst libraries when they run.
3. Train the model in the folder that holds `train.tsv`:

   ```
   phonetisaurus-align --input=train.tsv --ofile=train.corpus --seq1_del=false --seq2_del=true --seq1_max=2 --seq2_max=2
   estimate-ngram -o 8 -t train.corpus -wl model.arpa
   phonetisaurus-arpa2wfst --lm=model.arpa --ofile=model.fst
   fstprint --save_isymbols=isyms.txt --save_osymbols=osyms.txt model.fst > model.txt
   ```

   The model cannot carry tone marks: for a tone language, remove `#t1` to `#t6` from `train.tsv` before training. The words in `train.tsv` are spelled as the dictionary spells them, while the model is later asked about words after the pack's `SpellingRewrite` rules, so apply the same rewrites to the words of `train.tsv` when those rules change common letters.
4. Name the three files in the spec: `fstText` is `model.txt`, `fstISymbols` is `isyms.txt` and `fstOSymbols` is `osyms.txt`. Relative paths start at `-SourceRoot`.
5. To measure the model, import the pack once with `-ExcludeWords=<heldout.tsv>`, so that the held-out words are missing from its lexicon and only the model can say them, then score it:

   ```
   UnrealEditor-Cmd.exe <Project>.uproject -run=NaturalLipsyncG2PEval -Pack=/Game/Languages/fr/LP_fr.LP_fr -Words=<heldout.tsv> -Report=<file.json>
   ```

   The report gives the phone error rate on the held-out words. The commandlet exits with 0 when the rate is at most 0.05, with 2 when it is higher and with 1 on an error. Then import the pack again without `-ExcludeWords` for the version you ship.

## Text without audio

Speak Text (`SpeakText(Text, CultureOverride, DurationSeconds = -1, LineEvents = nullptr)`) mouths a text that has no audio, such as a line shown as a speech bubble. It builds a phone timeline with the culture's runtime language pack and plays it on real time from the moment it exists.

1. In Project Settings > Plugins > Natural Lipsync > Text, add an entry to `RuntimeLanguagePacks` for each culture: the culture as the key (such as `en`) and its pack as the value (`/NaturalLipsync/Languages/en-US/LP_en-US`). A culture uses the entry for itself, else the one for its language. Only listed cultures cook a pack.
2. Call Speak Text on the Natural Lipsync component with the text. `CultureOverride` names the text's culture; leave it empty for the current language. `DurationSeconds` greater than 0 stretches the line to end exactly then, for example to match how long a speech bubble stays up.

A line without `CultureOverride` follows the language: when the language changes, it starts over in the new one with the same handle. A culture without a runtime pack leaves the mouth at rest for `DurationSeconds`, with On Speech Started and On Speech Finished as for any line. Empty text gives an invalid handle.

**Text banks.** Known text can be baked ahead of time, so it plays without converting text at runtime:

```
UnrealEditor-Cmd.exe <Project>.uproject -run=NaturalLipsyncBake -TextBanks -StringTables=<content path>,... [-Cultures=all|<culture>,...]
```

bakes every entry of the string tables in the given folders and their subfolders, for each culture of `RuntimeLanguagePacks` (or the cultures `-Cultures` names), into `/Game/NaturalLipsync/TextBanks/TB_<culture>`. Add each bank to `TextBanks` in Project Settings > Plugins > Natural Lipsync > Text under its culture; the commandlet's log and report give the exact entry. Entries with `{placeholders}` still convert at runtime.

## Live audio

### Live analysis tiers

Played waves without a track, streams, voice chat and the microphone are animated by live analysis, which turns the audio into mouth movement as it plays:

| Tier | What it is |
|---|---|
| A1 | Analysis of the audio signal itself, with no model. The jaw follows loudness, the lips close at loudness dips (`NaturalLipsync.A1.ClosureHints`), and with `NaturalLipsync.A1.Tilt 1` the lips also take their shape from the spectral tilt, the balance of low and high frequencies. It uses the same mapping as a Light-A bake. |
| A3 | Epic's StreamingADA neural network, which turns audio into face animation. Off by default and desktop only; see "Live A3". |

`A2` is reserved for a live tier this version does not include. When more faces need live analysis than its caps allow, faces in `Dialogue` or `Cinematic` mode rank ahead of faces in `Gameplay`, and the component's `LivePriority` adds to the rank (higher wins).

### Streams of generated audio (C++)

Audio that arrives while it is being made, such as speech from a text-to-speech engine, plays as a stream:

1. `BeginStream(SampleRate, NumChannels, OptionalTranscript, LineEvents)` returns an `INaturalLipsyncPcmWriter`. Rates from 8,000 to 96,000 Hz and 1 to 8 channels are accepted; anything else returns a closed writer without a handle.
2. From one producer thread, push interleaved float PCM with `PushPcm`, pacing it with `GetWritableFrames`, and call `EndOfStream` after the last push.
3. `PlayStream(Writer, AttachTo, Attenuation)` plays the stream through a transient sound, attached as Play Speech attaches, and returns the line's handle. The line's clock counts the frames actually played, so a stream that runs dry holds the mouth instead of drifting.

```cpp
#include "NaturalLipsyncComponent.h"
#include "NaturalLipsyncPcmWriter.h"

// Game thread: open a 24 kHz mono stream and play it from the face.
const auto Writer = Lipsync->BeginStream(24000, 1, FText::FromString(TEXT("Hello there.")));
LineHandle = Lipsync->PlayStream(Writer, FaceMesh, nullptr);

// The producer thread, each time the speech engine delivers audio. Samples is a TArray<float>
// of interleaved PCM in [-1, 1]; push no more frames than Writer->GetWritableFrames() allows.
Writer->PushPcm(Samples);

// After the last chunk:
Writer->EndOfStream();
```

The writer outlives the component: a producer that keeps it after the component or its world is gone finds the stream closed, and its pushes are discarded.

The mouth comes from live analysis of what you push (A1, or A3 when enabled), which may run up to about 2 s ahead of playback. Line events resolve over the last timing mark when the marks are complete before playback starts. A speech engine that reports timing marks passes them to `PushMarks` as `FNaturalLipsyncTimingMark`s (a `Type` of Sentence, Word, Phone, Viseme or Character, `StartSeconds` and `EndSeconds` on the stream's timeline, and the transcript range, phone or symbol it marks), then calls `EndOfMarks`. `StopSpeech` stops a stream like any line. Once the line has ended, and for an analysis stream at the stop itself, pushes are discarded and `IsClosed` turns true.

Audio that plays somewhere else and only has to move the face goes through `BeginAnalysisStream(SampleRate, NumChannels, Clock)`. With an `FNaturalLipsyncExternalClock` in `PushedSamples` mode, each push is heard `LatencySeconds` after it is pushed; `Custom` takes an `INaturalLipsyncClock` of your own. An analysis stream that stops getting pushes pauses after `NaturalLipsync.Stream.GapMs`.

A sound wave of generated speech plays with Play Speech, which analyzes it live.

### Voice chat

`UNaturalLipsyncVOIPTalker` is a VOIP talker that moves a remote player's face with their voice. The voice itself comes from the engine's online voice chat (an online subsystem with voice enabled), which the plugin does not set up.

1. Add a Natural Lipsync VOIP Talker component to the character of each player, next to its Natural Lipsync component.
2. In the character's Event Graph, once the character has its player state, set the talker's `Face` to the character's Natural Lipsync component. The Details panel cannot point `Face` at another component, so it is set in the graph or in C++. The talker reads it when a burst of talking begins.
3. Call Register With Player State on the talker with that player state, as for any VOIP talker.

Each burst of talking becomes a line that follows the voice's audio component and never stops it. The mouth comes from live analysis of a source tap the talker installs on that audio component, a source buffer listener that passes on the audio the component renders. Until the tap hears the burst, the talker's voice level moves the jaw (`NaturalLipsync.Voip.LevelGain`). The engine starts a burst's audio before it reports the burst, so the first burst on a voice component moves with the level only. A component that already has a source buffer listener keeps it, and its bursts move with the level only, with one warning per talker. Voice-chat lines take A3 only with `NaturalLipsync.A3.AllowVoiceChat 1`.

### Microphone

`UNaturalLipsyncMicSource` moves a face with what a capture device hears, such as the local player's microphone. It needs the engine's AudioCapture plugin, enabled in Edit > Plugins.

1. Create the source: in Blueprint, Construct Object from Class with the class `NaturalLipsyncMicSource` and `self` as the Outer; in C++, `NewObject<UNaturalLipsyncMicSource>(this)`. Keep it in a variable, since the capture stops when the source is destroyed.
2. Call Start (`Start(Face, DeviceIndex = -1, LatencySeconds = 0)`) with the face's Natural Lipsync component. -1 is the default device. `LatencySeconds` is the delay until your game plays the captured audio back, 0 when it does not play it at all. Start returns false when the device is missing or does not open.
3. Call Stop to end the capture. Is Capturing tells whether a capture runs, and Get Handle gives its line's handle.

### Audio middleware

There is no built-in Wwise or FMOD integration. Instead, play the baked track on a clock driven by the middleware's playback position. `PlayTrack(Track, Clock)` (C++) takes an `FNaturalLipsyncTrack` and a `TSharedRef<INaturalLipsyncClock>`, used as it is, without the plugin's latency and drift corrections.

The track comes from a wave's user data (`UNaturalLipsyncTrackUserData::Find(Wave)->GetTrack()`), or from a Lip-Sync Track asset when the middleware owns the audio and there is no wave. To make one, choose Add > Natural Lipsync > Lip-Sync Track in a folder under the bake paths, set `SourceAudioFile` to the `.wav` (relative to the project folder) and `Transcript` (tags allowed), and optionally `CultureOverride` (empty: from the asset's path), `Category` and `LineEvents`. It bakes like a wave, and `GetTrack()` returns its track.

```cpp
#include "NaturalLipsyncComponent.h"
#include "NaturalLipsyncTrackUserData.h"

const auto Clock = MakeShared<FNaturalLipsyncManualClock>();
if (const auto UserData = UNaturalLipsyncTrackUserData::Find(Wave))
{
    LineHandle = Lipsync->PlayTrack(UserData->GetTrack(), Clock);
}

// When the middleware reports the sound audible:
Clock->SetState(ENaturalLipsyncClockState::Playing);
// Each frame, from the middleware's position of that sound, in seconds:
Clock->SetSessionSeconds(PositionSeconds);
// When the sound ends or is stopped:
Clock->SetState(ENaturalLipsyncClockState::Finished);
```

A line with line events uses the longer overload, `PlayTrack(Track, Clock, LineEvents, Culture, SourcePackageName, StartSeconds)`: the events resolve over the track's duration in `Culture` (empty: the track's culture) and play as a wave line's do; `SourcePackageName` is the line's culture-neutral package, which seeds its blinks, and `StartSeconds` the session time it starts from, so that a line entered partway never replays earlier events.

`FNaturalLipsyncManualClock` setters work from any thread. A clock of your own implements `GetState()` and `GetSessionSeconds()`, which are called on the game thread once per component tick. States: `Pending` (mouth at rest), `Playing`, `Paused`, `Virtualized`, `Finished`.

## Face modes

The face mode decides how much of the face Natural Lipsync takes over from the pose coming into its Animation Blueprint node. Set it with Set Face Mode (`SetFaceMode(Mode, BlendTime = 0.2)`), from Blueprint or C++:

| Mode | Natural Lipsync writes | Emotions, brows and blinks | Use it for |
|---|---|---|---|
| `Gameplay` (default) | Speech over your animation, weighted by the line. Between lines your animation plays untouched, apart from idle blinks. | Idle blinks only | Lines spoken while the character's own face animation runs: barks, chatter, walk-and-talk. |
| `Dialogue` | Its controls fully, between lines too, where the face holds its rest or emotion pose. | Yes | Conversations and close-ups, where Natural Lipsync owns the mouth. |
| `Cinematic` | Only the controls the incoming pose does not carry, so sequences and montages keep their curves. | On those controls | Sequences and montages with authored facial animation. |
| `Off` | Nothing once the blend completes. | No | Handing the face to another system. |

A mode change blends over `BlendTime`; a change during a blend starts from the half-blended face, so nothing pops. `GetFaceMode()` reports the new mode from the next tick.

**A conversation.** Switch to `Dialogue` when it starts and back to `Gameplay` when it ends. Emotions set with `SetEmotion` stay set across a switch and show again in the next `Dialogue`, so clear them at the end:

```cpp
// The conversation starts: Natural Lipsync owns the mouth and shows emotions.
// "Happy" must be one of the layer profile's Emotions.
Lipsync->SetFaceMode(ENaturalLipsyncFaceMode::Dialogue, 0.3f);
Lipsync->SetEmotion(TEXT("Happy"), 0.6f, -1.f);

// It ends: clear every emotion and go back to speech over the character's own face animation.
Lipsync->SetEmotion(NAME_None, 0.f, -1.f);
Lipsync->SetFaceMode(ENaturalLipsyncFaceMode::Gameplay, 0.3f);
```

**Your facial animation.** In `Dialogue`, Natural Lipsync replaces your animation on its controls even while nobody speaks. The face Animation Blueprint can read `GetFaceMode()` and `GetFaceModeAlpha()` (thread-safe; 0 is the previous mode, 1 the current one) to blend out its own facial layers. In every mode, an incoming `NaturalLipsyncSuppress` curve (0 to 1) hands the controls the incoming pose carries back to it, and a layer profile group with `bMontageOwned` gives way wherever the incoming pose carries its curves, as a montage's do.

**Sequencer.** A Natural Lipsync Speech section sets `Cinematic` while it is active (see "Sequencer"). For a scene driven by montages without a Speech track, set `Cinematic` yourself.

**Jaw-bone faces.** On a jaw-bone rig profile, or at the `T3JawBone` LOD tier, `Gameplay` opens the jaw with the line and `Dialogue` fully. `Cinematic` leaves the bone to the incoming pose, so the jaw does not move.

### The tongue limit

On MetaHuman and ARKit faces, Natural Lipsync limits how far it pushes the tongue out (`CTRL_C_tongue_inOut.ty`, ARKit `tongueOut`) so that the tongue does not show through the upper lip. With the jaw nearly closed the tip stays at the teeth; it comes out fully as the jaw opens from 0.2 to 0.3 of its range.

Sealed lips lower the limit, and so do the controls that crowd the mouth: among them a tongue raised, turned, bent, widened or narrowed, a jaw pushed forward or sideways, a stretched mouth, and an upper lip pursed, bitten or rolled in. On an ARKit face only these count: `jawOpen`, `mouthClose`, `jawForward`, `jawLeft`, `jawRight`, `mouthPucker`, `mouthRollUpper`, and the Left and Right `mouthStretch`, `mouthFrown` and `mouthDimple` shapes. The limits come from measurements of MetaHuman faces, with 1 mm to spare between the tongue and the upper lip; ARKit faces use the values of the nearest MetaHuman controls. The pose-map editor's face preview applies them as well.

The limit comes last, after emotions and lip closures, and judges the mouth as the face shows it: where the incoming pose keeps the jaw (`Cinematic`, a montage-owned or `Passthrough` jaw group), the pose's jaw counts. A control that shares a curve with another control, or drives one through more than one segment, counts as Natural Lipsync sets it. The limit applies to the tongue curve the face receives. Where that curve blends Natural Lipsync with the incoming pose (a mode blend, `Gameplay` below full weight, `NaturalLipsyncSuppress`), Natural Lipsync lowers only its own share, never past rest, so where the incoming pose's share alone is past the limit, the tongue keeps that share. The limit moves no other control and leaves the tongue alone where Natural Lipsync does not write it.

## Emotions

Set Emotion (`SetEmotion(Emotion, Weight, BlendTime)`) blends an emotion to `Weight`. `None` as the emotion sets every emotion, so `None` with weight 0 clears them all. A negative `BlendTime` uses the layer profile's `DefaultEmotionBlendSeconds` (0.2 s by default). Emotions show in the `Dialogue` and `Cinematic` face modes only (see "Face modes"). A line can also set emotions itself, through `Emotion` line events or `<emotion>` tags in its transcript; while it plays, those take the place of the Set Emotion values for the emotions it has started.

The names come from the layer profile's `Emotions`. The shipped profiles define none, so add them to your own copy.

### Emotion poses

Each entry of `Emotions` names an emotion and gives the value each control takes at weight 1:

- `GuiValues`, for a MetaHuman face: GUI control names of the rig profile's `GuiControls` (such as `CTRL_L_brow_raiseIn.ty`) with their values.
- `LsaOffsets`, for other rigs: mouth channels (such as `LipsCornerPullL`) with the offsets they get.

Each emotion's weight scales its pose, the poses add up, and the sum is clamped to each control's range. An emotion that the profile does not define is logged once and ignored.

A pose moves a control only where the control's group lets emotion through. `AdditiveClamped` groups add it on top of speech, during lines and between them. `Override` groups (jaw, lips, tongue) show it between lines and give way to speech while a line plays. `Passthrough` groups never show it, and a control that no group covers is never written.

The shipped profiles keep `Brows` and `Eyes` on `Passthrough`, so with them an emotion moves the mouth corners, cheeks and nose and leaves the brows and eyelids to your animation. To change that, set `Brows` to `AdditiveClamped`, and add an `AdditiveClamped` group for `CTRL_*_eye_squintInner.ty` and `CTRL_*_eye_faceScrunch.ty` above `Eyes` (a control belongs to the first group with a matching pattern). Keep `eye_blink` in a `Passthrough` group, since blinks write it only there; emotions do not reach it there either, so no pose widens the eyes. Speech gets through an `AdditiveClamped` brow group as well, so lines driven by A3 or B3 move the brows with the voice; B2 lines write no brows.

### Emotions from MetaHuman facial poses

The MetaHuman plugin comes with one-frame facial poses in `/MetaHumanCharacter/Optional/Animation/TemplateAnimations/Facial_Poses`, a folder each for Anger, Fear, Happy, Sad and Surprise, and with looping takes of the same emotions in `Expression_Loops` beside it. They hold raw control curves (`CTRL_expressions_*`), not GUI control values.

`UNaturalLipsyncLayerProfileLibrary::AddEmotionFromAnimation` (`unreal.NaturalLipsyncLayerProfileLibrary` in Python, in the `NaturalLipsyncEditor` module) reads one frame of such an animation, works back through a baked MetaHuman rig profile's DNA tables to the GUI control values that produce it, and stores them in a layer profile under the name you give.

- Only controls whose group shows emotion are kept, so set the groups up first, and run it again after changing them. With `bIncludeOverrideGroups` off it also leaves out `Override` groups, so the jaw, lips and tongue rest between lines.
- Values closer to zero than `MinValue` (0.02 by default) are dropped.
- An emotion that already has the name gets the new values and keeps its `LsaOffsets`.
- It returns the number of controls in the pose, or -1 and the reason. It is one undo step and saves nothing.

To run it, enable the Python Editor Script Plugin, save a script like this one to a `.py` file and run it with Tools > Execute Python Script...:

```python
import unreal

library = unreal.NaturalLipsyncLayerProfileLibrary
profile = unreal.load_asset("/Game/Faces/LP_MyGame")
rig = unreal.load_asset("/Game/Faces/RP_MyHero")
poses = "/MetaHumanCharacter/Optional/Animation/TemplateAnimations/Facial_Poses"

for emotion in ("Anger", "Fear", "Happy", "Sad", "Surprise"):
    pose = unreal.load_asset(f"{poses}/{emotion}/mhc_mh002_fmn_f_gpf_{emotion.lower()}_s001")
    count, error = library.add_emotion_from_animation(profile, rig, pose, emotion)
    if count < 0:
        unreal.log_error(f"{emotion}: {error}")

unreal.EditorAssetLibrary.save_loaded_asset(profile)
```

The facial poses are full expressions, so weights below 1 tone them down. A frame of an `Expression_Loops` take, or of your own MetaHuman face animation, works the same way; pass its time as `Time`.

## Line events

Line events are moments placed along a line: an emotion change, a brow or head accent, a gesture, or an event of your own. Each sits at a fraction of the line's duration, so it fits the line in every culture, and translations can move, reweight or remove it.

### Setting up a line's events

1. In the Content Browser, choose Add > Natural Lipsync > Line Events and name the asset, for example after the line.
2. Open the line's source-culture wave, expand Advanced > Asset User Data > Natural Lipsync Track and set `LineEvents` to the new asset. Save the wave. The cook copies the link to the localized waves.
3. Open the wave in the line editor. The line events panel, at the bottom right, names the asset.
4. Set the values the new event should get: Type, Payload, Weight and Blend (s).
5. Double-click an empty spot on the Line events lane to add the event there.
6. Save the line events asset.

To move an event, drag it. To change one, click it (its values fill the fields), edit them and press Apply to selected. To delete one, select it and press Remove. The `Role` of an event, and the exact fraction `U`, are edited in the asset's own Details panel, where `Events` lists every event.

Events can only be added in the source culture. In another culture, chosen in the toolbar, dragging an event, Apply to selected (which then changes the weight only) and Remove write override rows for that culture, and Clear override removes the row of the selected event. Override rows are listed under `CultureOverrides` in the asset: a row for `fr` applies to every French culture without a row of its own, one for `fr-ca` to that culture only.

### Event types

| Type | Payload | What happens |
|---|---|---|
| `Emotion` | An emotion of the layer profile | Drives that emotion to `Weight` over `BlendSeconds`, on the line's own time, so seeking reproduces it. |
| `BrowAccent` | Unused | Raises a MetaHuman face's brows by `Weight`, when onset accents are on (see "Extra face layers"). |
| `HeadAccent` | Unused | Only reported. |
| `Gesture` | A gesture cue name | Only reported; the gestures module plays body gestures from it (see "Body gestures"). |
| `Custom` | A name of your own | Only reported. |

Each event also names who it is for, the `Speaker` or a `Listener` (`Role`). Natural Lipsync passes it on without acting on it, so an `Emotion` or `BrowAccent` event moves the speaking face whatever its role. The face modules never animate the body.

### Receiving events

Every event reaches On Line Event as an `FNaturalLipsyncLineEventInfo`: the line's `Handle`, the `EventId` (-1 for an accent detected at runtime), `Type`, `Payload`, `Weight`, `SessionSeconds` (the event's time in the line) and `Role`. An event arrives on the first tick whose session time reaches it. Nothing arrives while a line waits or is paused, after it is stopped, or before the point it started playing from.

A gesture has to start before its peak pose, so `Gesture` events can also arrive early. Set `AnticipationSeconds` on the component, and On Line Event Anticipated sends each gesture that much session time ahead of it; On Line Event still sends it at its own time. `SessionSeconds` names the event's own time, and Get Session Seconds gives the line's time when it arrives. A gesture closer than that to the point the line starts from arrives as the line starts. Otherwise the rules of On Line Event hold. `AnticipationSeconds` is 0 by default, which sends nothing early.

## Extra face layers

Four face layers beside speech are off by default. Each needs its flag on the layer profile, and `bLayerProfileGatesCleared`, a project-wide switch in Project Settings > Plugins > Natural Lipsync. While that switch is off, the flags do nothing, and a shipping cook fails when a layer profile sets one (see "Cooking and shipping"). These layers move MetaHuman faces only.

- `bEnableF0Brows`: brows that rise and fall with the pitch of the voice, its F0 or fundamental frequency. The component's `SpeakerF0ReferenceHz` is the speaker's normal pitch; 0 uses the line's median.
- `bEnableOnsetAccents`: short brow raises on stressed syllables. It also makes the head accents detected from the audio, and authored `BrowAccent` events, arrive through On Line Event, on any face.
- `bEnableBlinks`: blinks at pauses between phrases and every few seconds.
- `bEnableIdleBlinks`: blinks on the face's own timer, with no line needed.

The first three show in the `Dialogue` and `Cinematic` face modes only, like emotions.

Idle blinks run in every face mode but `Off`, `Gameplay` included. Where a line's own blinks show (`bEnableBlinks`, in `Dialogue` or `Cinematic`), each of them counts as a blink of the face: the next idle blink comes an interval after it, and none starts while one is under way or due within a second. A line that waits to play, or whose audio is paused, does not stop them. `IdleBlinkMinIntervalSeconds` and `IdleBlinkMaxIntervalSeconds` (2 and 10 s by default) bound the time from one blink to the next, with short intervals more common than long ones: the defaults give a median of 4 s and about 13 blinks a minute. `IdleDoubleBlinkChance` (0.1 by default) turns that share of them into double blinks. Each face draws from a seed taken from its path name, so faces blink at different times. Idle blinks move only the `eye_blink` controls of a face whose layer group for them is `Passthrough`, and give way to the eye curves of a montage-owned group as line blinks do. They run only in a game world: an editor preview of a sequence and Bake to AnimSequence never carry them.

## Sequencer

A Natural Lipsync Speech track drives a face from a line on the sequence's clock, so scrubbing and rendering stay in sync.

1. Open your Level Sequence and add the character to it, for example by dragging it from the Outliner into Sequencer.
2. Click + Track on the character's binding and choose Natural Lipsync Speech. It is offered only when the bound actor or component has a Natural Lipsync component. A 2 s section appears at the playhead.
3. Right-click the section and set `Sound` to the wave in its properties. Drag the section's end to the length of the line.
4. Add the same sound on an audio track at the same time. The Speech section plays no audio itself.

Section properties:

- `Sound`: the line. It is a hard reference, so the wave, its lip-sync data and its localized waves cook with the sequence.
- `TrackAsset`: a Lip-Sync Track asset, for a line the audio middleware plays; used when `Sound` is not set.
- `StartFrameOffset`: how far into the line the section starts, in frames of the sequence's tick resolution.
- `BlendInSeconds` (0.1) and `BlendOutSeconds` (0.15): the blend into `Cinematic` when the section starts, and the fade-out of the line and blend back when it ends.
- `bSetCinematicMode` (on): the section sets the `Cinematic` face mode while it is active. When the last section on a face ends, the mode from before the first one comes back, unless something else changed the mode in between.

**Conditions.** Sequencer conditions decide whether a section plays, as on any other track: the conditions on its track, on its row and on the section must all pass. A section they fail leaves the face alone. For a line recorded in more than one take (a voice per character, a platform, a language mix), give each take its own section on the Speech track and on the audio track, under the same condition. A condition is checked when its section starts, and every frame when its result can change during playback, as every condition's can in the editor, so Editor Force True takes effect at the next scrub.

**Baking to an animation.** Right-click the Speech track for two commands:

- Bake to AnimSequence... writes each section into the raw curves of a new AnimSequence on the face's skeleton. A Save Asset dialog asks where, for each section.
- Bake to AnimSequence and Replace Sections... does the same, adds the new AnimSequence to the face's animation track and mutes the section. The new animation section gets the Speech section's conditions.

The component needs a rig profile and a layer profile, and the line must have been baked. A baked AnimSequence keeps the curves of the Natural Lipsync version that made it, so bake again after updating Natural Lipsync.

## Generated line cues

The editor can generate gesture cues for a line: `Gesture` line events whose payload names the kind of gesture a moment calls for, for your game or the gestures module (see "Body gestures") to turn into body animation.

- The speaker gets `Talk`, `Question` or `Shout`, after the kind of sentence each falls in, on the strongest syllable onsets of the voice. Stressed syllables count more, and there are at most `LineCueMaxPerSecond` per second of line.
- A listener gets `Listen`, or `React` after an exclamation, at some of the pauses that end a sentence.
- The weight follows the strength of the onset.

Cues come from the line's source-culture bake and transcript. Every translation with a bake gets override rows that move each speaker cue onto an onset of its own track and each listener cue onto the start of a pause, or remove it when none is within `LineCueSnapSeconds`, so a translation never has more cues than its source. A translation without a bake keeps the source timing.

### Generating cues

1. Turn on `bGenerateLineCues` in Project Settings > Plugins > Natural Lipsync Bake > Line cues. Generation is off by default.
2. Right-click one or more sound waves in the Content Browser and choose Natural Lipsync: Generate Line Cues. The line editor's Regenerate does the same for one line.
3. Save the line events, and any wave that just got a line-events asset.

A missing track is baked first. Lines outside the bake paths, without lip-sync data, excluded, or with `No generated cues` on are skipped. A line without a line-events asset gets one once it has a cue, under `GeneratedLineEventsRoot` (`/Game/NaturalLipsyncLineEvents` by default) at the wave's own path, and its wave points at it. Editor actions are one undo step and save nothing.

While `bGenerateLineCues` is off, a cook leaves generated events, and the override rows that name them, out of every line-events asset, so a build ships the authored events only. Changing the switch recooks the assets that hold generated cues.

### Density settings

| Setting | Default | What it does |
|---|---|---|
| `LineCueWindowSeconds` | 1 s | Speaker cues: each window this long, on either of two grids half a window apart, keeps its best stroke. |
| `LineCueMinSpacingSeconds` | 0.6 s | Speaker cues: the least time between two of them. |
| `LineCueMaxPerSecond` | 0.5 | Speaker cues: at most this many per second of line, rounded half up and at least one; 0 gives none. |
| `LineCueMinStrokeScore` | 0.2 | A stroke scoring below this (0 to 1) never becomes a speaker cue. |
| `LineCueScoreJitter` | 0.15 | How far the seed may move a stroke's score, as a fraction of it, when strokes compete for a cue; 0 makes the seed matter for listener cues only. |
| `ListenerCueMinPauseSeconds` | 0.35 s | Listener cues: the shortest pause after a sentence that can hold one. |
| `ListenerCueChance` | 0.5 | Listener cues: the chance that a sentence end with such a pause gets one. |
| `ListenerCueMinSpacingSeconds` | 2 s | Listener cues: the least time between two of them. |
| `LineCueSnapSeconds` | 0.25 s | Translations: how far a cue may move to land on a stroke or a pause of the culture's own track. |

### Regenerating, editing and removing cues

Regenerating replaces only generated events and their override rows; authored events stay. A line gives the same cues each time while its bake, its transcript and the Line cues settings stay the same. Its seed comes from the source-culture wave's package name, so moving the wave changes it, and Reroll in the line editor stores a new one.

The line editor draws generated events in green, with a small square at the foot. Moving or editing one makes it authored in every culture, even when the edit was made in a translation: from then on it is a person's event, which regenerating and snapping leave alone and a cook keeps with the switch off. Removing one in a translation does the same; in the source culture it deletes the event. Either way the line remembers where the generator had put that cue, and a later regeneration places no cue closer than its role's minimum spacing (`LineCueMinSpacingSeconds` for the speaker, `ListenerCueMinSpacingSeconds` for a listener) to that spot or to an authored gesture of the same role.

Turning on `No generated cues` in a wave's Natural Lipsync Track user data, in the editor, removes the cues the generator made for it, and generation skips the line from then on. Set on the source-culture wave, it covers every culture; on a localized wave, that wave's culture only. Natural Lipsync: Remove Generated Cues in the Content Browser, the line editor's Remove generated and `RemoveGeneratedLineCues` take the generated events and their override rows off a line, with the switch on or off. They keep the line-events asset, the wave's link to it, the seed and the remembered spots; undoing a generation, or not saving it, is what reverts it completely.

Editor scripts use `UNaturalLipsyncEditorBlueprintLibrary::GenerateLineCues` (with `bReroll` for a new seed) and `RemoveGeneratedLineCues`. The commandlet runs both:

```
UnrealEditor-Cmd.exe <Project>.uproject -run=NaturalLipsyncBake -GenerateCues [-Cultures=all|<culture>,...] [-Paths=<content path>,...]
    [-OnlyMissing] [-Report=<file.json>] [-BatchSize=64]
UnrealEditor-Cmd.exe <Project>.uproject -run=NaturalLipsyncBake -RemoveGeneratedCues [-Paths=<content path>,...] [-Report=<file.json>] [-BatchSize=64]
```

Both modes save the line events they change, and the waves whose line-events assets they created. `-Cultures` picks the translations that get override rows; the source culture is always read. When a line's cues change, a translation left out loses its rows and plays the source timing, so name every translation or leave `-Cultures` out. `-OnlyMissing` skips the lines that were generated before and not cleared since, without reading their translations or asking for their tracks. The report goes to `Saved/NaturalLipsync/Reports/NaturalLipsyncLineCues-<UTC time>.json`. Exit codes: 0 success; 1 a line failed, or a package or the report did not save; 2 wrong arguments, which includes `-GenerateCues` while `bGenerateLineCues` is off. `-RemoveGeneratedCues` runs with the switch off.

## Body gestures

The optional `NaturalLipsyncGestures` module turns `Gesture` line events into body animation: each cue picks a clip from a chooser table and starts it so that the clip's key pose lands on the cue's stroke. It needs the engine's Chooser plugin, which Natural Lipsync enables. The plugin ships no gesture clips; use your own, or cut them from long takes (see "Cutting gesture clips from takes").

### Setting up gestures

#### Prepare the clips

A gesture clip is an AnimSequence holding one gesture. Open each clip, right-click the Notifies track at the moment the gesture lands and add a Gesture Key Pose notify. Clips cut from takes in the editor come with one. A clip without a key pose starts at the stroke, with a warning the first time.

#### Give the body a gesture slot

Clips play as dynamic montages on the slot named by `SlotName` in Project Settings > Plugins > Natural Lipsync Gestures (`DialogueGesture` by default). In the body's Animation Blueprint, add a `DialogueGesture` slot in Window > Anim Slot Manager, add a Slot node for it in the AnimGraph, fed by the locomotion pose, and blend it over the upper body only, for example with a Layered blend per bone node whose branch filter starts at a spine bone and whose base pose is the locomotion pose. Compile and save.

#### Build a gesture table

Choose Add > Animation > Chooser Table in the Content Browser and pick Generic Chooser. Set Result Type to Object Of Type and Result Class to `AnimSequence`. Under Parameters, add three Struct Parameters, in this order:

1. `NaturalLipsyncGestureChooserInputs`, as an input. It carries the cue (`Cue`, a tag under `NaturalLipsync.Gesture.Cue`: `Talk`, `Question`, `Shout`, `Listen` or `React`), the character's `Traits` and `Stance`, the `Role` and the stroke's `Strength` (the cue's weight, 0 to 1).
2. `NaturalLipsyncGestureChooserOutputs`, as an input/output. The table writes `PlayRate` and `Weight` here, so a clip is tuned in the table rather than edited; a weight of 0 plays nothing.
3. `ChooserRandomizationContext`, as an input/output, so that random picks avoid repeating the character's recent ones.

A table that declares anything else is skipped, with a warning. Then add columns with Add Column, for example a Gameplay Tag column on `Cue`, an Enum column on `Role`, a Float Range column on `Strength`, Gameplay Tag columns on `Traits` or `Stance`, Output Float columns for `PlayRate` and `Weight`, and a Randomize column bound to the randomization context. Add a row per clip with Add Row and set each row's result to the clip. A row may also point at another chooser table, which is evaluated with the same parameters, so it declares the same three.

#### Choose which table a character uses

Set the table as `SharedTable` in Project Settings > Plugins > Natural Lipsync Gestures, for every character. A character can have its own table as well, in its gesture component's `TableOverride`. A cue picks from `TableOverride` first and from the shared table when that picks nothing.

#### Add a gesture component

Add a Natural Lipsync Gesture component to every character that gestures, speakers and listeners alike:

- `BodyMeshName`: the skeletal mesh component that plays the body's animation (`Body` by default).
- `Traits`: gameplay tags for what the character is like, which tables can route on.
- `Stance`: a tag for how it stands while it talks, or none. Set Stance changes it at runtime.
- `TableOverride`: the character's own gesture table.

#### Follow lines

Right after starting a line, call Follow Line (`FollowLine(Face, Handle, Listener, bSpeakerGestures = true)`) on the speaker's gesture component with the face's Natural Lipsync component, the line's handle and the actor spoken to:

```cpp
#include "NaturalLipsyncComponent.h"
#include "NaturalLipsyncGestureComponent.h"

void AMyCharacter::SayTo(USoundBase* Line, AActor* Listener)
{
    const auto Lipsync = FindComponentByClass<UNaturalLipsyncComponent>();
    UAudioComponent* Audio = nullptr;
    LineHandle = Lipsync->PlaySpeech(Line, FaceMesh, nullptr, 0.f, Audio);
    FindComponentByClass<UNaturalLipsyncGestureComponent>()->FollowLine(Lipsync, LineHandle, Listener);
}
```

The line's gesture cues come from its line events, authored or generated (see "Line events" and "Generated line cues").

### How gestures play

Follow Line sends each of the line's gesture cues `CueLeadSeconds` (1 s by default) ahead of its stroke: speaker cues to the speaker, listener cues to the listener's gesture component. `bSpeakerGestures = false` sends the listener cues only, and `SetLineListener` names a listener known only later. While it follows a line, the component sets the face's `AnticipationSeconds` and puts the old value back afterward. It stops when the line's session finishes, when it follows another line, on `StopFollowingLine` and at `EndPlay`. When the session finishes, every gesture component a cue of the line played on blends out its gesture over `LineEndBlendOutSeconds`. A face takes one follower at a time.

The component starts the clip so that its key pose falls on the cue's stroke. When the stroke is too close to play the clip from its beginning, the clip starts partway in. A newer gesture cuts short the one playing once that one is past its key pose; until then, and while a gesture waits to start, cues play nothing. Play Cue (`PlayCue(Cue, Role, Strength, StrokeDelaySeconds)`) plays a cue from your own code in the same way, and Stop Gestures blends out the gesture playing. Get Followed Line, Get Line Listener, Follows Speaker Gestures and Get Stance report the component's state.

Gestures are cosmetic and local to each machine; nothing plays on a dedicated server. They are timed in world time while a line plays in real time, so under time dilation a key pose drifts off its stroke. A gesture never cuts short a montage the component did not start: while one plays, cues play nothing. A montage whose slots are all listed in `InterruptibleSlots` is the exception; a gesture stops it when its slot is in the gesture slot's group.

| Setting | Default | What it does |
|---|---|---|
| `SharedTable` | none | The gesture table for every character, evaluated after its `TableOverride`. Loaded as gesture components begin play. |
| `CueLeadSeconds` | 1 s | How long before its stroke a followed line's cue arrives. A clip whose key pose lies further in plays from partway in. |
| `SlotName` | `DialogueGesture` | The montage slot gestures play on. |
| `BlendInSeconds`, `BlendOutSeconds` | 0.3 s, 0.4 s | The blend in, and the blend out at a clip's end. A clip a newer gesture cuts short blends out over the newer one's blend in. |
| `LineEndBlendOutSeconds` | 0.4 s | The blend out of gestures still playing when a followed line ends. |
| `BlendOption` | Quadratic In Out | The blend curve. |
| `InterruptibleSlots` | none | Slots whose montages a gesture may stop. |

## Cutting gesture clips from takes

A gesture table wants short clips, one gesture each, with a key pose where the gesture lands. If your gestures come as long takes, such as a minute of an actor talking, the editor can cut them into clips.

1. **Propose cuts.** In the Content Browser, right-click the take (an animation sequence) and choose Natural Lipsync: Propose Gesture Cuts. A cut sheet appears next to the take, named after it with `_GestureCuts`, with a bar for every gesture it found. Select several takes to do them all at once.
2. **Review the cut sheet.** Open the cut sheet. It plays the take once from its start, so its timeline is the take's. Each bar on the Gesture cuts track is one clip, and the Gesture Key Pose inside it, on the Key poses track, marks where that gesture lands. Drag a bar to move the clip, drag its ends to change where the clip starts and stops, and delete the bars you do not want. To add a clip, add a Gesture Cut notify state and put a Gesture Key Pose notify inside it. Select a bar to set its `ClipName`, `Cue`, `MinStrokeStrength` and `MaxStrokeStrength` in the Details panel. Cutting ignores the cue and strengths; they are there for the clip's row in a gesture table.
3. **Cut the clips.** Right-click the cut sheet and choose Natural Lipsync: Cut Gesture Clips. Each bar becomes an animation sequence in a `Gestures` folder next to the take, named by the bar's `ClipName`. Propose names the bars after the take with `_G` and a number, in time order, so a take `AS_Talk` gives `AS_Talk_G01`, `AS_Talk_G02` and so on; a bar with no `ClipName` gets the take's lowest free number when it is cut. A notification reports what was cut and lists any bar that was skipped, with the reason. The Output Log keeps the same text.
4. **Save.** Neither action saves, and neither can be undone. Save the cut sheet and the clips.
5. **Add the clips to a gesture table.** Give each clip a row in your gesture table (see "Body gestures"), with the bar's cue in the row's cue column and its stroke strengths as the row's range for `Strength`. The plugin does not add rows for you; with many clips, have an editor script do it (see "Settings and scripting" below).

### Reviewing a cut sheet

Proposals come from how fast the hands move. Each hand is measured against an upper spine bone, so the body turning or swaying does not count. A gesture starts when the faster hand moves faster than the take's median hand speed (or `SpeedFloor`, if that is higher), and its key pose goes where that hand slows down after its fastest moment. It cannot tell a gesture from any other quick hand movement, so check each bar:

- Quick hand movements of a fraction of a second get bars too. Delete the ones that do not read as a gesture.
- Gestures play over the upper body, so the legs do not follow a bar in which the actor turns or steps. Shorten such a bar or delete it.
- Move the key pose to the moment the gesture lands. When the clip plays, that moment falls on the cue's stroke. A bar without a key pose inside it is not cut.
- Keep one key pose in each bar, and none on an end two bars share. In time order, each bar takes the earliest key pose inside it, ends included, that no earlier bar took, so a stray key pose can move into the next bar.

### What a clip holds

A clip gets the take's bone tracks and float curves over the bar's range, and the take's skeleton, retarget source and compression settings. Transform curves and bone attributes are not copied. Root motion is off, and the clip's only notify is its Gesture Key Pose. A pop, one key where a hand jumps away and comes straight back, is repaired.

### Cutting again

You can edit the cut sheet and cut again. A clip that exists is cut again in place, so the table rows and anything else that use it keep it. Its keys and notifies are replaced, so make changes on the cut sheet rather than in the clip. A bar you rename makes a new clip and leaves the old one as it was.

Cutting never overwrites an asset it did not make. Each clip records its take in its package metadata, and a bar is skipped when its name is taken by any other asset, or by a clip cut from another take that can still be found. A renamed take still cuts its own clips again.

### Limits

- Takes in engine content (under `/Engine/`, `/MetaHumanCharacter/` or an engine plugin's folder) are left alone. Duplicate the take into your project and cut the copy.
- The take has to play at rate scale 1.
- Propose Gesture Cuts leaves a take alone once it has a cut sheet, so your edits are never replaced. To start over, delete the cut sheet and propose again.
- The take's skeleton needs the `LeftHandBone`, `RightHandBone` and `ReferenceBone` of the settings. The defaults are MetaHuman bone names; set your own for other rigs. Without `FacingBone`, clips are cut without being faced forward, and nothing warns about it.

### Settings and scripting

The settings are in Project Settings > Plugins > Natural Lipsync Gesture Cuts, saved to `DefaultEditor.ini`.

| Setting | Default | What it does |
|---|---|---|
| `LeftHandBone`, `RightHandBone` | `hand_l`, `hand_r` | The wrist bones whose speed finds gestures. |
| `ReferenceBone` | `spine_05` | The upper spine bone the hands are measured against. |
| `FacingBone` | `pelvis` | The bone that `bFaceForward` turns clips by. |
| `SpeedFloor` | 20 cm/s | The lowest hand speed that starts a gesture. A take's median hand speed is used instead when it is higher, so this matters most in calm takes. |
| `LowSpeedRatio` | 0.35 | A gesture lasts while the faster hand stays above this fraction of the speed that starts one. Lower values make longer clips. |
| `MinHoldSeconds` | 0.3 s | Gestures closer together than this become one. |
| `MaxClipSeconds` | 4 s | A longer gesture is split at its slowest moment, and again, until no part is longer or none can be split. |
| `MinPartSeconds` | 0.8 s | The shortest part a split may leave. |
| `KeyPoseSpeedRatio` | 0.25 | The key pose goes where the hand, after its fastest moment, drops below this fraction of that speed, or at a brief pause before then. |
| `bFaceForward` | on | Turns and moves each clip so `FacingBone` faces and stands, on average over the clip, as in the reference pose, so clips from different moments of a take face the same way. |
| `PopMinJump` | 10 cm | A single key where a hand jumps at least this far and comes straight back is a pop. Proposals smooth pops over and clips have them repaired. |
| `CutSheetSuffix` | `_GestureCuts` | Added to the take's name to name its cut sheet. |
| `ClipFolder` | `Gestures` | The folder next to the take that clips go into. |

Editor scripts use `UNaturalLipsyncGestureCutLibrary` (`unreal.NaturalLipsyncGestureCutLibrary` in Python), in the `NaturalLipsyncGesturesEditor` module. `ProposeGestureCuts` and `CutGestureClips` do what the two actions do and save nothing. `ReadGestureCuts` lists a cut sheet's bars with their clip paths, cues, stroke strengths and times, for a script that adds a table row per clip. It lists the bars that were not cut too, so check `bHasKeyPose` and that an asset exists at `ClipPath` before adding a row.

## StreamingADA: live A3 and B3 bakes

Live A3 and B3 bakes run Epic's StreamingADA model, from the engine's StreamingADA plugin (Beta). They are opt-in, and the plugin does not redistribute the model.

### Live A3

Live A3 is a live analysis tier built on StreamingADA, off by default and limited to desktop platforms (Windows, Linux, Mac).

1. Check in Edit > Plugins that the engine's StreamingADA plugin is enabled. Natural Lipsync enables it along with itself, unless the project turned it off.
2. Run Tools > Natural Lipsync > Create project copy of the StreamingADA model. It copies the engine model to `/Game/NaturalLipsync/ADA/xsada_face_base_fp32_v2_0_0_Desktop` with only the runtimes live A3 uses, points the ADA settings' `Model` at the copy and writes `DefaultGame.ini`; the engine model is not modified. Headless: `-run=NaturalLipsyncAdaCopy [-DirectML | -NoDirectML]`.
3. Turn on `bEnableLiveA3` in Project Settings > Game > Natural Lipsync ADA.

Live A3 then analyzes what A1 would otherwise analyze: played waves without a track, streams and voice. `NaturalLipsync.Live.MaxA3Streams` (2 by default) caps how many lines use it at once; the rest fall back to A1, and a line keeps its A3 slot until it ends. Voice-chat lines take A3 only with `NaturalLipsync.A3.AllowVoiceChat 1`. Its output trails the audio by `NaturalLipsync.A3.LagMs` (160 by default), which the plugin compensates.

The same page holds the other Live settings: `LiveLookaheadMs` (200 ms; 160 to 240 is supported), `SolverPoolSize` (2; live A3 needs at least one solver) and `bLiveUseDirectML` (on), which runs live A3 on DirectML on Windows when it can and on the CPU runtime otherwise. Run the copy action again after changing `bLiveUseDirectML`.

With live A3 on, a cook with only desktop platforms cooks the model copy, and every other cook leaves it out. Desktop and console platforms in one cook session fail the cook. Without StreamingADA enabled, the cook warns and treats live A3 as off.

### B3 bakes

B3 runs StreamingADA over each line's audio at bake time and stores the 79 MetaHuman face controls it writes, 50 times a second, beside the line's aligned phones, which it bakes as B2 does (see "StreamingADA audio model (B3)" for when to use it and how a line selects it).

Set up every machine that bakes or cooks B3 lines:

1. Check that StreamingADA is enabled and run Tools > Natural Lipsync > Create project copy of the StreamingADA model, as for live A3.
2. Set `CalibrationClip` in Project Settings > Game > Natural Lipsync ADA to a sound wave holding a few seconds of clean speech; one of your own voice-over lines works. It is loaded only while baking and never cooked.
3. Set up the aligner model as for B2 (step 2 of the walkthrough): B3 aligns the transcript too.

The first B3 bake of an editor or cook session measures how far the model's output trails the audio by running the calibration clip through it and finding the delay at which the jaw best follows the clip's loudness. The log reports it (`B3 is ready on ...: the model trails the audio by ... ms`). Every bake shifts its curves back by that delay, rounded to 5 ms. When the session cannot start (no StreamingADA, no model, no clip, a clip the jaw does not follow), B3 is unavailable until one of its ADA settings or `NaturalLipsync.Bake.ForceCpu` changes, and its lines bake with B2, each line's report saying why. `BakeLookaheadMs` (300 ms) is the lookahead B3 bakes give the model.

`bBakeUseDirectML` (on by default) runs B3 on DirectML on Windows when a D3D12-capable graphics card answers and the model copy keeps DirectML data; otherwise, and on Linux and Mac, it runs on the CPU. The copy action keeps DirectML data when live A3 prefers DirectML or a culture policy uses B3; for B3 lines picked one by one, make the copy with `-run=NaturalLipsyncAdaCopy -DirectML`. `NaturalLipsync.Bake.ForceCpu 1` forces the CPU on one machine, such as a build agent. When a DirectML solve fails during a session, that line bakes again on the CPU and the rest of the session stays there. The runtime is part of the bake key, so CPU and DirectML bakes never share a cache entry; DirectML results can still differ slightly between graphics cards and drivers, so force the CPU for a cook that must produce byte-identical output.

`BakeSolverPoolSize` (4 by default) sets how many solvers bakes share, each with its own copy of the model in memory; a bake waits while all of them are busy. The editor pauses while B3 makes the solvers on the game thread, the first time a line set to B3 is prepared and again after these settings change; a larger pool pauses longer.

**Moods.** A line's Mood, from the line editor or a line-metadata adapter, picks one of the model's moods, case ignored: `neutral`, `happy` (also `happiness`, `joy`), `sad` (`sadness`), `disgust`, `anger` (`angry`), `surprise` (`surprised`), `fear` (`afraid`), `confident` (`confidence`), `excited` (`excitement`), `bored` (`boredom`), `playful` (`playfulness`), `confused` (`confusion`). Any other name bakes neutral, with a warning in the line's report. The mood shapes the baked mouth, and in the `Dialogue` and `Cinematic` face modes the emotion layer still adds its pose on top, so tune emotion poses against lines that have a mood.

Fusion, which enforces the aligned closures on the face curves, runs only with `bFusionCleared` (Project Settings > Plugins > Natural Lipsync Bake > Backends) and the culture policy's `bApplyFusion`, both off by default. A cooked game carries the baked curves only; it never loads the model unless live A3 is on.

### Solver threads

The plugin has no thread setting of its own for the live A3 solver or the aligner. The CPU runtime takes its thread count from the engine: Project Settings > Plugins > NNERuntimeORT > Game threading options (Editor threading options in the editor) > Intra-op thread count. Games default to 1, so raise it there if live A3 falls behind on a CPU-bound machine.

## Cooking and shipping

A cook bakes every line under the bake paths that the DDC lacks, with the same rules as the editor, so the cook machine needs the aligner model unless the cache is shared (see "The derived-data cache"). A line whose bake fails cooks without a track, with the message "the lip-sync bake did not produce a track (...); it cooks without one."

Pass `-NaturalLipsyncShippingCook` to Shipping and Test cooks; through UAT, `-AdditionalCookerOptions=-NaturalLipsyncShippingCook`. With it:

- a Light story line fails the cook when `bLightInStoryIsError` is set in the bake settings (otherwise it is a warning);
- a layer profile that turns on a gated layer fails the cook while `bLayerProfileGatesCleared` is off (see "Extra face layers");
- a cooked package that references placeholder voice-over is an error rather than a warning;
- `-NaturalLipsyncCookPlaceholders` in the same session is an error, and no placeholders are cooked.

At the start of every cook, Natural Lipsync also reads every `.ini` file the cooked game stages (the project's `Config` folder, each `Platforms/<Platform>/Config` folder and the `Config` folders of the project's plugins) for text-to-speech vendor credentials: AWS, Azure and ElevenLabs keys, and any key whose name ends in `ApiKey`, `SecretKey`, `AccessKey`, `SubscriptionKey` or `PreviewVendorKeys` with a long value, commented-out lines included. Each match is an error that names the file and line, never the value, and fails the cook. Keep such keys in per-user settings, which live under `Saved` and are never staged.

What a cook leaves out: line overrides, the aligner model, the calibration clip and other bake-only data, placeholders (unless asked for), and the StreamingADA model copy unless live A3 is on in a desktop-only cook. Runtime language packs, text banks and project lexicons are cooked.

## Performance

**LOD tiers.** Faces scale down by LOD. The layer profile's `LodTiers` map mesh LODs to tiers; each row has a `MinLod`, and the last row whose `MinLod` is at or below the face's current LOD wins. Both shipped profiles use `T0Full` from LOD 0, `T1NoTongue` from LOD 3 and `T2JawAndLips` from LOD 7.

| Tier | What is written |
|---|---|
| `T0Full` | Everything. |
| `T1NoTongue` | Everything but the tongue. |
| `T2JawAndLips` | Jaw and lips only, no emotion. |
| `T3JawBone` | Only the node's `JawFallbackBone`, rotated by `JawFallbackOpenRotation` at full `JawOpen`. |
| `T4ClockOnly` | Nothing; the line's clock keeps running. |

Above `RigLogicLodThreshold`, the face drops to the jaw-bone tier, or to clock-only without a fallback bone. Set `JawFallbackBone` and `JawFallbackOpenRotation` (measured on your rig, as for a jaw-bone profile) in the node's Details panel under Natural Lipsync > LOD. A face not rendered for `NaturalLipsync.Lod.OffscreenSeconds` (0.25 by default) writes nothing.

**Heavy lanes.** A track's heavy lane, its per-frame face curves from B3 or an ARKit import, loads separately from the rest of the track, by default when its line starts. Heavy lanes are evicted to stay within `NaturalLipsync.MaxResidentTrackKB`, and Prefetch Tracks loads them ahead of a dialogue.

**Live analysis** is capped by `NaturalLipsync.Live.MaxA1Streams` and `NaturalLipsync.Live.MaxA3Streams`. Live A3 and the aligner run on ONNX Runtime with the thread count described under "Solver threads".

## Console variables

Defaults are the desktop values; set other platforms' values in `[SystemSettings]` of their `Engine.ini`.

| Variable | Default | Effect |
|---|---|---|
| `NaturalLipsync.MaxResidentTrackKB` | 16384 | KiB budget for evictable heavy payloads. |
| `NaturalLipsync.Heavy.Prefetch` | 1 | Prefetch the heavy lane at line start (0: on first use). |
| `NaturalLipsync.Heavy.IoPriority` | 2 | Heavy-lane read priority, 0 Low to 3 High. |
| `NaturalLipsync.Heavy.CrossFadeMs` | 60 | Fade to a heavy lane that arrives late. |
| `NaturalLipsync.Live.MaxA1Streams` | 64 | Cap on live A1 streams. |
| `NaturalLipsync.Live.MaxA3Streams` | 2 | Cap on live A3 streams. |
| `NaturalLipsync.Live.HoldMs` | 100 | Hold of the last live frame when analysis falls behind. |
| `NaturalLipsync.Live.MaxCatchUpHops` | 25 | 20 ms hops of a stream analyzed ahead of playback per analysis job. |
| `NaturalLipsync.Stream.RingSeconds` | 30.0 | Audio a stream buffers for playback and analysis. |
| `NaturalLipsync.Stream.GapMs` | 200 | Time without pushes, past the last push's length, that pauses an analysis stream. |
| `NaturalLipsync.Tap.RingMs` | 500 | Audio each source tap keeps for live analysis. |
| `NaturalLipsync.A3.LagMs` | 160.0 | How far live A3 output trails its audio. |
| `NaturalLipsync.A3.AllowVoiceChat` | 0 | 1: voice-chat lines may use live A3. |
| `NaturalLipsync.Voip.LevelGain` | 1.0 | Gain on a talker's voice level before it moves the jaw. |
| `NaturalLipsync.A1.RefOffsetDb` | 0.0 | Offset of the loudness reference A1 opens the jaw against. |
| `NaturalLipsync.A1.ClosureHints` | 1 | A1 lip closures at loudness dips (0: jaw only). |
| `NaturalLipsync.A1.Tilt` | 0 | 1: A1 shapes the lips from spectral tilt. |
| `NaturalLipsync.Latency.OutputMs` | 40.0 | Render-to-audible lead subtracted from the clock. |
| `NaturalLipsync.Latency.FollowStartMs` | 0.0 | Start latency of followed audio. |
| `NaturalLipsync.Latency.PercentDeliveryMs` | 16.7 | How late playback-percent updates arrive. |
| `NaturalLipsync.Clock.SlewMaxCorrectionMs` | 50.0 | Smaller corrections are slewed, larger ones jump. |
| `NaturalLipsync.Clock.SlewRate` | 0.1 | Largest slew per frame (0.1: 0.9x to 1.1x speed). |
| `NaturalLipsync.Clock.DriftToleranceMs` | 25.0 | Drift that re-anchors the clock. |
| `NaturalLipsync.Tap.GraceMs` | 150 | Time without tap buffers before the tap counts as missing. |
| `NaturalLipsync.Tap.GapMs` | 100 | Gap that makes the clock dead-reckon. |
| `NaturalLipsync.Tap.SilentMs` | 500 | All-zero audio this long counts as silent. |
| `NaturalLipsync.Session.HandoverMs` | 100 | Fade when a new line takes over a face. |
| `NaturalLipsync.Session.SourceFadeMs` | 60 | Fade when what drives a line's mouth changes (see "What drives the mouth"). |
| `NaturalLipsync.Session.RestMs` | 100 | Ramp to and from rest on virtualization. |
| `NaturalLipsync.Session.TextTailMs` | 200 | Time a text line stays after its last phone. |
| `NaturalLipsync.Lod.OffscreenSeconds` | 0.25 | Time a face may go unrendered before it writes nothing. |

Bake variables, for the editor and the commandlet: `NaturalLipsync.Bake.MaxConcurrent` (concurrent bakes; 0, the default, is half the cores, at least 1), `NaturalLipsync.Bake.UseDdc` (0 bypasses the DDC, for debugging), `NaturalLipsync.Bake.LogKeys` (1 logs bake keys at Verbose) and `NaturalLipsync.Bake.ForceCpu` (1 runs B3 bakes on the CPU).

Debug: `NaturalLipsync.Anim.ForceTier` (0 to 4 forces a LOD tier, -1 picks it by LOD; ignored in Shipping), `NaturalLipsync.Anim.ForceRouteB 1` (MetaHuman controls through RigLogic instead of the profile's table) and `NaturalLipsync.Debug.DumpTrack <SoundPath>` (not in Shipping), which logs a wave's track: storage, backend, tier, Light reason, culture and bake key.

The plugin's own test and measurement tools are in the build as well: the console commands `NaturalLipsync.Debug.PlatformSmoke` (runs the runtime kernels on synthetic input and compares them with known results), `NaturalLipsync.Debug.L10nCycle` (switches culture and checks that waves load with a track of that culture) and `NaturalLipsync.Debug.PerfSessions` (synthetic sessions on every component, with an optional CPU trace), and the commandlets `NaturalLipsyncTargetReport` (a CSV of a pack's phone targets), `NaturalLipsyncAlignEval`, `NaturalLipsyncG2PEval` and `NaturalLipsyncQaEval`, which score the aligner, a pack's pronunciations and the bake backends against labeled reference sets. A game does not need them. `NaturalLipsync.Live.MaxA2Streams`, `NaturalLipsync.Live.BudgetMsPer20ms`, `NaturalLipsync.Live.MaxAlignSeconds` and `NaturalLipsync.Live.AlignMinConfidence` belong to the reserved A2 and AlignedS tiers and have no effect in this version.

## Troubleshooting

**The face does not move at all.** Check, in order: the face's Animation Blueprint has a Natural Lipsync Apply node (and, on a MetaHuman, it feeds RigLogic directly); the actor that owns the face mesh has a Natural Lipsync component with a `RigProfile`; a face other than a MetaHuman uses `LP_LsaRigDefault` or a copy as its `LayerProfile`; the line is not excluded. Without a profile the node passes the pose through and logs "Natural Lipsync has no rig profile and passes the pose through." (or "no layer profile") once.

**The mouth moves, but only the jaw opens and closes.** The line has no track, or a Light-A one, and is animated from loudness. Check its cell in the Coverage Matrix: `No user data`, `Stale`, or `Light-A` with a reason.

| Message | Fix |
|---|---|
| "the wave has no lip-sync data; ..." | Press Fix on the Line state validator's message or in the line editor, then save the wave; or run the commandlet with `-Attach` or `-AttachOnly`. |
| "the wave has no lip-sync data and cannot get any: ..." | Move the wave under `BakePaths`, or add its folder there. |
| "... is outside the bake paths" | Add the folder to `BakePaths`. |
| "no aligner: aligner model not configured" | Set `AlignerModelFile` on every machine that bakes. |
| "aligner token file missing: ..." | Put `tokens.txt` (or `vocab.json`) beside the model. |
| "no aligner: NNERuntimeORT not enabled" | Enable NNERuntimeORT. |
| "Culture policy '...' is not a canonical culture ..." | Write cultures as `en`, `pl`, `en-us`. |
| "Natural Lipsync: TranscriptMismatch; ..." or "... LowConfidence; ..." | Fix the transcript, or confirm it in the line editor. |
| "Natural Lipsync: locked track baked from different audio; ..." | Unlock and lock the line again. |
| "... no Natural Lipsync Apply node in the face's post-process or anim Blueprint" | Step 6 of the walkthrough. |
| "... is engine content; duplicate the post-process AnimBP into /Game ..." | Use a `/Game` copy and point the face mesh at it. |
| "...: no RigProfile assigned, ..." | Set `RigProfile` on the component, or `RigProfileOverride` on the node. |
| "DNA changed since this profile was baked; re-bake ..." | Run Natural Lipsync: Bake from Source Mesh again. |
| "... should feed the RigLogic node's input pose directly ..." | Connect the node straight to RigLogic. |
| "No runtime language pack is configured for culture ..." | Add the culture to `RuntimeLanguagePacks`, if it has a pack. |
| "... plays without source tap buffers ..." | The sound renders to no submix, or `au.BypassAudioPlugins` is set; the audio counts as silent. |
| "...: the lip-sync bake did not produce a track (...); it cooks without one." | Fix the reason given, then cook again. |
| "Skipping gesture table ...: its parameters are not ..." | Give the table exactly the three gesture parameters, in order (see "Body gestures"). |
| "Gesture clip ... has no Gesture Key Pose notify; it starts at the stroke." | Add a Gesture Key Pose notify where the gesture lands. |
| "The section's line has no lip-sync track yet; bake the line first." | Bake the line (Bake selected in the Coverage Matrix), then bake the section again. |
| "The Natural Lipsync component needs a rig profile and a layer profile." | Set both on the component before baking a Speech section. |
| "Natural Lipsync: <file>:<line> holds what looks like a vendor key ..." | Remove the key from the staged `.ini` file (see "Cooking and shipping"). |

Natural Lipsync Speech is missing from a binding's + Track menu when the bound actor or component has no Natural Lipsync component. Natural Lipsync: Generate Line Cues is unavailable while `bGenerateLineCues` is off.

## Third-party notices

`ThirdPartyNotices.txt` holds the notices and licenses of the data the plugin is built from. A game that uses the plugin reproduces some of them in its documentation, such as its credits or legal notices:

- Every game: the Unicode notice, since Unicode character data is compiled into the runtime modules.
- A game that cooks the en-US pack: the CMU Pronouncing Dictionary notice and license.
- A game that cooks the pl pack: the Polish MFA dictionary attribution and license link (CC BY 4.0) and the Epitran notice and license (MIT).

A pack's `DataNotice` holds the text for that pack, and `ThirdPartyNotices.txt` holds all of them. The aligner model and the StreamingADA model are not part of the plugin and keep the terms of their own distributions.
