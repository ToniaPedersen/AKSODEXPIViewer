# DEXPI 1.4 / DISC Profile Viewer — User Guide

A browser-based viewer and validation tool for legacy **DEXPI 1.4 / Proteus 4.1.1** XML files, rendered and checked using **DEXPI 2.x profile** symbols, classes and attributes by way of a loaded `DiscProfile.xml`.

Developed by **Tonia Pedersen**. Version **2.12**. See `ChangeLog_2.11_to_2.12.md` for what changed since 2.11.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Getting Started](#2-getting-started)
3. [Interface Overview](#3-interface-overview)
4. [Left Panel](#4-left-panel)
5. [Centre Panel — P&ID Drawing](#5-centre-panel--pid-drawing)
6. [Right Panel — Object Details](#6-right-panel--object-details)
7. [How Validation Works](#7-how-validation-works)
8. [Validation Code Reference](#8-validation-code-reference)
9. [CSV and Excel Export](#9-csv-and-excel-export)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Introduction

The viewer reads a Proteus 4.1.1 / DEXPI 1.4 XML file and provides three things at once:

- **Graphical rendering** — the P&ID is drawn directly from the XML: symbols, piping and signal lines, labels, heat-trace overlays and connectors, using the symbol geometry of the loaded profile where one is supplied.
- **Object model exploration** — a containment tree of every object (the conceptual model), with its properties, references, connectivity, symbol placement and raw `ComponentClass`, and a second tree of the drawing structure (the graphical model) linked to the drawing element by element.
- **Validation** — two engines behind one issue list: the **ProteusPIDSchema 4.1.1 disc.xsd** schema check, and a model/profile check of classes, attributes, enumerations, cardinality, symbol usage and geometry against the **DEXPI 1.4 information model** (taken from the official DEXPI P&ID Specification 1.4 XMI) and the loaded **DiscProfile.xml**.

Everything runs in the browser — no server, and no file of yours leaves the machine. The single request the app makes to the network is for the default `DiscProfile.xml` it loads at startup (see [2.2](#22-loading-files)); the XML files you open, and the folders you validate, are read locally and are never sent anywhere.

A `DiscProfile.xml` is loaded **automatically** at startup, from the [DISCDEXPI_2026Pack](https://github.com/ToniaPedersen/DISCDEXPI_2026Pack) repository, so the profile-dependent checks are live from the first file opened. It stays optional: unload it, or start with no way to reach it, and the file is still drawn and the schema and model checks still run in full — only the profile-dependent codes step aside and report *not-evaluated* rather than passing silently.

---

## 2. Getting Started

### 2.1 Running the application

```bash
npm install
npm run dev
```

`npm run build` produces a static bundle in `dist/` that can be hosted anywhere.

This guide is generated: edit `public/UserGuide.md`, then run `python scripts/build-guide.py` (needs `pip install markdown`) to rebuild `public/UserGuide.html`.

### 2.2 Loading files

In the left panel:

1. **Load Proteus XML** — the drawing renders immediately and the Topology tree populates. Required. The file dialog accepts `.xml` and `.png`: Ctrl+click the `.xml` and its same-named `.png` to load that image as the background (see 5.7). Pick only the `.xml` and the `.png` is taken from the last folder given to **Validate…**, when it is there.
2. **Load DiscProfile.xml** — optional, and usually unnecessary, because one is already loaded (see below). Picking a file here replaces the default, which is what you want when checking against a profile revision of your own. A profile resolves symbols, classes and attribute usage and switches on every profile-dependent check; the Proteus file is re-parsed automatically when a profile is added or removed.

Both buttons show a ✓ and turn blue once loaded, and the file names are listed underneath. The small **x** next to the profile name unloads the profile and returns to plain DEXPI viewing.

**The default profile.** At startup the app fetches `Profile/xml/DiscProfile.xml` from the [DISCDEXPI_2026Pack](https://github.com/ToniaPedersen/DISCDEXPI_2026Pack) repository and loads it, listed as `DiscProfile.xml (DISCDEXPI_2026Pack)`. A profile loaded by hand replaces it.

### 2.3 Running validation

Both engines run **automatically** when a file is opened, so the Validation tab is filled in by the time the drawing is on screen; its label carries the total issue count. Re-parsing after a profile is loaded or unloaded re-runs the model/profile engine against that profile — the schema engine depends on the file text alone and re-runs only when the file changes.

**Run Validation** (the blue, full-width button) re-runs both engines on the file already loaded. It is there for a deliberate re-check; nothing has to be clicked to get results.

Once validation has run, a row of badges under the button shows the counts: grey **All**, red **Errors**, amber **Warn** and blue **Info**. Clicking a badge opens the Validation tab filtered to that type (**All** shows every issue); the badge of the active filter is outlined.

To check a whole folder rather than one file, use **Validate…** on the Folder tab (see [4.3](#43-folder-tab--validating-a-whole-folder)).

---

## 3. Interface Overview

| Area | Contents |
|---|---|
| **Left panel** | File loading, Run Validation, and the Topology / Validation / Folder tabs, plus the Compare tab once a BG image is loaded (see 5.9). |
| **Centre panel** | The rendered P&ID drawing and its toolbar. |
| **Right panel** | Object / Connections / Issues for the current selection, plus Compare after an image compare has run (see 6.4). |

The side panels collapse with the `<` / `>` button in their header, giving the drawing the full width.

---

## 4. Left Panel

### 4.1 Topology tab

Two buttons at the top of the tab choose the tree:

| Button | Tree |
|---|---|
| **Conceptual model** (default) | The full object model, organised by containment (e.g. `PlantModel` → `PipingNetworkSystem` → `PipingNetworkSegment`). |
| **Graphical model** | The drawing structure of the file: every element that draws something, nested as in the XML (see below). |

- **Search** — filters the shown tree live on tag, type, object ID or persistent identifier; in the graphical model also on ComponentName and the ID of the item a node stands for.
- **Expand all / Collapse all** — the shown tree in one click; each tree keeps its own expanded nodes. The count on the right is for the shown tree (`… objects` or `… graphical objects`).

**Conceptual model:** clicking a node selects it: the matching graphics are highlighted in the drawing and the right panel fills with its details.

#### Graphical model

A Proteus 4.1.1 file has no separate diagram part, as a DEXPI 2.0 file has: every item carries its own graphics. The graphical model is therefore the file's XML nesting from `<PlantModel>`, kept only where something is drawn:

- symbol placements — any element with a `ComponentName` and a `<Position>`;
- `<Label>`s, with their `<Text>`s and leader `<PolyLine>`s;
- `<CenterLine>`s;
- and every element that contains one of these (e.g. a `PipingNetworkSystem` → `PipingNetworkSegment` → `CenterLine`).

`<ShapeCatalogue>` definitions are not included. A node shows the item's tag/label (as in the conceptual tree) with its ComponentName when that differs, a Text its string in quotes, a leader PolyLine "Leader line", and the type badge on the right is the XML element name (`Equipment`, `Label`, `CenterLine`, …). Hover a node to see its element name, ComponentName, ID and the item it stands for.

The graphical tree and the drawing are linked both ways:

- **Tree → drawing:** clicking a node highlights exactly the graphics drawn from that element and the elements under it. A `<Text>` highlights only that text; an `Equipment` highlights its symbol, its labels and everything nested in it. The right panel shows the item the node stands for, or the item of its nearest enclosing element. Nodes that stand for no item (`PlantModel`, `Drawing`) are grey.
- **Drawing → tree:** clicking a symbol, line or label in the drawing selects its item and the graphical node it was drawn from; the tree expands down to that node and scrolls it into view.
- Any other selection (validation list, right panel, conceptual tree) clears the graphical node selection, and the drawing goes back to highlighting the selected item.

### 4.2 Validation tab

Both engines' results merged into one list, populated as soon as a file is opened. A button row above the list holds **Expand all** / **Collapse all** (when there is more than one code group) and **CSV** ([section 9](#9-csv-and-excel-export)).

- The type filter is set with the badges under **Run Validation** ([2.3](#23-running-validation)).
- Issues are **grouped by code**. The group header carries the type badge, the code, the code's title and the number of issues in it; click it to fold the group, or use **Expand all / Collapse all**.
- Each row shows the type badge, the code, the source line where one is known, the code's title, the specific message, and the object ID. A row marked ⊕ can be clicked to select that object — the drawing highlights it and the right panel switches to its Issues tab. An object with no graphics is marked **⚠ no symbol** and is not clickable.
- **Suggest…**, at the right of each row, builds a question about the finding to paste into Copilot ([4.5](#45-suggest-help-on-a-finding)).

Two notices can appear above the list:

- **XSD schema validation unavailable** — the schema check could not run against this file (the reason is shown). Model and profile checks are unaffected.
- **non-DEXPI attribute groups excluded** — how many vendor `GenericAttributes` Sets were left out of the XSD check. Only `Set="DexpiAttributes"` and `Set="DexpiCustomAttributes"` are schema-checked.

### 4.3 Folder tab — validating a whole folder

**Validate…**, at the top of the Folder tab, checks every `.xml` file in a folder — and its subfolders — against the same two engines.

> **Nothing is uploaded.** The files are read and validated inside your browser, on your own machine, and are never sent to a server. The browser asks permission first, worded as *"view and copy files"*, *"let this site view files"* or *"upload N files to this site"* depending on the browser and version. Every one of those is the browser asking whether the page may **read** those files into itself — read access is the only folder permission validation requests, and there is no weaker one. Nothing is sent anywhere, which you can confirm in DevTools → Network: no requests are made while a folder is validated.

The currently loaded `DiscProfile.xml` is used for every file in the run — by default the one fetched at startup (2.2), so there is normally nothing to load first. If no profile is loaded, the app asks for confirmation before starting and names what will be skipped — the run then covers the schema and the DEXPI 1.4 model only, and the header says "no profile". A progress line reports each file as it goes, with **Stop** to end the run early and keep what has been done so far.

**Save PNG…**, next to it, renders every `.xml` in a folder and its subfolders and saves each drawing as a `.png` with the same name, next to its source file. The browser asks for permission to write to the folder. Browsers without folder write access download each PNG instead. The PNG uses the same rendering as the drawing toolbar's **PNG** button, fitted to the whole drawing, and honours the drawing toolbar's current **Profile labels**, **Mixed labels**, **Line Boost** and **Include symbol outlines** settings. Line weights are scaled so they match what you see on screen. A BG image is not included. The file you had open is restored afterwards.

**Export Element…** reads every `.xml` in a folder and its subfolders and downloads `<folder>-elements.xlsx` with three sheets:

- **Classes** — File, Class, SuperType, Class RDL, Count, IsValid. Class RDL is the class's `rdl_uri`. A `Custom<X>` with a `TypeURIAssignmentClass` is listed under the DiscProfile.xml class it maps to; other elements under their `ComponentClass`.
- **Attributes** — File, Class, SuperType, Attribute, Attribute RDL, Count, IsValid, for every attribute in the `DexpiAttributes` and `DexpiCustomAttributes` sets. Attribute RDL is the attribute's `AttributeURI`.
- **Symbols** — File, Symbol, Class, SuperType, Reference Type, Count, IsValid, for every placed object (**Symbol**) and `<Label>` (**Label**) with a `ComponentName`. Symbol is the `SymbolRegistrationNumber` the `ComponentName` carries, or the `ComponentName` itself when it has none.

IsValid follows the validation rules: classes and attributes are matched to the DEXPI 1.4 model and the loaded DiscProfile.xml by `rdl_uri` (`ComponentClassURI` / `TypeURIAssignmentClass` for a class, `AttributeURI` for an attribute); symbols by `SymbolRegistrationNumber` and the profile's symbol usage. For a file that doesn't claim DISC, or with no profile loaded, a symbol's IsValid is **N/A**.

Results arrive as one list grouped by file:

- The header shows the folder name, the total issue count, how many files were checked, and which profile was used.
- **All / Error / Warning / Info** chips filter across every file at once; a file with nothing left after filtering drops out of the list.
- Each file's header shows its finding count, or a green **clean** / red **failed** badge. Click it to fold the file; **Expand all / Collapse all** work on the whole run.
- **Open** on any file loads it into the viewer, with its same-named `.png` as the background, so a finding can be traced on the drawing.
- **Suggest…** on any finding builds a question about it to paste into Copilot ([4.5](#45-suggest-help-on-a-finding)).
- **Explorer** opens the drill-down view over the whole run — Layer → Category → Code, and from a code into the documents and lines behind it ([4.4](#44-error-explorer)).
- **CSV** and **Excel** download the whole run as one file — the only file the browser writes, and it goes to your Downloads folder, not back into the folder you picked. Both use the column layout in [section 9](#9-csv-and-excel-export).

A file that cannot be parsed appears with its error instead of findings, rather than dropping out of the run.

The folder permission also covers the folder's `.png` files. They are remembered as soon as access is granted, even if the run is cancelled, so any file later opened from that folder — from the Folder tab, the explorer, or **Load Proteus XML** — gets its same-named `.png` as the background (5.7).

### 4.4 Error explorer

**Explorer**, in the Folder tab's button row, opens a drill-down over the findings of the whole folder run in a panel a little over half the width of the window. **Esc**, **Close** or a click outside it returns to the viewer; the run, the filters and the viewer's state are untouched.

The explorer answers a different question from the Folder tab. The Folder tab asks *what is wrong with this file*; the explorer asks *what is wrong across the set, and where*.

**Drilling down.** The panel opens on the four layers and steps inward on a click: **Layer → Category → Code**. Each row is a bar sized by the level's share of the run and split by type — red Error, amber Warning, blue Info — so the shape of the problem is visible before any of it is read. The breadcrumb above the bars steps back out.

- **Size by** — *Occurrences* sizes bars by raw finding count; *Documents hit* sizes them by how many files carry the finding at all. A code that fires thousands of times in two files and a code that fires twice in ninety look very different under the two, and the second is usually the one to fix first.
- **All / Error / Warning / Info** filter the whole tree by type, with counts.

**At the code level** the bars give way to the documents the code was raised in, most hits first, each with its count. Click a document to expand it into the individual findings, ordered by line, each one showing:

- the type badge and the **line number**;
- the **location** — the element, and the attribute where the message names one;
- the object ID, where the finding carries one;
- the message;
- the **source line itself**, read from the file you picked and shown as it appears in the XML;
- **Suggest…**, which builds a question about the finding to paste into Copilot ([4.5](#45-suggest-help-on-a-finding)).

Source lines are read once per document, straight from the folder pick — no file is re-read from disk until you expand it, and nothing is re-validated. **Open**, on a document row, loads that file into the viewer and closes the explorer, so a finding can be followed onto the drawing.

**The summary panel** on the right tracks whatever is in focus: occurrences, documents hit, the per-type split, and — for a single code — its severity, what the check needs, its scope, and the documents carrying the most hits.

### 4.5 Suggest… — help on a finding

Under each finding, in the Validation, Issues and Folder tabs and the error explorer, a blue **Suggestion:** line gives a one-line fix for that finding's code, naming the value or attribute from the message where it can. It is worked out from the code and message only. For the XML involved and a worked change, use **Suggest…**.

**Suggest…** appears on every finding: in the Validation tab, the Folder tab and the error explorer. It opens **Suggest a fix**. The app has no AI built in and sends nothing; text only leaves the browser when you paste it somewhere.

The dialog shows:

- **In the file** — the element the finding is about, with line numbers. The lines the finding refers to are marked **red**; long stretches in between are folded.
- **Suggested fix** or **Expected syntax** — the change as a diff: **red “−”** lines are removed or replaced, **green “+”** lines are added, plain lines are context. When the fix can be worked out from the file (a missing reference that the other object already carries, a CenterLine to split or a small gap to close, a coordinate off the grid, a class/URI pair, a symbol registration to move to the ShapeCatalogue, the segment or instrument an element belongs to) the values are filled in; otherwise the rows show the syntax with `{placeholders}` to fill in. Notes below the rows explain the rule.
- **Question for Copilot** (folded) — an editable question with the finding, the XML (related lines marked `>>`), the suggested change as a `diff` block, the DEXPI 1.4 model of the class, the Proteus conventions and links to the reference sources (DEXPI 1.4 XMI, DiscProfile.xml, the Proteus 4.1.1 schema, the ProteusXML repository).

Buttons: **Copy & open Copilot** copies the question and opens Microsoft 365 Copilot Chat in a new tab; **Copy** copies only; **Close** or **Esc** closes the dialog. Check any suggestion against the file before changing it.

## 5. Centre Panel — P&ID Drawing

The drawing number, name and subtitle from the file are shown at the top left of the toolbar.

### 5.1 Navigation

| Action | How |
|---|---|
| Zoom | Scroll the mouse wheel over the drawing (zooms toward the cursor) |
| Pan | Drag with the left or middle mouse button. A click without moving the mouse still selects |
| Fit to window | **Fit** button, or double-click the drawing |
| Select | Click a symbol or line — it is outlined red (orange for labels). With **Graphical model** shown in the Topology tab, only the graphics of the clicked element are outlined (see 4.1) |

### 5.2 Toolbar controls

| Control | What it does |
|---|---|
| **Fit** | Fits the whole drawing into the window (right-hand end of the toolbar; double-clicking the drawing does the same). |
| **Reset Z-Order (n)** | Appears once objects have been sent to back; restores the file's original paint order for all of them. |
| **Line Boost %** | Stroke-width multiplier for connector/centerlines. 100% is unchanged; raise it to bulk up thin lines, e.g. to match the weight of a background reference image. Whatever the setting, no line is ever drawn thinner than **1 screen pixel**, so thin lines (0.09–0.25 mm) stay visible at every zoom. Dash lengths follow Line Boost only — the 1-pixel minimum never stretches them. |
| **Include symbol outlines** | Applies the same Line Boost percentage to symbol outlines as well. Off by default. |
| **Connectivity** | Colour-codes the selected object's network neighbours (see below). Off by default. |
| **Sub-components** | Makes a selection also highlight every child of the selected object — useful when selecting a container such as a `PipingNetworkSystem`. Off by default. |
| **Profile labels** / **Mixed labels** | Shown only when a profile is loaded (see 5.6). Only one can be checked at a time. |
| **BG PNG** / sliders button | Reference image behind the drawing (see 5.7). **BG PNG** is blue while an image is loaded; the sliders button next to it shows or hides the BG controls. |
| **PNG** / **PDF** / **DXF** | The button group at the right-hand end of the toolbar saves the drawing as a file. The file is named after the loaded Proteus XML file, with the new extension (`FPQ-AKSO-P-XB-20030-01.XML` → `FPQ-AKSO-P-XB-20030-01.png`). The buttons are disabled until a drawing is loaded and while an export runs. |

**Exporting the drawing**

- **PNG** — rasterises the current view (drawing plus background image, if visible) at a fixed long-edge resolution, aspect ratio matching the view.
- **PDF** — the same rendering as a single full-page image, long edge ≈ 420 mm (A3-ish). Drawing coordinates are not reliably tied to real-world units, so this is a print-friendly fit, not a to-scale export.
- **DXF** — the whole drawing (not just the current view) as an AutoCAD R12 ASCII DXF with real vector geometry: lines and polylines, circles and arcs, and text with its height, rotation and alignment. Elements are placed on the layers **SYMBOLS**, **LINES** (piping and signal lines), **LABELS** and **HEAT_TRACE**; colours map to the nearest AutoCAD colour and each dash pattern gets its own line type. Units are the drawing's own (the Proteus `<Drawing>` coordinates, millimetres); Y is flipped so the drawing is upright in CAD. The labels are exported as currently shown (**Profile labels** / **Mixed labels**). The background image and the selection / connectivity highlights are left out, and the drawing is exported in full whatever the BG **Blend**. R12 opens in AutoCAD, BricsCAD, LibreCAD, DraftSight, QCAD and ODA viewers.

### 5.3 Connectivity highlighting

With **Connectivity** checked, selecting an object colours its neighbours, and a legend appears in the lower-left corner:

| Colour | Meaning |
|---|---|
| 🔴 Red | The selected object |
| 🔵 Blue | Upstream — flows into the selection |
| 🟢 Green | Downstream — flows out of the selection |
| 🟣 Purple | Group — same piping network segment or instrumentation loop |

### 5.4 Signal-conveying line styles

A signal line's style is taken from its **SignalConveyingFunctionTypeRepresentation** (Proteus: the `SignalConveyingFunctionTypeRepresentationAssignmentClass` GenericAttribute on the `<InformationFlow>`; DEXPI 2.0: the `DiscProfile/SignalConveyingFunctionTypeRepresentation` attribute of the `SignalConveyingFunction`). When it is given, the representation style **replaces** the line style written in the file's own graphics:

| Signal type | Line | Repeated mark |
|---|---|---|
| `SignalConveying` (no sub-type) | dashed, 3 mm dash / 3 mm gap | — |
| `ElectricalSignalConveying` | solid | italic **E** |
| `HydraulicSignalConveying` | solid | upright **L** |
| `BusSignalConveying` | solid | small circle |
| `PneumaticSignalConveying` | solid | **^** chevron |
| `CapillarySignalConveying` | solid | small **x** |
| `UndefinedSignalConveying` | solid | **/** slash |
| `ElectromagneticGuidedSignalConveying` | solid | **∿** squiggle |
| `ElectromagneticUnguidedSignalConveying` | hidden (no physical conductor) | **∿** squiggle only |

A `MeasuringLineFunction` line is always solid, with no marks. A signal line without the attribute, or with a value not in the table, keeps the style from the file.

The marks are about 2.5 mm tall and centred on the line, turned with each segment but never upside down. Letter marks repeat every 6.5 mm starting 2.5 mm from the line's start; bus circles (radius 1.25 mm) every 10 mm starting 5 mm in. A line too short for that gets one mark at its middle. Marks use the line's own colour and weight.

Selecting a decorated line, or highlighting it through Connectivity mode, recolours the line and its marks together.

### 5.5 Heat trace overlay

When a profile is loaded, heat-traced items are detected from the `HeatTracingType` property and drawn with dashed overlays on top of the drawing. No toggle: an item is overlaid when its resolved heat-tracing type is an actual tracing system rather than `NoHeatTracingSystem`.

Every overlay sits **1G** from the line or symbol outline, where G is the DISC grid unit (the profile's `Profile/Grid` unit, default 1):

- **Piping centerlines** — a dashed line 1G below a horizontal run and 1G to the right of a vertical run.
- **Inline components and nozzles** — a dashed line 1G beside the symbol: below it on a horizontal pipe, to the right of it on a vertical pipe.
- **Instruments** (e.g. ND0248A) — a dashed ring 1G outside the symbol's own circle or ellipse.
- **Tag bubbles** (ND0248B) — when the object the bubble tags is heat traced (e.g. a heat-traced valve), the bubble gets the same dashed ring 1G outside its circle as an ND0248A instrument. A bubble placed by a `<Label>` takes its heat tracing from the object the Label is about (its `is about` association, or else its parent).

The PNG image compare looks for heat tracing at the same 1G distance.

### 5.6 Profile labels

**Linked text only.** Every text drawn on the P&ID must be linked, because the drawing is meant to be imported into an intelligent CAD tool that rebuilds each label from the attribute database. A `<Label>`'s `<Text>` is drawn only from its own `TextStringFormatSpecification` / `ObjectAttributesReference` links:

- a reference with an `ItemID` shows the current GenericAttribute value named by `DependantAttribute` on that target object;
- a reference without an `ItemID` contributes its `DependantAttribute` text as a literal separator.

The `String` stored on the `<Text>` is **never shown**, with or without a profile and whatever the state of **Profile labels**. It is a cached export result, not a link. A `<Text>` with no `ItemID` reference, or with a reference that does not resolve, is not drawn. With a profile loaded, every referenced attribute must also be one the placed profile symbol's label templates use, or the reference must point at a Note (see `PRF-LBL-01` / `PRF-LBL-02`). Without a profile, any attribute that resolves on its target is accepted. Literal text that is part of a symbol's own graphics, and the profile's `Profile/LabelTemplate` overlays, are still drawn.

With a profile loaded, two checkboxes appear: **Profile labels** and **Mixed labels**. Checking one unchecks the other.

- **Both unchecked** — the file's own `<Label>` texts (the representation group labels) are drawn where the file puts them, with the text built from their links as described above.
- **Profile labels** — **only** the profile labels are drawn: every catalogued symbol placement shows the value built from the profile symbol's own `Profile/LabelTemplate`, even for symbols that carry no `<Label>` of their own in the file. None of the file's other `<Label>` texts are drawn, nor their leader lines. Always drawn: Note texts (every reference points at a Note, e.g. `NOTE 13` or a Note's own text), and the leader lines of Note labels and of label symbols (a `<Label ComponentName=...>` that places e.g. ND0048 or ND0248B).
  - Alarm templates (`HH`, `H`, `L`, `LL` with `SignalConveyingFunction:<AlarmValue>`) (profile labels and default labels) are shown only when one of the object's SignalConveyingFunctions has the matching `PortStatusSpecialization` (`StatusHighHighPort`, `StatusHighPort`, `StatusLowPort`, `StatusLowLowPort`). The text follows the profile's template: with the current profile each shows `<level>=<AlarmValue> <unit>`, e.g. `HH=272 barg`; a template with just `'H'` shows `H`.
- **Mixed labels** — the file's `<Label>` texts are drawn where the file puts them. A `<Label>` text that is a valid representation — it references, with a value, at least one of the label symbol's profile label attributes — is shown **exactly as with both checkboxes unchecked**: its text is never rebuilt from the profile's `Profile/LabelTemplate`. A difference from the profile label therefore stays visible; check **Profile labels** to see what the profile defines. A `<Label>` text that references none of the symbol's label attributes with a value is not drawn.

  Each of the symbol's profile labels (one per `Profile/LabelTemplate`) is drawn as the default, as with **Profile labels**, when none of its own attributes is shown by a `<Label>` text of that placement. For example, an instrument whose only `<Label>` text shows `TagType` still gets the profile's `<ProcessPlantIdentificationCode>-<PlantSystemIdentificationCode>` and number labels. Note texts are drawn as in the file, as with **Profile labels**. Leader lines are drawn for the labels shown, for Note labels and for every label symbol. A nested label symbol (e.g. ND0048, ND0248B) is treated as its own placement.

  | File text | Profile template | Shown with Mixed labels |
  |---|---|---|
  | `In` + `Out`, no literal between them | `<NominalDiameterRepresentationIn>x<NominalDiameterRepresentationOut>` (ND0077) | as unchecked, e.g. `04000150` (not `0400x0150`) |
  | `ProcessPlantIdentificationCode` + `PlantSystemIdentificationCode` | `<ProcessPlantIdentificationCode>-<PlantSystemIdentificationCode>` | as unchecked, e.g. `D26` (not `D-26`) |
  | `NoteText` of a Note only | — | not drawn; the symbol shows its profile default label |


A numeric attribute with a unit is shown with its unit symbol (`Bar` on a gauge pressure → `barg`, `DegreeCelsius` → `°C`). A `<Label>` text's reference shows what its `DependantAttributeContents` asks for: `Value` the value only (`6`), `Units` the unit only (`barg`), `ValueAndUnits` the value with its unit (`6 barg`). A reference without `DependantAttributeContents` shows set point and alarm values with their unit and other values without. The profile's own set point and alarm labels (`SP = `, `HH=`, `H=`, `L=`, `LL=`) always show the value with its unit, e.g. `SP = 6 barg`, `HH=272 barg`. An alarm pressure whose unit is not marked gauge or absolute is shown as gauge. A pressure at full vacuum (−1.01325 barg, or 0 in an absolute unit) is shown as `FV`. Whether a pressure is gauge or absolute is taken from the GenericAttribute's `Type` / `TypeURI`, else from the attribute's definition in the loaded DiscProfile.xml, else from the DEXPI 1.4 model.

#### Rotation and mirroring

A profile label template describes the label for the symbol in its upright, unmirrored position. When the symbol is placed rotated or mirrored, the **Profile labels** overlay is placed by DISC DEXPI rule 'B' (requirements document, ANNEX B *Profile Label Text under Rotation and Mirroring*), for every symbol:

- the text stays readable — left to right when the symbol is at 0° or 180°, bottom to top at 90° or 270°, never upside down or right to left;
- a label **above or below** the symbol follows the symbol's rotation: text above a symbol at 0° is below its origin at 180° (still on the symbol body) and beside it at 90° and 270°;
- a label **left or right** of the symbol follows the reading direction of the text: text left of a symbol at 0° is still left of it at 180°, and below it at 90°;
- a mirrored symbol has its labels mirrored with it;
- the alignment is adjusted so the text always grows away from the symbol: Left/Right swap for a mirrored symbol, Top/Bottom swap when the text had to be turned over (at 90° and 180°).

Character-stacked templates (`<NonSasFunction>`) keep one upright character per line. The same rule is used by DEXPIViewer and by the label update script.

**Literal text in the symbol itself** — text that is part of a profile symbol's own graphics, such as the `TS` of ND0227 (Strainer T Temporary) — follows the same rule: it is never drawn with mirrored letters, it reads left to right at 0°/180° and bottom to top at 90°/270°, and its position and alignment follow the rule above. Its size still scales with the symbol placement.

#### Equipment boxes

An equipment box (DiscProfile 0.6.6, ND0300–ND0310) has an 'A' part (`ND03xxA`, the frame with the captions) and a 'B' part (`ND03xxB`, the value column) that belongs to the equipment. The value column shows:

- values the equipment does not carry itself, read from its **Chambers** (nested `<Equipment ComponentClass="Chamber">`). In a box that repeats a line per side (ND0309B heat exchanger), the first occurrence shows the hot side — the Chamber whose `ChamberFunction` is **Cooling** — and the second the cold side — **Heating**. When no Chamber carries the expected function, the Chambers are used in file order;
- numbers with **1 decimal** (`130` → `130.0`, `56.55` → `56.6`), both in the overlay and in the box's own label texts; text values such as a material code are never rounded;
- the separators of the template between the values: `<LowerLimitDesignPressure> & <UpperLimitDesignPressure> / <NormalOperatingPressure>` is shown as `FV & 130.0 / 90.0`. Only quoted text (`'SP = ' & <SetPoint>`) is read as a formula.

### 5.7 Background image

**BG PNG** (right-hand end of the drawing toolbar) loads a reference image behind the drawing (pick a `.xml` together with its `.png` to load both); the button turns blue while an image is loaded. The sliders button next to it then shows or hides the BG controls:

| Control | Description |
|---|---|
| Blend | −1 to 1. Centre (0) shows both fully; right fades the image out, left fades the drawing out. |
| Scale | Uniform factor on the default (centred) size; the native aspect ratio is always preserved. |
| X / Y | Offset from the default (centred) position, **in drawing units** — not screen pixels. |
| Reset fit | Back to scale 1 and offset 0, i.e. the default placement. |
| ⤢ Auto-fit to drawing | Finds the Scale / X / Y that lays the drawn lines and symbols over the image's ink and applies it. The % shown after it is the share of the drawing's line samples that land on image ink. |
| 💾 Save placement | PNG only. Writes the current Scale / X / Y into the PNG's own metadata and saves it under the same file name. When the PNG came from a validated folder or the **BG PNG** dialog it is written straight back into that file (the browser asks once for permission); otherwise a Save dialog opens with the same name. Loading the PNG later starts at that placement. |
| Clear Default | Shown once a loaded PNG carries an embedded placement; removes it and saves the PNG under the same name. |
| Remove | Unloads the image. |

Opening a DEXPI file first removes the current background image, then loads the `.png` with the same name, if there is one, with the BG controls open and Blend at 0.35 (image at 65% opacity). The `.png` is found as follows:

- **Load Proteus XML** — the `.png` picked together with the `.xml`; if none was picked, the same-named `.png` in the last folder given to **Validate…** (used only when exactly one matches).
- **Open** in the Folder tab or the error explorer — the `.png` next to the file in the validated folder.

A browser cannot read a file next to one you picked on its own, so outside a validated folder the `.png` has to be picked together with the `.xml`.

The image sits in the same coordinate space as the drawing, so it pans and zooms in lockstep and stays aligned at any zoom. Only PNG can carry an embedded placement — other image types start at the default placement each time they are loaded.

### 5.8 Draw order — Send to Back

Objects are painted in file order, and whatever paints last sits on top for both display and clicking. When a large symbol covers smaller items, select the covering object and click **⇩ Send to Back** in the right panel's Object tab: its graphics move behind everything else and the items underneath become clickable. The button becomes **↺ Restore order** for that object, and **Reset Z-Order (n)** in the centre toolbar restores all of them at once.

> This affects the on-screen draw/click order for the current session only. Nothing is written back to the XML, and it resets when a new file is loaded.

### 5.9 Image compare

**Image compare** checks the drawing against a reference image of the same P&ID (the PNG loaded with **BG PNG**, see 5.7) and lists every place where the two disagree. It runs in the background; the viewer stays usable while it works.

**Running a compare**

1. Load the drawing and its PNG (picked together, or found next to the file in a validated folder).
2. Line the image up with the drawing: **⤢ Auto-fit to drawing** in the BG controls, or adjust Scale / X / Y by hand. **💾 Save placement** keeps the placement in the PNG for next time.
3. Click **⇄ Compare** in the BG controls, or **Run compare** in the left panel's **Compare** tab. The left panel switches to the Compare tab when the result is ready.

The compare uses the placement at the time it runs. If you move the image afterwards, the Compare tab says so — click **Re-run compare** to update. Loading another drawing or image clears the result.

**Findings**

| Code | Finding | Severity | Meaning |
|---|---|---|---|
| IMG-001 | Missing in DEXPI | Error | Ink in the image that no DEXPI object explains (text and very small marks are ignored). |
| IMG-002 | Not found in image | Error | A DEXPI object with (almost) no matching ink in the image. |
| IMG-003 | Partial match | Warning | Only part of the object matches the image. |
| IMG-004 | Misplaced | Warning | The object matches the image, but at another position nearby; the marker arrow points to where it was found. |
| IMG-005 | Wrong orientation | Warning | The object matches when turned or mirrored. |
| IMG-006 | Wrong symbol option | Error | The image shows another variant of the symbol. |
| IMG-007 | Line style mismatch | Warning | Solid in one, dashed in the other. |
| IMG-008 | Signal marks not found in image | Warning | The DEXPI signal type draws repeated marks (E, L, …) that the image line does not show. |
| IMG-009 | Heat tracing not found in image | Warning | DEXPI heat tracing (see 5.5) that the image does not show. |
| IMG-010 | Heat tracing in image, not in DEXPI | Warning | A heat-trace line in the image with no heat tracing in DEXPI. |
| IMG-011 | Image shows signal marks, DEXPI has none | Info | The image line carries marks, but the DEXPI signal type has none. |

**Compare tab (left panel)**

- **Run compare / Re-run compare** and **Auto-fit**, with progress while a job runs.
- **Settings**: *Match tolerance* (how far image ink may be from DEXPI ink and still match, default 0.6 mm), *Misplaced search radius* (default 5 mm), *Required match* (share of an object's outline that must lie on image ink, default 80%) and *Smallest missing region* (default 4 mm).
- **View**: *Off*, *Markers* (a coloured box per open finding, coloured by code, with an arrow for Misplaced) or *Difference* (the drawing faded over a difference image: grey = matched, red = image only, pale red = image only but ignored as text / small, blue = DEXPI only).
- **Filter** buttons per code with counts, and **Show reviewed**.
- Each finding can be marked **Accept**, **Ignore** or **False positive** and given a **Comment**. Reviewed findings are hidden unless *Show reviewed* is ticked. Review decisions are kept in the browser per drawing file, so they are still there when the same file is compared again.
- **CSV** / **JSON** / **Diff PNG** download the findings with their review status (JSON also holds the settings and placement), or the difference image.
- Clicking a finding (in the list or its marker on the drawing) selects the object and zooms to it.

The **Compare layer** checkbox in the BG controls shows or hides the markers. Markers and the difference image are never included in PNG / PDF / DXF exports.

---

## 6. Right Panel — Object Details

### 6.1 Object tab

| Section | Content |
|---|---|
| Label and type | Display name and the resolved DEXPI type (e.g. `Plant/Piping.CentrifugalPump`). |
| ComponentClass | The raw `ComponentClass="…"` attribute exactly as written in the Proteus file, shown alongside the resolved type — the two legitimately differ when a TypeURI assignment maps a custom class onto a profile class. Proteus/1.4 files only. |
| Object ID | The XML `ID`, with the **⇩ Send to Back** button when the object has graphics. |
| Persistent Identifiers | Each `PersistentIdentifier` with its context. |
| Data | Properties with values and units. **Show non-DEXPI attributes** reveals vendor `GenericAttributes` Sets, which are hidden by default; the count of hidden entries is shown. |
| Symbol Reference | The `SymbolRegistrationNumberAssignmentClass` and the raw `Axis` / `Reference` / `Scale` of the Position block that placed the symbol. |
| Label Symbol Reference | The same, for any symbol placed by a nested `<Label>` of this object (e.g. an actuator or special-item marker). |
| Notes | Note ItemIDs referenced by this object's text templates; click to navigate. |
| References / Associations | Outgoing references — blue when the target resolves, red when it does not. A reference whose object does not carry the matching reverse Association is marked *no "…" on <ID>*. |
| Referenced by (reverse Associations) | Associations written on other objects that point at this one (e.g. `is logical end of` on an instrument). Marked *no matching "…" here* when this object lacks the forward Association - a one-sided link, often behind MDL-MUL-03 or MDL-REF-07. |
| Parent Component | The containing object; click to navigate. |
| Sub-Components | Children, with their type suffix and child count; click to navigate. |

### 6.2 Connections tab

The connectivity map for the selection: **Upstream Node** (blue), **Downstream Node** (green) and **Group** (purple), followed by the structural associations — segment/system containment, logical start/end, and any other association type — each under its own heading. Every entry is clickable.

### 6.3 Issues tab

The validation issues attached to the selected object, with type, code, title and message. Populated as soon as the file is opened and validated; schema findings carry a line number rather than an object, so they appear only in the Validation tab.

### 6.4 Compare tab

Shown once an image compare has run (see 5.9). Lists the compare findings of the selected object — and of its sub-components when **Sub-components** is ticked — with the same Accept / Ignore / False positive buttons and comment as the left panel's Compare tab. The tab title shows how many of them are still open.

---

## 7. How Validation Works

### 7.1 Two engines, one vocabulary

| Engine | What it checks | Needs |
|---|---|---|
| **XSD schema** | The file against `ProteusPIDSchema 4.1.1 disc.xsd`, via `xmllint-wasm`. | `xmllint-wasm` resolving |
| **Model / profile** | Classes, properties, multiplicity, references, symbol usage, profile scope and node geometry against the DEXPI 1.4 information model and the loaded `DiscProfile.xml`. | Always runs |

Both speak the same classification codes, so a code shown in the viewer, a code in an exported CSV or Excel report and a code in the classification register are the same identifier.

### 7.2 Anatomy of a code

A code reads `LAYER-CATEGORY-NN`, e.g. `MDL-PRP-03`. The layer is the first three letters:

| Layer | Meaning |
|---|---|
| **SER** | Serialization & schema — is the file valid XML, and valid against the schema? |
| **MDL** | Effective information model — do classes, properties, multiplicities and references hold up? |
| **PRF** | DISC profile — symbols, label templates, allowed classes and properties. |
| **GEO** | Node placement & geometry — grid, node positions, connection alignment. |

### 7.3 pass, fail, and not-evaluated

Two independent facts gate every code:

- **Needs** — what data the check requires: the XSD alone, the information model, the profile, or both. `Model (+ profile if DISC)` means the profile is required only when the file claims DISC — the profile declares 172 classes of its own, so a DISC file checked without it cannot have its class names resolved at all.
- **Scope** — which files the check is meaningful for: all DEXPI files, or only a file that claims the DISC profile. Asking whether a plain DEXPI file stays inside the DISC `AllowedClasses` list is meaningless, because it never claimed to.

A file claims DISC only through its `SymbolRegistrationNumber` values: at least one must be a symbol in the loaded profile's catalogue. With no `DiscProfile.xml` loaded, no file is treated as a DISC file. Registration numbers from other symbol sets, such as ISO 10628, don't count, and neither do `ComponentName` values or RDL URIs.

A check that cannot be answered reports **not-evaluated**, never *pass*. That is the difference between a file that is clean and a file that was never really checked. In the viewer an unevaluated code produces no findings at all.

Codes marked as not implemented in [section 8](#8-validation-code-reference) are registered and reserved, but the check behind them is not written yet — they always report not-evaluated.

---

## 8. Validation Code Reference

83 codes are registered; 46 are implemented today. **Type** is the default the viewer gives the code (Major → Error, Minor → Warning). **Needs** and **Scope** are the gates described in 7.3, and **Implemented** marks the checks that actually run today.

The five DEXPI 2.0-only codes (`SER-FMT-03`, `SER-FMT-05`, `MDL-REF-06`, `PRF-LBL-05`, `PRF-SYM-05`) are deliberately absent: this tool can never produce them for a 1.3/1.4 file, and carrying them would report them as not-evaluated for ever.

### SER — Serialization & schema

| Code | Issue | Category | Type | Needs | Scope | Implemented |
|---|---|---|---|---|---|:--:|
| `SER-CNT-01` | Declared count disagrees with actual children | Declared counts | Warning | XSD only | All files | ✓ |
| `SER-FMT-01` | File is not well-formed XML | File format | Error | XSD only | All files | — |
| `SER-FMT-02` | Wrong root element for the declared version | File format | Error | XSD only | All files | ✓ |
| `SER-FMT-04` | Declared version does not match the content | File format | Error | XSD only | All files | ✓ |
| `SER-IDN-01` | Duplicate id within the file | Identity & references | Error | XSD only | All files | ✓ |
| `SER-IDN-02` | id does not match the ID pattern | Identity & references | Error | XSD only | All files | ✓ |
| `SER-IDN-03` | Reference does not resolve inside the file | Identity & references | Error | XSD only | All files | ✓ |
| `SER-IDN-04` | Name collision in one scope | Identity & references | Error | XSD only | All files | ✓ |
| `SER-REQ-01` | Required attribute missing | Required content | Error | XSD only | All files | ✓ |
| `SER-REQ-02` | Required child element missing | Required content | Error | XSD only | All files | ✓ |
| `SER-STR-01` | Element not permitted in this parent | Document structure | Error | XSD only | All files | ✓ |
| `SER-STR-02` | Element order violates the schema sequence | Document structure | Warning | XSD only | All files | — |
| `SER-STR-03` | Foreign element or attribute | Document structure | Warning | XSD only | All files | ✓ |
| `SER-VAL-01` | Value does not match its lexical pattern | Lexical values | Error | XSD only | All files | ✓ |
| `SER-VAL-02` | Empty or placeholder reference string | Lexical values | Error | XSD only | All files | — |
| `SER-VAL-03` | Value not lexically valid for its datatype | Lexical values | Error | XSD only | All files | ✓ |
| `SER-VAL-04` | Enumeration literal not declared | Lexical values | Error | XSD only | All files | ✓ |

### MDL — Effective information model

| Code | Issue | Category | Type | Needs | Scope | Implemented |
|---|---|---|---|---|---|:--:|
| `MDL-CLS-01` | Class not defined in the model (incl. a `Custom<X>` `TypeURIAssignmentClass` not matching a profile class) | Class usage | Error | Model (+ profile if DISC) | All files | ✓ |
| `MDL-CLS-02` | Abstract class used as an object class | Class usage | Error | Model (+ profile if DISC) | All files | ✓ |
| `MDL-CLS-03` | Class contradicts other evidence in the file | Class usage | Error | Model + profile | DISC files | ✓ |
| `MDL-CLS-04` | Type URI unresolvable or echoes the class name | Class usage | Warning | Model + profile | DISC files | ✓ |
| `MDL-CLS-05` | `ComponentClass` or `ComponentClassURI` missing on an element whose schema type allows them (ShapeCatalogue content and `Symbol` subtypes such as `PipeSlopeSymbol` are not checked) | Class usage | Error | Model | All files | ✓ |
| `MDL-CMP-01` | Components property not defined for the parent class. Reported for every plant object nested in an `<InformationFlow>` (SignalConveyingFunction, MeasuringLineFunction, SignalLineFunction have no composition property), e.g. a `<PipingComponent ComponentClass="Flange">` nested in a MeasuringLineFunction. The message says where the object belongs and names the ProcessSignalGeneratingFunction that already points to it with `is located in` (SensingLocation). | Composition | Error | Model (+ profile if DISC) | All files | ✓ |
| `MDL-CMP-02` | Child class not permitted by the composition property | Composition | Error | Model (+ profile if DISC) | All files | ✓ |
| `MDL-CMP-03` | Required sub-component missing | Composition | Warning¹ | Model (+ profile if DISC) | All files | ✓ |
| `MDL-CMP-04` | Container present but empty | Composition | Warning | Model (+ profile if DISC) | All files | — |
| `MDL-CYC-01` | Cyclic dependency | Cyclic dependency | Error | Model | All files | ✓ |
| `MDL-MUL-01` | Multiplicity bound violated | Multiplicity | Error | Model (+ profile if DISC) | All files | ✓ |
| `MDL-MUL-03` | Opposite multiplicity exceeded | Multiplicity | Error | Model (+ profile if DISC) | All files | ✓ |
| `MDL-MUL-04` | Duplicate entry in a unique property | Multiplicity | Warning | Model (+ profile if DISC) | All files | — |
| `MDL-PRP-01` | Property not defined on the class or an ancestor | Properties | Error | Model (+ profile if DISC) | All files | ✓ |
| `MDL-PRP-02` | Property value type does not match the declared type | Properties | Error | Model (+ profile if DISC) | All files | — |
| `MDL-PRP-03` | Required property absent | Properties | Error | Model (+ profile if DISC) | All files | ✓ |
| `MDL-PRP-04` | Property value outside its declared constraint | Properties | Warning | Model (+ profile if DISC) | All files | — |
| `MDL-PRP-05` | Standard namespace claimed for a non-standard attribute | Properties | Warning | Model (+ profile if DISC) | All files | ✓ |
| `MDL-PRP-06` | Serialized attribute name does not reduce to a model property | Properties | Warning | Model (+ profile if DISC) | All files | — |
| `MDL-REF-01` | Reference target absent from the file | References & endpoints | Error | Model (+ profile if DISC) | All files | — |
| `MDL-REF-02` | Target class not permitted by the reference property | References & endpoints | Error | Model (+ profile if DISC) | All files | — |
| `MDL-REF-03` | Endpoint role violated | References & endpoints | Error | Model (+ profile if DISC) | All files | ✓ |
| `MDL-REF-04` | Endpoint class cannot be determined | References & endpoints | Warning | Model (+ profile if DISC) | All files | ✓ |
| `MDL-REF-05` | Object never participates where the model expects it to | References & endpoints | Warning | Model (+ profile if DISC) | All files | ✓ |
| `MDL-REF-07` | Source/target reference missing, repeated, unresolved or of the wrong class | References & endpoints | Warning | Model | All files | ✓ |
| `MDL-TAG-01` | Taggable object carries no identifier | Identification | Warning | Model | All files | — |
| `PRF-EXT-01` | Extension property used off its baseType | Properties | Error | Model + profile | DISC files | ✓ |
| `PRF-EXT-02` | Extension attribute emitted without the vendor namespace | Properties | Warning | Model + profile | DISC files | — |
| `PRF-EXT-04` | ComponentClassURI disagrees with the class it claims | Class usage | Warning | Model (+ profile) | All files | ✓ |
| `PRF-MAP-01` | 1.4 class has no counterpart by name | Class usage | Warning | Model + profile | DISC files | — |
| `PRF-MAP-02` | RDL URI does not resolve against the profile | Class usage | Warning | Model + profile | DISC files | — |
| `PRF-MAP-03` | Custom wrapper does not match the family its URI resolves to | Class usage | Error | Model + profile | DISC files | — |
| `PRF-MAP-04` | Class mapped by name across a version rename | Class usage | Error | Model + profile | DISC files | — |

¹ MDL-CMP-03 is a Warning unless the DEXPI 1.4 model requires the sub-component (reference property multiplicity lower bound ≥ 1), in which case that finding is an Error regardless of the code's setting. `PipingNodeOwner.Nodes` (0..*) and `TransmissionSystem.Driver` (0..1) are optional, so a missing PipingNode or drive association is a Warning.

### PRF — DISC profile — symbols & scope

| Code | Issue | Category | Type | Needs | Scope | Implemented |
|---|---|---|---|---|---|:--:|
| `PRF-EXT-03` | Type code outside the symbol's AllowedTypeCodes | Symbol usage | Warning | Profile | DISC files | — |
| `PRF-LBL-01` | Label references an attribute the symbol does not permit | Label templates | Error | Profile | DISC files | ✓ |
| `PRF-LBL-02` | Label is literal text with no attribute template | Label templates | Warning | Profile | DISC files | ✓ |
| `PRF-LBL-04` | Label template index or position not defined by the variant | Label templates | Warning | Profile | DISC files | — |
| `PRF-MAP-05` | 1.4 Shape class used where 2.0 expects SymbolUsage | 1.4 → DISC mapping | Warning | Profile | DISC files | — |
| `PRF-MAP-06` | Serialized symbol name does not reduce to a profile symbol | 1.4 → DISC mapping | Warning | Profile | DISC files | — |
| `PRF-SCP-01` | Class outside the DISC AllowedClasses list | DISC scope | Error | Profile | DISC files | ✓ |
| `PRF-SCP-02` | Property outside the DISC AllowedProperties list for its class | DISC scope | Error | Profile | DISC files | ✓ |
| `PRF-SYM-01` | Symbol not in the SymbolCatalogue | Symbol usage | Error | Profile | DISC files | ✓ |
| `PRF-SYM-02` | Symbol used for a class its usage does not cover | Symbol usage | Error | Profile | DISC files | ✓ |
| `PRF-SYM-03` | Drawn object places no symbol | Symbol usage | Warning | Profile | DISC files | — |
| `PRF-SYM-04` | Placeholder or disabled symbol name emitted | Symbol usage | Warning | Profile | DISC files | — |
| `PRF-TRN-01` | Transform applied where the profile forbids it | Symbol transforms | Warning | Profile | DISC files | — |
| `PRF-TRN-05` | Zero or negative scale | Symbol transforms | Warning | Profile | DISC files | ✓ |
| `PRF-VAR-01` | Variant condition not satisfied | Variant selection | Warning | Profile | DISC files | — |
| `PRF-VAR-02` | No variant selected or VariantNumber out of range | Variant selection | Warning | Profile | DISC files | — |

In DEXPI 1.x files (ApplicationVersion 1.x, or none declared), the attributes below are accepted on `PropertyBreak`, by PRF-SCP-02 and by the attribute check (MDL-PRP-01/05, PRF-EXT-01, and IsValid in Export Element…). An attribute matches by its AttributeURI only; the name is not matched. DiscProfile.xml models property breaks the DEXPI 2.0 way (LogicalBreak classes and PropertyBreakExtension), which the Proteus schema cannot carry, so a 1.x file carries them as attributes on `PropertyBreak`. They are accepted only on `PropertyBreak`.

| Attribute | AttributeURI |
|---|---|
| `AreaBreak` | `http://noaka.org/rdl/AreaBreakAssignmentClass` |
| `HeatTracingBreak` | `http://noaka.org/rdl/HeatTracingBreakAssignmentClass` |
| `InsulationBreak` | `http://sandbox.dexpi.org/rdl/InsulationBreakSpecialization` |
| `NominalDiameterBreak` | `http://sandbox.dexpi.org/rdl/NominalDiameterBreakSpecialization` |
| `PipingClassBreak` | `http://sandbox.dexpi.org/rdl/PipingClassBreakSpecialization` |
| `ContractorBreak` | `http://noaka.org/rdl/ContractorBreakAssignmentClass` |
| `CommissioningBreak` | `http://noaka.org/rdl/CommissioningBreakAssignmentClass` |
| `PipingInstrumentBreak` | `http://noaka.org/rdl/PipingInstrumentBreakAssignmentClass` |
| `LineIDBreak` | `http://noaka.org/rdl/LineIDBreakAssignmentClass` |
| `BreakValue1` | `http://noaka.org/rdl/BreakValue1AssignmentClass` |
| `BreakValue2` | `http://noaka.org/rdl/BreakValue2AssignmentClass` |
| `CompositionBreak` | `http://sandbox.dexpi.org/rdl/CompositionBreakSpecialization` (DEXPI 1.4 model property) |

Classes and attributes are matched to the DEXPI 1.4 model and the loaded DiscProfile.xml by `rdl_uri`: `ComponentClassURI` (or `TypeURIAssignmentClass` for a `Custom<X>`) for a class, `AttributeURI` for an attribute. Names are not matched.

The type URI is matched against the profile class extensions (MDL-CLS-01 if unmatched, MDL-CLS-03 if the superType is wrong) only for CustomObject subtypes. Exception: a Thermowell (`http://data.posccaesar.org/rdl/RDS418049`, profile superType `Plant/Piping.Sensorwell`) is accepted on `CustomInlineMeasuringElement`, as DEXPI 1.4 files carry it. Its allowed attributes are those of `InlineMeasuringElement` (model properties, supertypes and ClassExtensions), not Thermowell's profile chain; `TypeNameAssignmentClass` / `TypeURIAssignmentClass` are allowed as on any `Custom<X>`. PRF-SCP-02 reports `TypeNameAssignmentClass` and `TypeURIAssignmentClass` on any class that is not a CustomObject subtype (the `Custom<X>` classes, e.g. `CustomEquipment`, `CustomOperatedValve`).

### GEO — Node placement & geometry

| Code | Issue | Category | Type | Needs | Scope | Implemented |
|---|---|---|---|---|---|:--:|
| `GEO-ALN-01` | Connected items not coincident | Connection alignment | Warning | Model | All files | ✓ |
| `GEO-ALN-02` | Zero-length connector | Connection alignment | Error | Model | All files | ✓ |
| `GEO-ALN-03` | Duplicate ports co-located | Connection alignment | Warning | Profile | DISC files | — |
| `GEO-DIR-01` | Connection approaches at a direction the node forbids | Approach direction | Warning | Profile | DISC files | — |
| `GEO-GRD-01` | SymbolUsage position not on the grid | Grid alignment | Error | Profile | DISC files | ✓ |
| `GEO-GRD-02` | Node position not on the grid | Grid alignment | Error | Profile | DISC files | ✓ |
| `GEO-MDL-01` | Actuating signal connector end on wrong object type | Modelling conventions | Warning | Model | All files | ✓ |
| `GEO-NCT-01` | Node referenced by no connection | Node counts | Warning | Model | All files | ✓ |
| `GEO-NCT-02` | Connection count outside the node's declared bounds | Node counts | Error | Profile | DISC files | — |
| `GEO-NCT-04` | Component declares more ports than are referenced | Node counts | Warning | Profile | DISC files | — |
| `GEO-NPS-01` | Node not at a connection point of the placed symbol | Node position | Error | Profile | DISC files | — |
| `GEO-NPS-02` | Node position cannot be checked — no symbol placed | Node position | Warning | Profile | DISC files | — |
| `GEO-NPS-03` | Profile symbol declares no connection points | Node position | Warning | Model | All files | — |
| `GEO-NTY-01` | Piping node used by a non-piping connection | Node type usage | Error | Profile | DISC files | — |
| `GEO-NTY-03` | Instrumentation node used by a piping connection | Node type usage | Error | Profile | DISC files | — |
| `GEO-SNS-01` | Sensing location not coincident with the measured item | Sensing location | Warning | Model | All files | — |
| `GEO-SNS-02` | Sensing location references an impermissible object type | Sensing location | Error | Model | All files | — |

---

## 9. CSV and Excel Export

The **CSV** button in the Validation tab writes every issue of the current run (all types, not just the filtered ones). The Folder tab's **CSV** and **Excel** buttons write every issue of a whole folder run. All three use the same columns, one row per finding:

| Column | Contents |
|---|---|
| Classification code | The code, e.g. `SER-VAL-02`. Blank on a row reporting a file that could not be validated. |
| Causes | Always blank — kept for alignment with the issue lists this feeds into. |
| Nr | Sequence number within the file, starting at 1. |
| Source URI | Blank unless the finding carries one. |
| File | The file the finding came from. |
| Line | Source line, where one could be resolved. |
| Location | The element, and the attribute where the message names one: `<References>, attribute "objects"`. |
| Level | `ERROR`, `WARNING` or `INFO`. |
| Type | `Schema Error`, `Model Error`, `Profile Error` or `Geometry Error`, from the code's layer. |
| Description | The specific detail — the object, attribute or value at fault. |

CSV files are UTF-8 with CRLF line endings and quoted fields.

> If characters look garbled in Excel, open the CSV with **Data → From Text/CSV** and select UTF-8.

---

## 10. Troubleshooting

**Default DiscProfile.xml unavailable**
The startup fetch could not reach GitHub — no network, a proxy in the way, or the repository moved. Use **Retry** in the amber note, or load a `DiscProfile.xml` by hand; everything except the profile-dependent codes works meanwhile.

**Explorer: "source line unavailable"**
The picked folder is no longer readable — the permission lapsed, or the file changed since the run. Re-run **Validate…** on the folder.

**No PRF or GEO findings at all**
Those codes need a profile. Check that one is listed under the load buttons — if the default could not be fetched, load a `DiscProfile.xml` by hand. Without one the codes report not-evaluated rather than passing.

**DISC-only codes report not-evaluated for a DISC file**
No profile is loaded, so the file is not treated as a DISC file (see 7.3). Load the `DiscProfile.xml`.

**"XSD validation ran out of memory on this file"**
The in-browser schema validator could not hold the file. Its memory limit is sized from the file (up to 512 MiB), so this only happens with very large files. It says nothing about whether the file is valid, and the DEXPI model and profile checks still run.

**Drawing renders blank or partially**
The file may reference profile symbols that are not loaded. Load the matching `DiscProfile.xml` — the file is re-parsed automatically when a profile is added.

**An item cannot be clicked in the drawing**
Something is painted over it. Select the covering object and use **⇩ Send to Back** (5.8).

**Background image does not load with the file**
The `.png` must have the same name as the `.xml` (case is ignored). With **Load Proteus XML**, Ctrl+click both files in the dialog, or validate the folder first with **Validate…** so its `.png` files can be found.

**Background image will not line up, or resets every time**
Use **⤢ Auto-fit to drawing**, then **💾 Save placement** to keep it in the PNG. Offsets are in drawing units, not pixels; **Reset fit** returns to the default placement. Only PNG can carry a saved placement.

**Excel shows garbled characters in the CSV**
Open it with **Data → From Text/CSV** in Excel and select UTF-8.
