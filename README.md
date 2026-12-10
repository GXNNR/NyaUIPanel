# NyaUIPanel 3.2.3

## User Manual & Complete Function Guide

**Creator:** GX2NNR
**Discord:** gx2nnr
**Compatible with:** Adobe After Effects 2020+ (Windows installer included, manual install on macOS)

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [What's New in 3.2.3](#2-whats-new-in-323)
3. [Requirements](#3-requirements)
4. [Installation](#4-installation)
5. [First Launch](#5-first-launch)
6. [Interface Overview](#6-interface-overview)
7. [Modular Layout](#7-modular-layout)
8. [NyaUI Tools](#8-nyaui-tools)
   * [Declutter](#81-declutter)
   * [RenderHub](#82-renderhub)
   * [Precomp](#83-precomp)
   * [True Comp Duplicator](#84-true-comp-duplicator)
   * [Watch Tower](#85-watch-tower)
   * [MarkTools](#86-marktools)
   * [BeatMarks](#87-beatmarks)
   * [AudioGuide](#88-audioguide)
   * [Expression Manager](#89-expression-manager)
   * [Reduce 2X](#810-reduce-2x)
   * [Hide Layer](#811-hide-layer)
   * [Comp Manager](#812-comp-manager)
   * [Move Attributes](#813-move-attributes)
9. [Motion Tools](#9-motion-tools)
   * [Easing](#91-easing)
   * [Keyframe FX](#92-keyframe-fx)
   * [Anchor & Null](#93-anchor--null)
   * [Sequence](#94-sequence)
   * [Loop](#95-loop)
   * [Shapes](#96-shapes)
   * [Layer Order](#97-layer-order)
   * [FX & Reset](#98-fx--reset)
10. [NyaPresets](#10-nyapresets)
11. [NyaScripts](#11-nyascripts)
12. [NyaExtensions](#12-nyaextensions)
13. [Settings and Themes](#13-settings-and-themes)
14. [Automatic Updates](#14-automatic-updates)
15. [Stability](#15-stability)
16. [Persistent User Data](#16-persistent-user-data)
17. [Backup and Migration](#17-backup-and-migration)
18. [Troubleshooting](#18-troubleshooting)
19. [Quick Reference](#19-quick-reference)
20. [Safety and Usage Notes](#20-safety-and-usage-notes)
21. [Video Tutorial](#21-video-tutorial)
22. [License](#22-license)
23. [Credits](#23-credits)

---

# 1. Introduction

**NyaUIPanel** is an Adobe After Effects extension created by **GX2NNR**.

It combines multiple production utilities into one dockable panel, reducing the need to repeatedly open separate scripts or perform repetitive After Effects operations manually.

NyaUIPanel is divided into four main sections:

### NyaUI
The main workflow and production tools, plus the Motion animation tools, in a layout you can rearrange.

### NyaPresets
A searchable personal library for After Effects `.ffx` animation presets.

### NyaScripts
A searchable personal library and launcher for external After Effects scripts (`.jsx`, `.jsxbin`, `.js`).

### NyaExtensions
A quick launcher for every After Effects extension installed on the computer.

User settings and libraries are stored separately from the panel itself, so updates never touch your data.

---

# 2. What's New in 3.2.3

* **Everything inside the panel.** Declutter, RenderHub, MarkTools, Hide Layer and Comp Manager no longer open separate windows: they open inside NyaUIPanel, like X-PRESER.
* **BeatMarks (new).** Load an audio layer, see its waveform and put markers on the kick, snare and hi-hat. See [BeatMarks](#87-beatmarks).
* **AudioGuide (new).** Puts the main audio inside every precomp, in sync, so you can animate to the music anywhere. See [AudioGuide](#88-audioguide).
* **RenderHub, rebuilt.** Render compositions or single layers, with format and size presets, your own After Effects templates, and the result imported back into the project and the timeline.
* **NyaParallax, redesigned.** A depth map of your layers, a live preview of the move, and no camera needed beforehand.
* **Declutter in one click.** **Shift+Click** organizes the project with your last settings.
* **Anchor & Null.** Parent no longer moves the layers, nulls are created centered, and **Shift+Click** on Per layer parents each layer to its own null.
* **MarkTools.** Several scrollers can live in the same comp, and Nya Proximity lets you pick which one the layers react to.
* **Start Timecode.** Precomps made with PRECOMP (which keep the original timecode) now work correctly with every tool.

<img width="340" height="560" alt="nya_new_edit" src="https://github.com/user-attachments/assets/4c5504d2-5d5b-4931-84be-aafa8d51011a" />
<img width="340" height="560" alt="nya_new_S" src="https://github.com/user-attachments/assets/55546e99-d759-44f3-b7ae-f54f5eddbf67" />
<img width="340" height="560" alt="nya_new_presets" src="https://github.com/user-attachments/assets/f1566197-de9e-4647-8a49-958a48eb6414" />
<img width="340" height="560" alt="nya_new_M" src="https://github.com/user-attachments/assets/5b0ed515-c66c-45d1-915a-cc423a901875" />


* **This is EasyLayer EasyLayersLite 3.0.0.**

<img width="440" height="330" alt="el_10_top" src="https://github.com/user-attachments/assets/b05139ee-442d-4f73-9d9c-77d52c42cfd4" />


See `CHANGELOG.md` for the full list.

---

# 3. Requirements

* Adobe After Effects 2020 or newer
* Windows (installer included) or macOS (manual install)
* The NyaUIPanel package from the [Releases page](https://github.com/GXNNR/NyaUIPanel/releases)

No administrator rights are needed: the extension installs in your user folder.

---

# 4. Installation

## 4.1 Upgrading from 2.x (important)

If you used a previous version, **remove the old file** from the ScriptUI Panels folder before installing:

```text
C:\Program Files\Adobe\Adobe After Effects <version>\Support Files\Scripts\ScriptUI Panels\NyaUIPanel V2.x.jsx / .jsxbin
```

If the old panel stays there, its Watch Tower timer can keep running and bring back the modal dialog error. Your presets, scripts and settings are kept and read automatically by 3.0.

## 4.2 Windows

1. Download `NyaUIPanel_<version>.zip` from the [Releases page](https://github.com/GXNNR/NyaUIPanel/releases) and extract it.
2. Close After Effects.
3. Double-click `INSTALAR_Windows.bat`.
4. Open After Effects and go to **Window → Extensions → NyaUIPanel**.

The installer copies two extensions into `%APPDATA%\Adobe\CEP\extensions`:

```text
com.nya.uipanel       the panel
com.nya.watchtower    the Watch Tower background service (no window)
```

It also enables loading of unsigned extensions for your user, which is required for extensions distributed outside Adobe Exchange.

## 4.3 macOS

1. In Terminal:

```text
defaults write com.adobe.CSXS.11 PlayerDebugMode 1
defaults write com.adobe.CSXS.12 PlayerDebugMode 1
```

2. Copy `com.nya.uipanel` and `com.nya.watchtower` to:

```text
~/Library/Application Support/Adobe/CEP/extensions/
```

3. Restart After Effects and open **Window → Extensions → NyaUIPanel**.

## 4.4 Uninstall

Run `DESINSTALAR_Windows.bat`. Your data in `Documents` is not removed.

---

# 5. First Launch

The panel opens with four tabs:

```text
NyaUI
NyaPresets
NyaScripts
NyaExtensions
```

and a gear button (**⚙ Settings**) on the right.

The status bar at the bottom shows the result of every action. The panel remembers the last tab you used.

---

# 6. Interface Overview

| Area | What it does |
| --- | --- |
| **NyaUI** | Tool buttons and Motion tools in sections you can rearrange |
| **NyaPresets** | `.ffx` preset library |
| **NyaScripts** | Script library and launcher |
| **NyaExtensions** | Opens any installed extension |
| **⚙ Settings** | Theme, updates, layout export/import, data folders |
| **Status bar** | Result of the last action |
| **Top banner** | Update notices |

---

# 7. Modular Layout

Click **✎ Edit layout** in the NyaUI tab to enter edit mode. Click **✔ Done** when finished. Changes are saved automatically.

In edit mode you can:

* **Move buttons:** drag them to reorder, or drop them into another section.
* **Rename / recolor:** click a button to change its label and color. The color tints the icon and the border.
* **Hide:** click the **×** on a button or tool. Hidden items can be added back with **+ Button**.
* **+ Button:** add a hidden Motion tool, a hidden button, any script file (`.jsx`, `.jsxbin`) or any preset file (`.ffx`).
* **Motion tools** always take the full width of the panel. Their controls are frozen while editing so they can be dragged.
* **+ Section:** create a new section. Sections can be renamed, moved up/down, collapsed or deleted.
* **Size:** **S** (compact list), **M** (cards) or **L** (large cards).

Outside edit mode, click a section title to collapse or expand it.

Layouts can be exported and imported from **⚙ Settings → NyaUI layout**, and reset to the default buttons at any time.

---

# 8. NyaUI Tools

Most tools open **inside the panel**. Close them with the **×** at the top right to go back to your buttons. Every action that changes the project is a single undo step (**Ctrl+Z** in After Effects).

---

## 8.1 Declutter

**DECLUTTER** organizes the project into folders at the project root and can remove unused duplicate imports.

| Click | Result |
| --- | --- |
| Click | Opens Declutter inside the panel |
| Shift+Click | Organizes the project right away with the last settings |

### Built-in folders

```text
VIDEO   IMAGE   COMPOSITIONS   AUDIO   PSD   SOLIDS   3D   OTHER
```

Tick the folders you want, or **All**. Each folder gets its own label color and is created only when needed. Existing root folders with the same name are reused. **OTHER** (unknown formats) is only used when its checkbox is ticked, even with **All** enabled.

### Custom folders

Click **+** to create your own rules:

* **Name** and **Color**
* **Extensions**, for example `png, jpg, mov`
* **Name contains**, for example `intro, title` (works for compositions and footage)

An item goes into a custom folder if its extension is listed **or** its name contains one of the words. Custom folders are checked before the built-in ones. **Edit** changes a rule; **Delete** removes the rule (the folder in the project is not deleted).

### Options

* **Only items loose in the project root:** items already inside your own folders are left alone.
* **Remove unused duplicates:** when the same file is imported several times, one copy is kept (preferably the one in use) and unused copies are removed.

Press **Organize** to sort the project. Your choices are remembered and are the ones **Shift+Click** uses. Settings and custom folders are saved in `Documents\SYNC\NyaDeclutter.json`.

---

## 8.2 RenderHub

**RENDERHUB** names and sends **compositions** or **single layers** to the Render Queue, and can bring the result back into the project.

### Adding items

* **Comps:** adds the compositions selected in the Project panel.
* **Layers:** adds the layers selected in the timeline. Each one renders **alone** (the other layers are hidden), with its own duration.

The list supports search, moving items up and down, **Remove** (or **Delete**) and **Clear**.

### Names

* **Custom:** name every render. An empty name uses the composition or layer name.
* **Anime:** one **Base name**, numbered automatically in list order from the **Start number**, for example:

```text
Name - S01E1 (1)
Name - S01E1 (2)
Name - S01E1 (3)
```

### Output folder

* **Global:** one folder for every item set to GLOBAL.
* **Individual:** an own folder for the selected items.

### Format and size

| Format | What you get |
| --- | --- |
| **PNG sequence** | Image sequence at comp size |
| **Light MP4 (H.264)** | Small file, 1080p max |
| **Master (ProRes 422 HQ)** | High quality master at comp size |
| **Vertical 9:16 (H.264)** | Always 1080 × 1920 |
| **Default template** | After Effects' default output module (auto extension) |
| **Your After Effects templates** | Every output module template of your After Effects, your own ones included |

**Size:** Comp size, 1080p max, 720p max, 50 %, Square 1080 × 1080 or Vertical 1080 × 1920 (centered crop). Any size other than Comp size uses a temporary helper composition, removed when the render is done.

If your After Effects has no template for a format (for example H.264 or ProRes), RenderHub tells you instead of rendering the wrong format.

### Options

* **Clear queue first:** removes everything already in the Render Queue before sending.
* **Clear list after send:** empties the list after a send without problems.
* **Render now:** starts rendering right away. Otherwise the items are only added to the queue.
* **Import result into project:** imports the rendered file into a `RenderHub · renders` folder.
* **Add it to the timeline:** places the result in the composition:
  * **Composition render:** at the top of the composition, set to **Solo**, so it is the only thing you see.
  * **Layer render:** **Replace original** (the rendered layer takes the place and name of the original), or **Place above and turn off original**.

Import and timeline placement work with **Render now** and with the queue: when the items are only queued, RenderHub waits until After Effects renders them (keep NyaUIPanel open). Pending items are remembered.

If a name is already used in the composition, the new layer is numbered automatically (`Solid 2`, `Solid 3`…).

### Safety checks

Before sending, RenderHub checks for missing items, empty names, duplicate output names and missing folders (offering to create them). It also warns before overwriting existing files.

Settings are saved in `Documents\SYNC\NyaRenderHub.json`; items waiting for the queue in `NyaRenderHub_pending.json`.

---

## 8.3 Precomp

**PRECOMP** precomposes **each selected layer individually**. Each new composition is trimmed to the length of its layer, and the precomp layer keeps the original in/out timing.

The new composition keeps the **timecode** of the original: its Start Timecode is set to the layer's in point, so the time you see inside the precomp is the same as in the main composition. Every NyaUIPanel tool works correctly with these precomps (including [AudioGuide](#88-audioguide)).

Uses the **Move attributes** switch (see [8.13](#813-move-attributes)).

---

## 8.4 True Comp Duplicator

**COMP-2X** is a third-party composition duplication script integrated into NyaUIPanel.

The original script was created by **Brennan Chapman**.

NyaUIPanel does not claim authorship or ownership of the original True Comp Duplicator code. NyaUIPanel provides access to it from its interface and, since 3.2.2, includes fixes to the integrated copy so that every option in its window works:

* **Group Items Into Folder** moves the duplicates into the folder, keeping the folder structure of the originals.
* **Update Expressions** points `comp("…")` and `footage("…")` in the copies to the duplicates. It only edits the copies.
* **Exclude Items With** (Prefix, Suffix, Matching Regex) skips those items; they keep being used without being duplicated.
* **Duplicate Solids** creates new solids with the same color and size (nulls and adjustment layers are not duplicated).
* **Duplicate Footage** re-imports the same file (image sequences too) and copies its interpretation.
* **Collect Dependencies** moves the collected precomps and footage into the group folder.
* A duplicate whose name would not change gets " 2", " 3"… so expressions never point back to the original; footage keeps its file extension.
* Layer names are kept when their source is replaced, so expressions that name those layers keep working.

**True Comp Duplicator is not covered by the NyaUIPanel license.** It remains subject to its own license and terms.

https://aescripts.com/true-comp-duplicator/

---

## 8.5 Watch Tower

**WATCHTOWER** is a **folder mirror engine**: it keeps disk folders and your After Effects project in sync.

* Files that appear on disk are imported automatically.
* Files that disappear from disk are removed from the project, with safety checks.
* Items still in use whose source file is gone are labelled **red** and never removed.

### 8.5.1 How it works in 3.0

Watching is done by the **NyaWatchTower background service** (`com.nya.watchtower`), installed together with the panel:

* It starts with After Effects, has no window and does not depend on the workspace.
* It checks the folders **outside After Effects**.
* It only enters After Effects when a file actually appears or disappears. When nothing changes, it runs nothing inside AE.
* It never opens dialogs. If After Effects is busy or rendering, it waits and retries.

### 8.5.2 Interface

Click **WATCHTOWER** to open its screen inside the panel:

* **+ ADD FOLDER:** add a folder to watch
* **REPLACE:** replace the selected folder
* **Interval:** how often folders are checked (2–60 s)
* **OFF / ON:** turn auto-import on or off
* **Folder list:** missing folders show `[missing]`; double-click opens the folder
* **OPEN FOLDER:** open the selected folder in the file browser
* **IMPORT NOW:** sync immediately (this is also where large removals are confirmed)
* **REMOVE:** stop watching the selected folder (imported items stay in the project)
* **Status line:** a green dot means the service is watching

### 8.5.3 Mirror behavior

* **New files** are imported inside folder items tagged `NWT:<path>` that mirror the disk hierarchy.
* **Image sequences** (3 or more numbered files with the same prefix and extension) are imported as a single sequence.
* **Deleted files** are removed from the project only if the file is really gone and the item is not used in any composition.

### 8.5.4 Safety features

* **Stability check:** new files are imported only after they stop changing (at least 8 seconds old, or two checks with the same size), to avoid half-copied renders.
* **Batch limit:** at most 150 imports per sync; the rest continue on the next one.
* **In-use protection:** items used in compositions are labelled red, never removed.
* **Large removals on hold:** batches of 10+ items, or more than half of a folder, are not removed automatically. They show as *removals on hold* and are confirmed with **IMPORT NOW**.
* **Rendering protection:** nothing is imported while the Render Queue is rendering.

### 8.5.5 Status counters

```text
Watching | 1 missing | 12 waiting | 2 removals on hold | 5 in use (red) | 1 failed | last 14:32:10  +3 / -1
```

* **missing:** watched folders that cannot be accessed
* **waiting:** new files still being written
* **removals on hold:** large removals waiting for **IMPORT NOW**
* **in use (red):** items whose file is gone but are still used
* **failed:** imports that failed
* **last +N / -M:** time and result of the last change

### 8.5.6 Files

```text
Documents\SYNC\NyaWatchTower.json          folders, ON/OFF, interval
Documents\SYNC\NyaWatchTower.status.json   live status written by the service
Documents\SYNC\NyaWatchTower.log           errors from manual imports
```

Legacy `path1.json … path10.json` and `lastUsedPath.json` files from very old versions are migrated automatically and left in place.

---

## 8.6 MarkTools

**MARKTOOLS** (formerly Mark Cut) is a set of marker-driven tools, inside the panel.

### Common controls

* **Marker color:** react to all markers or only to markers of one label color.
* **COMP / LAYER** switch on each tool: use composition markers or each layer's own markers.
* **Refresh:** when a color filter is used, marker times are stored in the expression. If you move those markers, press **Refresh** to update them (selected layers, or all of them).

### Cut

**Cut at markers** splits layers at the markers by duplicating and trimming them. It uses the selected layers, or all unlocked layers if none is selected.

### Subtitles

**TXT to markers…**: select one text layer and pick a `.txt` file with **one line per marker**. Each line is placed in Source Text at its marker. The number of lines must match the number of markers.

### Bounce

**Position / Rotation / Scale**: repeats the property's keyframes (2 or more) at every marker, with an overshoot controlled by **Amp**, **Freq** and **Decay**.

### Pulse (opacity / effects)

**Apply pulse**: pulses the selected single-value properties (effect sliders, etc.), or Opacity if no property is selected. It goes from **Base** to **Peak** with **Attack / Hold / Release** in frames, with optional **Ease (smooth)**.

### Scroller (position loop)

**Scroller null**: creates a null at the center of the composition whose Position jumps (or eases with **Smooth**) through its keyframes at every marker, looping. Add 2 or more Position keyframes afterwards. **Frames** sets the smooth duration (0 = until the next marker).

You can create **several scrollers** in the same composition: each one gets its own name, so they never collide.

### Nya Proximity (scale)

**Apply proximity**: the selected layers grow in Scale when they get close to a scroller null (**Radius**, **Grow**). Pick the scroller in the list; with several scrollers, different layers can react to different scrollers.

### Toggle (slide layer + text)

**Apply toggle**: slides the selected layers between their Position keyframes at every marker (for example OFF and ON positions). The optional **Text** creates a text layer that cycles through a list of **Words**, for example `OFF, ON` or `LOW, MID, HIGH`.

Settings are remembered between sessions.

---

## 8.7 BeatMarks

**BEATMARKS** puts markers on the beat of a song: kick, snare and hi-hat, each with its own color.

### Load the audio

Select an audio layer in the timeline and press **Load**. BeatMarks reads the audio of the layer's range and draws its waveform. **Reload** reads the layer again (for example after trimming it).

* **Play / pause** (or **Space**) listens to the audio with a playhead on the waveform.
* **Zoom** and the mouse wheel move through the waveform to edit close hits.

### Detect

Each kind of hit has its own row:

| Click | Result |
| --- | --- |
| Click on the name (Kick / Snare / Hi-hat) | Turns that kind on or off |
| Click on the color square | Changes its marker color |

* **Threshold slider:** higher = only the strongest hits.
* **Min gap:** minimum time between two markers of the same kind.

Markers update while you move the sliders.

### Edit by hand

* **Click a marker:** remove it.
* **Click the waveform:** add a marker (**Alt+Click** always adds, even next to another marker).
* **Drag a marker:** move it.
* **Time bar:** jump to that time.

### Create

* **Put on:** **Layer** (the audio layer) or **Comp** (composition markers).
* **Name them (Kick / Snare / Hi-hat) and use their colors.**
* **Replace existing markers:** removes the markers already on the layer (or the comp) first.

Press **Create** to write the markers. The markers work with MarkTools and AudioGuide. Marker colors need After Effects 2020 or newer.

---

## 8.8 AudioGuide

**AUDIOGUIDE** puts the audio of the main composition **inside every precomp**, in sync, so you can hear the music and see its markers while animating inside a precomp.

### How to use it

1. Open the main composition and select its audio layer(s).
2. Press **Send audio to all precomps**.

AudioGuide goes through every precomp under the main composition, at any depth, and adds an **AudioGuide layer** to each one, placed so the audio plays exactly as it does in the main composition. It follows the position, trims, Time Stretch (including reversed layers), time remap and Start Timecode of every precomp layer.

AudioGuide layers are **guide layers**: you hear them while previewing, but they are never rendered and never show up in the main composition.

### Options

* **Bring the layer markers:** copies the markers of the audio layers (for example the ones made with **BEATMARKS**).
* **Bring the comp markers:** copies the markers of the main composition.
* **Place at the bottom of the layers**
* **Also inside locked precomp layers**
* **Skip comps with:** precomps whose name contains this word are skipped, with everything inside them.
* **Label color** of the AudioGuide layers.

### Precomp list

The list shows every precomp that received audio and where it starts in the main composition (`0 = main m:ss.ss`). An **orange** warning means the precomp is used several times at different times (it is synced to the selected or first instance) or has a complex time remap: check its timing.

### Buttons

* **Refresh:** recalculates every AudioGuide after moving, trimming or stretching precomps.
* **Remove all:** removes every AudioGuide layer from the project.
* **Go to main:** inside a precomp, opens the composition its AudioGuide comes from.

---

## 8.9 Expression Manager

**X-PRESER** extracts, stores, navigates, edits, loads and applies expressions.

* **Extract Expression:** reads every expression of the selected layer, remembering composition, layer and property path.
* **◀ / ▶:** browse the extracted or loaded expressions (`1/5`). Edits in the text box are kept while browsing.
* **▶ (toggle):** enable/disable the expressions of the selected layers.
* **❌:** removes all expressions from the selected layers.
* **Apply Expression:** writes the expression back to its original property. If that is not possible, it applies it to the currently selected properties.
* **▼:** load an expression file from `Documents\Expressions`, with search and **favorites (★)**.
* **Upload File (.txt):** load a text file from anywhere.
* **Save:** save the current text to `Documents\Expressions`.
* **Expressions Folder:** open the folder.

Favorites are stored in `Documents\SYNC\NyaXPreserFavorites.json`.

---

## 8.10 Reduce 2X

**REDUCE-2X** creates a reduced copy of the project for the selected composition(s):

1. Saves the current project.
2. Creates a folder named `<ProjectName>_<CompName>` next to it.
3. Runs After Effects' **Reduce Project** and saves the result there.
4. Opens that folder and asks whether to open the reduced project or return to the original.

Save your work before using it, since it changes the open project.

---

## 8.11 Hide Layer

**HIDELAYER** manages layers by **label color**, inside the panel.

* **Color:** pick a label color, or **From selection** to use the label color of the first selected layer.
* **Hide layers (same color):** hides every layer with this label color.
* **Hide layers (not this color):** hides every layer that does **not** have this label color.
* **Show all:** turns every layer back on and removes Shy.

Options:

* **Hide visibility:** turns the video switch (eye) off on the matching layers.
* **Enable shy:** marks the matching layers as Shy and turns on the composition's Shy switch, so they disappear from the timeline.

Settings are saved in `Documents\SYNC\NyaHCLSettings.json`.

---

## 8.12 Comp Manager

**COMP-MGR** opens the Comp Manager inside the panel. It works on the open composition, or on the compositions selected in the Project panel.

### Composition

**Resolution**, **Duration** and **Frame rate**, each with its own **Apply** button. **Include nested compositions** controls recursion into precomps.

**Change Resolution:** type width and height (the link button keeps the aspect ratio). The content is **scaled to fit**:

* Position, Scale and Anchor Point are mapped, including keyframes and spatial tangents.
* Parenting is respected, so nothing is scaled twice.
* Cameras and lights keep their framing (zoom, focus distance, aperture, falloff, radius).
* Precomps that are also used outside this hierarchy are left untouched.
* Locked layers are processed but never unlocked.
* Everything is validated first (After Effects limit: 30000 px).

**Change Duration:** accepts `10`, `10.5`, `0:10`, `1:30:00`, `1:30,5` or `240f` (frames).

* Layers that reached the old end are extended to the new end. Layers with their own timing are left alone.
* Footage is clamped to its source length.
* The work area is adjusted.
* Locked layers are skipped.

**Change FPS:** pick a frame rate or **Other…** (for example `12`, `15`, `23.976`).

* The animation keeps its timing in seconds and keyframes snap to the new frame grid.
* Easing, continuity, auto-bezier and spatial tangents are preserved.
* Expressions using `time` or `frame` are counted so you can review them.
* Locked layers are skipped.

### NyaParallax

Builds a parallax with the layers selected in the timeline (top of the list = top of the timeline). **No camera is needed**: if there is none, **Apply parallax** creates `NyaParallax Camera` and a centered `Camera Controller` null.

* **Depth map:** every layer is a lane with its Z depth. Drag the knob or type the value. **Z 0** is the plane where layers keep their size and place; negative values are closer to the camera.
* **Spread:** places the layers between two depths (**from** / **to**), with **Even spacing** or **Gaps grow**.
* **Preview:** shows how the layers move when the Camera Controller moves. Use the **Test move** slider or **Play** to see it.
* **Keep the look (auto scale):** on, position and scale are compensated so every layer looks the same through the camera until you move the Camera Controller. Off, layers only move in Z (they get smaller or bigger).
* **Auto scale 3D on/off:** turns the auto-scale expression on or off on the selected 3D layers.

Press **Apply parallax** to place every layer at its Z, then animate the **Camera Controller**. If the camera was moved before, depths are measured from its current distance.

Settings are remembered between sessions.

---

## 8.13 Move Attributes

The **Move attributes** switch (ON / OFF) controls whether **PRECOMP** moves the layer's attributes into the new composition. Its state is remembered between sessions.

---

# 9. Motion Tools

The NyaUI tab includes a set of animation tools. Unlike the buttons in section 8, each one is a **dockable tool**: a full-width block with its own controls that lives in your layout like any other item. By default they sit in a section called **Motion**.

* Move, hide or regroup them in **✎ Edit layout**. While editing, their controls are frozen so you can drag them safely.
* Hidden tools are listed under **Tools** when you click **+ Button**.
* Every action is a single undo step (**Ctrl+Z**).
* Modifier keys change what a button does. Hover any button to see its tooltip with the Alt / Shift variants.
* Slider values, offsets and the chosen loop type are remembered between sessions.

| Tool | What it does |
| --- | --- |
| [Easing](#91-easing) | Influence sliders and Linear / Hold / Bezier |
| [Keyframe FX](#92-keyframe-fx) | Elastic, Bounce, Clone and Mirror |
| [Anchor & Null](#93-anchor--null) | Anchor point grid and null helpers |
| [Sequence](#94-sequence) | Stagger and align keyframes or layers |
| [Loop](#95-loop) | Add or remove `loopOut()` |
| [Shapes](#96-shapes) | Extract, merge, convert vectors and clean up |
| [Layer Order](#97-layer-order) | Top, bottom or shuffle |
| [FX & Reset](#98-fx--reset) | Effects on/off, delete effects, reset transform |

---

## 9.1 Easing

Works on the **selected keyframes**.

* **Out:** outgoing influence with speed 0.
* **In:** incoming influence with speed 0.
* **Ease:** Easy Ease, the same influence in and out.

The value is applied when you release the slider, or when you type a number and press Enter. **0** makes the keyframe linear.

**Linear / Hold / Bezier** change the interpolation of the selected keyframes.

| Click | Result |
| --- | --- |
| Click | In and out |
| Alt+Click | In only |
| Shift+Click | Out only |

---

## 9.2 Keyframe FX

**Elastic** and **Bounce** add a damped overshoot after each keyframe of the selected properties (2 or more keyframes needed). The amount is controlled with sliders you can adjust in **Effect Controls**.

| Click | Where the sliders go |
| --- | --- |
| Click | One set of controls per layer |
| Shift+Click | One set of controls per property |
| Alt+Click | On a separate control layer |

**Clear FX** removes the Elastic / Bounce expressions from the selected properties. The slider controls are kept, so you can delete them yourself or reuse them.

**Clone** copies the selected keyframes to the playhead.

* **Alt+Click:** also selects the new keyframes.
* **Shift+Click:** pastes them reversed.

**Mirror** adds the selected keyframes reversed right after the last one, so **A → B** becomes **A → B → A**. Timing and eases are mirrored too, and the playhead does not need to move.

* **Alt+Click:** also selects the new keyframes.

---

## 9.3 Anchor & Null

The **3 × 3 grid** moves the anchor point to a corner, an edge or the center of the layer's bounds. The layer stays in place on screen.

| Click | Result |
| --- | --- |
| Click | Selected layers |
| Alt+Click | Selected shape groups |
| Shift+Click | Creates a parent null at that point |

Null helpers. Every null is created with its anchor point centered:

* **Parent:** one null at the center of what you see of the selected layers, set as their parent. **The layers do not move.** If they already share a parent, the null goes in between. **Alt+Click** places the null at the top of the stack.
* **Per layer:** one null at the position of each selected layer (not parented). **Shift+Click** parents each layer to its own null (if a layer already had a parent, its null goes in between).
* **Center:** one null at the center of the composition.

---

## 9.4 Sequence

Staggers or aligns **keyframes** (when keyframes on 2 or more properties are selected) or **layers** (otherwise).

* **Offset (f):** frames between one element and the next. Negative values go backwards.
* **Step:** how many elements start together. With **Alt+Click** on Sequence, Step is the length of a repeating cycle instead.
* **Order button:** click to switch between **Top**, **Bottom** and **Random**.

**Sequence** applies the stagger. **Arrange** aligns the selection to the playhead and keeps its spacing.

| Arrange | Result |
| --- | --- |
| Click | Selection to the playhead |
| Alt+Click | Layers to the start of the comp |
| Shift+Click | Layers to the start of the first layer in the chosen order |

---

## 9.5 Loop

1. Pick the loop type: **Cycle**, **Ping-pong**, **Offset** or **Continue**.
2. Select one or more animated properties (2 or more keyframes).
3. Click **Apply loop**.

The panel writes `loopOut("type")` on each property. Properties that already have another expression are skipped, so your own expressions are never overwritten. Applying again with a different type replaces the previous loop.

**Remove** deletes only the loops added by NyaUIPanel.

---

## 9.6 Shapes

* **Extract:** splits the groups of a shape layer into separate layers. With no group selected, every group becomes a layer and the original is removed. With groups selected, only those are extracted. **Alt+Click** keeps the original.
* **Merge:** combines several shape layers into one. Each layer becomes a group that keeps its transform. **Alt+Click** keeps the originals, hidden.
* **Vector → Shape:** converts `.ai`, `.eps`, `.pdf` and `.svg` layers to shape layers and hides the original. **Shift+Click** also removes artboards. **Alt+Click** removes artboards and deletes the original.
* **Clean Up:** removes the artboard rectangles Illustrator leaves behind. **Alt+Click** removes empty groups, and layers left empty.

---

## 9.7 Layer Order

* **Top:** moves the selected layers to the top of the stack.
* **Bottom:** moves them to the bottom.
* **Random:** shuffles the selected layers among the positions they already use.

---

## 9.8 FX & Reset

Cleans up effects and transform properties on the **selected layers**.

### Effects

* **FX On/Off:** switches the **fx** switch of the selected layers. If any of them has effects on, all are turned off; if all are off, they are turned back on. The effects themselves are not changed.
* **Delete FX:** deletes every effect of the selected layers.
  * **Alt+Click:** deletes only the effects that are disabled (their **fx** eye is off).

Layers without effects are ignored.

### Reset

Each button sets a property back to the value After Effects gives a new layer:

| Button | Default value |
| --- | --- |
| **Position** | Center of the composition. Z = 0 on 3D layers. Works with **Separate Dimensions**. |
| **Scale** | 100 % (X, Y and Z) |
| **Rotation** | 0°. On 3D layers also X and Y Rotation, and Orientation 0, 0, 0 |
| **Anchor** | Center of the source for footage, precomps, solids and nulls. 0, 0 for text and shape layers |
| **Opacity** | 100 % |
| **Reset all** | All of the above |

| Click | Result |
| --- | --- |
| Click | Sets the default and **removes the keyframes and the expression** of that property |
| Alt+Click | **Keeps the animation**: adds the default as a keyframe at the playhead (properties without keyframes just get the value) |

Notes:

* Locked layers are skipped and counted in the status bar.
* Cameras and lights are skipped.
* Resetting the anchor point does not compensate the position, exactly like typing the value in the Timeline. Use [Anchor & Null](#93-anchor--null) to move the anchor without moving the layer.

---

# 10. NyaPresets

A personal library for `.ffx` presets.

* **Search:** filters by name and description while typing.
* **Category filter** and **+** to create categories (default: VFX, Color, Audio, Text, Motion, Other).
* **Apply / double-click:** applies the preset to the selected layer(s).
* **Multi-select:** Ctrl/Shift-click.
* **★:** mark or unmark favorites. The **☆** button above the list shows favorites only.
* **📌:** pin the selected preset(s) as buttons in NyaUI.
* **Add:** pick one or more `.ffx` files, then choose a category and an optional description.
* **Edit:** name, category and description.
* **Delete:** removes entries from the library (the `.ffx` files are not deleted).
* **↻:** reload the library from disk.
* **⋯ menu:** export library (backup), import library (adds to the current one), open library folder, delete all.

Presets whose file no longer exists are shown in red.

---

# 11. NyaScripts

A personal launcher for `.jsx`, `.jsxbin` and `.js` scripts.

* **Add Script:** pick one or more files. The alias is the filename without extension, and duplicate paths are ignored.
* **Run / double-click / Enter:** runs the script.
* **Search**, **categories** (with **+**), **★ favorites** and the **☆** favorites filter.
* **📌:** pin the selected script as a button in NyaUI.
* **Edit:** change the alias and category (the file itself is not renamed).
* **Delete:** removes the entry (the file is not deleted).
* **⋯ menu:**
  * **Try to open as dockable panel:** runs scripts through their After Effects menu command (`app.findMenuCommandId` / `app.executeCommand`) when available.
  * **Export list (.qsl)** / **Import list (replace)**
  * **Open data folder**
  * **Delete ALL scripts**

Scripts run with `$.evalFile`; interfaces they return are kept alive so their windows do not close.

---

# 12. NyaExtensions

A tab that lists every After Effects extension installed on the computer and opens it with one click. It is useful when `Window > Extensions` gets long.

* **Search:** filters by name while typing. **Enter** opens the first result.
* **Open / double-click:** opens the selected extension as a panel.
* **★:** mark or unmark favorites. The **☆** button above the list shows favorites only.
* **📌:** pin the selected extension as a button in NyaUI, so you can open it from your layout.
* **↻:** scan again (after installing or removing an extension).

The list includes extensions installed for the current user and for all users. Background services and NyaUIPanel's own components are hidden.

---

# 13. Settings and Themes

Open **⚙ Settings**:

* **Appearance:** After Effects (default), Black or Classic grey.
* **Updates:** automatic check, automatic install, and **Check now**.
* **NyaUI layout:** Export, Import, Reset.
* **Data:** open the SYNC folder, and **Reload host** (reloads the After Effects side of the panel without restarting).

---

# 14. Automatic Updates

NyaUIPanel checks for new versions in the background (every few hours while open).

When a new version is found, it:

1. Downloads the package without freezing After Effects.
2. Verifies its **SHA-256** fingerprint. If it does not match, nothing is installed.
3. Backs up the current version to `Documents\SYNC\NyaUIPanel_backup\<version>`.
4. Installs the panel and the Watch Tower service.
5. Shows a notice. The update applies after restarting After Effects.

You can disable automatic checking or installing in **⚙ Settings → Updates**. If an automatic install is not possible, the notice offers **Download manually**.

Users of 2.x versions get an update notice that opens the Releases page. Install 3.0 manually once (see [4.1](#41-upgrading-from-2x-important)); after that, updates are automatic.

---

# 15. Stability

NyaUIPanel fixes the root cause of panels freezing, buttons disappearing on hover, empty panels after switching workspaces, and the *"Cannot run a script while a modal dialog is waiting for response"* error.

* **Own engine:** each panel runs in its own scripting engine, so a failure elsewhere cannot take it down.
* **No timers inside After Effects:** Watch Tower now runs as an external service and only touches After Effects when something changes.
* **No surprise dialogs:** background processes never open dialogs.
* **Non-blocking updates:** the update check never freezes After Effects at startup.

---

# 16. Persistent User Data

```text
Documents\SYNC\
    NyaUIPanel_layout.json        NyaUI buttons and sections
    NyaUIPanel_settings.json      theme, updates, last tab, Move attributes,
                                  Motion tool values, extension favorites,
                                  Comp Manager, MarkTools, BeatMarks and AudioGuide settings
    NyaUIPanel_update.json        update check cache
    NyaUIPanel_backup\            previous versions kept by the updater
    NyaWatchTower.json            Watch Tower folders and state
    NyaWatchTower.status.json     Watch Tower service status
    NyaWatchTower.log             Watch Tower errors
    NyaRenderHub.json             RenderHub settings
    NyaRenderHub_pending.json     RenderHub items waiting for the Render Queue
    NyaDeclutter.json             Declutter settings and custom folders
    NyaXPreserFavorites.json      X-PRESER favorites
    NyaHCLSettings.json           Hide Layer settings

Documents\Expressions\            saved expressions

Documents\NyaPresets\
    library.json
    categories.json

Documents\NyaScripts\
    AfterEffectsScripts.txt
    AfterEffectsScripts_backup.txt
    NyaScriptsSettings.txt
    NyaScriptsCategories.txt
```

Libraries from older versions stored in `AppData\Roaming\NyaPresets` and `AppData\Roaming\NyaScripts` are migrated automatically on first launch.

---

# 17. Backup and Migration

Before reinstalling After Effects or moving to another computer, back up:

```text
Documents\SYNC
Documents\Expressions
Documents\NyaPresets
Documents\NyaScripts
```

Copy them to the same place on the new computer, install NyaUIPanel, and everything is restored, including your NyaUI layout.

You can also use the built-in **Export / Import** functions for presets, scripts and the NyaUI layout.

---

# 18. Troubleshooting

## NyaUIPanel does not appear in Window → Extensions

* Run `INSTALAR_Windows.bat` again with After Effects closed.
* Check that `%APPDATA%\Adobe\CEP\extensions\com.nya.uipanel\CSXS\manifest.xml` exists.
* Restart After Effects completely.

## The status bar shows "Host: ERR…"

The After Effects side of the panel could not load. Try **⚙ Settings → Reload host**. If it persists, reinstall and report the message.

## Buttons do nothing / "After Effects is busy"

A dialog is open in After Effects, or a long operation is running. Close it and try again. Also check that the tool has what it needs (active composition, selected layers, selected project items, markers or a camera).

## Watch Tower says "background service not detected"

* Make sure `com.nya.watchtower` exists in `%APPDATA%\Adobe\CEP\extensions`.
* Restart After Effects.
* Meanwhile, **IMPORT NOW** still syncs manually.

## Watch Tower is not importing new files

* Check that it is **ON** and that the folder is not `[missing]`.
* **waiting** is normal while files are still being written.
* If it shows **failed**, see `Documents\SYNC\NyaWatchTower.log`.

## "Update failed: downloaded file does not match the published SHA-256"

The package on the server is not the one that was published with that fingerprint. Nothing was installed. Use **Download manually** or wait for a corrected release.

## The modal dialog error still appears

Make sure the old `NyaUIPanel V2.x` file was removed from `ScriptUI Panels` (see [4.1](#41-upgrading-from-2x-important)). Another installed script using timers could also cause it.

## A preset or script cannot be used

Entries in red point to files that no longer exist. Use **Edit** / **Delete**, or add the file again from its new location.

## AudioGuide is out of sync

Press **Refresh** in AudioGuide after moving, trimming or stretching precomps. Precomps marked in **orange** are used several times at different times or have a complex time remap: they are synced to one instance only.

## BeatMarks markers have no color

Marker colors need After Effects 2020 or newer. On older versions the markers are created without color.

## Developer console

With After Effects open, open in Chrome:

```text
http://localhost:8098   NyaUIPanel
http://localhost:8099   Watch Tower service
```

These consoles only work if the `.debug` files are present (development builds).

---

# 19. Quick Reference

| Section | Tool | Main Purpose |
| --- | --- | --- |
| NyaUI | DECLUTTER | Organize the project into folders, custom rules, remove unused duplicates (Shift+Click: instant) |
| NyaUI | RENDERHUB | Render comps or single layers, presets and templates, import back to the timeline |
| NyaUI | PRECOMP | Precompose each selected layer trimmed to its length |
| NyaUI | COMP-2X | True Comp Duplicator (third party) |
| NyaUI | WATCHTOWER | Mirror disk folders into the project automatically |
| NyaUI | MARKTOOLS | Cut, subtitles, bounce, pulse, scrollers, proximity and toggle driven by markers |
| NyaUI | BEATMARKS | Markers on kick, snare and hi-hat from an audio layer |
| NyaUI | AUDIOGUIDE | Main audio inside every precomp, in sync |
| NyaUI | X-PRESER | Extract, save, load and apply expressions |
| NyaUI | REDUCE-2X | Create a reduced project copy |
| NyaUI | HIDELAYER | Hide / Shy layers by label color |
| NyaUI | COMP-MGR | Resolution, duration, FPS, NyaParallax, Auto Scale 3D |
| NyaUI | Move attributes | Precomp option |
| NyaUI | Edit layout | Rearrange, hide, rename, recolor, sections, sizes, pins |
| Motion | Easing | Influence sliders, Linear / Hold / Bezier |
| Motion | Keyframe FX | Elastic, Bounce, Clone, Mirror, Clear FX |
| Motion | Anchor & Null | Anchor grid, parent / per-layer / center nulls |
| Motion | Sequence | Stagger or align keyframes and layers |
| Motion | Loop | Add or remove `loopOut()` |
| Motion | Shapes | Extract, Merge, Vector → Shape, Clean Up |
| Motion | Layer Order | Top, Bottom, Random |
| Motion | FX & Reset | FX on/off, delete effects, reset transform properties |
| NyaPresets | Library | Search, categories, favorites, pin, apply, import/export |
| NyaScripts | Launcher | Search, categories, favorites, pin, run, import/export |
| NyaExtensions | Launcher | Search, favorites, pin, open installed extensions |
| Settings | ⚙ | Themes, updates, layout backup, reload host |

---

# 20. Safety and Usage Notes

NyaUIPanel automates operations that can affect compositions, layers, project files, expressions and the Render Queue.

* Save important projects before large automated operations.
* Check your selection before running tools that work on selected items.
* RenderHub can clear the Render Queue (**Clear queue first**), and **Replace original** removes the original layer.
* Watch Tower, when ON, imports and removes items to mirror the disk; large removals always wait for your confirmation.
* Comp Manager's Change Resolution scales layer content, not just the composition.
* AudioGuide adds a layer to every precomp; **Remove all** takes them out again.
* Keep backups of your personal libraries.
* Do not modify or redistribute NyaUIPanel except as permitted by the included license.
* Third-party components remain subject to their own licenses and terms.

---

# 21. Video Tutorial

https://youtu.be/6tYuLW5nhQA

The tutorial introduces NyaUIPanel and its workflow (recorded with a previous version; the tools work the same way).

---

# 22. License

NyaUIPanel is proprietary software created by **GX2NNR**.

The included license applies to the original components created by GX2NNR. Third-party software and resources are not covered by the NyaUIPanel license and remain subject to their respective licenses and terms.

For complete licensing information, see the included `LICENSE` file.

---

# 23. Credits

## NyaUIPanel

Created by **GX2NNR** · Discord: **gx2nnr**

Compatible with **Adobe After Effects 2020+**

## Third-Party Component

**True Comp Duplicator** by **Brennan Chapman**

True Comp Duplicator is a third-party After Effects script and is not owned by GX2NNR. It remains subject to its own licensing terms.

https://aescripts.com/true-comp-duplicator/

---

## Final Notes

NyaUIPanel is designed as a centralized workflow environment for Adobe After Effects:

```text
NyaUI         production and workflow tools, arranged your way
NyaPresets    preset organization
NyaScripts    script organization and execution
NyaExtensions quick access to every installed extension
```

Keeping these functions together lets your most used tools stay one click away, without navigating through menus or separate folders.
