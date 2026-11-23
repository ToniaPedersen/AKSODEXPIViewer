# Changelog

## 2.12

Changes from version 2.11 (commit `301c9d9` "Version 2.11"). This release brings the conceptual / graphical topology view from DEXPIViewer 2.6 to the Proteus 4.1.1 viewer, with the graphical tree linked to the drawing element by element.

### Version

- The app is versioned as **2.12** (`package.json` / `package-lock.json` 2.12.0, `README.md`, User Guide).
- `README.md` links only this changelog. The earlier changelogs stay in the repository.

### Topology tab: conceptual or graphical model

Two buttons at the top of the Topology tab, **Conceptual model** and **Graphical model**, choose which tree is shown.

- **Conceptual model** (default) is the tree as before: the plant items, organised by containment.
- **Graphical model** is a new tree of the drawing structure. A Proteus 4.1.1 file has no separate diagram part (DEXPI 2.0's `Core/Diagram.Diagram`, which DEXPIViewer uses): each item carries its own graphics. The graphical tree is therefore the file's XML nesting from `<PlantModel>`, kept only where something is drawn: symbol placements (`ComponentName` + `<Position>`), `<Label>`s with their `<Text>`s and leader `<PolyLine>`s, `<CenterLine>`s, and every element that contains one of them. `<ShapeCatalogue>` definitions are left out.

A node shows the item's label as in the conceptual tree, plus its ComponentName when that differs; a Text shows its string in quotes and a leader PolyLine "Leader line". The type badge is the XML element name, and the tooltip gives element name, ComponentName, ID and the item the node stands for. A node stands for its own item when its ID is in the conceptual tree; a segment's CenterLine stands for its CenterLine node, and a label Text for the item the label belongs to.

Search, **Expand all** / **Collapse all** and the object count work on the shown tree; each tree keeps its own expanded nodes. In the graphical tree the search also matches ComponentName and the item a node stands for.

On C01V04-VER.EX01.xml the conceptual tree has 210 objects and the graphical tree 497.

### Graphical tree linked to the drawing

Every drawn element now remembers the XML element it was drawn from, so the graphical tree and the drawing select each other:

- **Tree → drawing:** clicking a graphical node highlights exactly the graphics drawn from that element and its sub-elements, not every graphic of the item. A label `<Text>` highlights only that text; an `Equipment` its symbol, labels and nested items. The right panel shows the item the node, or its nearest enclosing element, stands for. Nodes that stand for no item (`PlantModel`, `Drawing`) are grey.
- **Drawing → tree:** clicking an element selects its item and its graphical node, expands the graphical tree down to it and scrolls it into view.
- Any other selection (validation list, right panel, conceptual tree) clears the graphical node selection; highlighting then goes by item as before. In the conceptual view highlighting is unchanged.

Profile LabelTemplate overlays are linked to the symbol placement they belong to. On C01V04-VER.EX01.xml all drawn elements are linked to their graphical node: 300 of 300 without a profile, 138 of 138 with DiscProfile.xml.

- `src/proteusParser.js`: new `buildProteusGraphicalTree()` and `findGraphicalAncestors()`; `buildProteusGraphics()` records each element's source XML element, and `parseProteusPackage()` turns it into `element.diagramNodeId` (the source reference is removed afterwards). `parseProteusPackage()` also returns `diagramTree`, `diagramFlatCount`, `diagramNodeMap` and `diagramParent`.
- `src/App.jsx`: `topologyView` and `selectedGraphNodeId` state; `TreeNode` handles graphical nodes (`data-gnode-id`, `data-sel-id`); `selectGraphNode()`, `handleGraphTreeSelect()`, `handleDrawingSelect()`, `graphHighlightNodeIds`; `SymbolGraphic` / `PrimitiveGraphic` pass the clicked element to `onSelect`; Expand all / Collapse all act on the shown tree only; the tree scrolls to the selected node with `querySelector` instead of `getElementById`.

### User Guide

`public/UserGuide.md`: version line; 1 *Introduction* (object model exploration); 4.1 *Topology tab* (Conceptual model / Graphical model buttons, new *Graphical model* subsection); 5.1 *Navigation* (Select). `public/UserGuide.html` regenerated with `scripts/build-guide.py`.

### Files changed

`package.json`, `package-lock.json`, `README.md`, `ChangeLog_2.11_to_2.12.md` (new), `public/UserGuide.md`, `public/UserGuide.html`, `src/App.jsx`, `src/proteusParser.js`.
