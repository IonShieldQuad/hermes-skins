# Changelog

## 1.2.0

- Square corners, where VS Code allows them. 1.148 moved its panel radii onto a setting,
  `workbench.sizeCustomizations`, and neither a colour theme nor a `cornerRadius.*` colour key
  can reach it — the first attempt proved that by leaving every variable at its default. The
  extension now contributes `configurationDefaults` for the six panel tokens
  (`activityBar`, `primarySideBar`, `secondarySideBar`, `editorArea`, `panels`, `toolsPanel`),
  which measures 0 px live. The 2–12 px widget scale (`cornerRadius.small` … `xLarge`) is not
  customisable in 1.148, so inputs, menus and tab corners keep theirs.

## 1.0.1

- Fix: with an empty composer the Send button vanished. The app paints that control as a
  pale disc (`bg-foreground`) with a ground-coloured glyph, and dims it when disabled via
  `bg-foreground/30` — so the disc sank into the ground and the arrow, already the colour of
  the ground, had nothing to sit on (2.2:1 against its own disc). Disabled primary controls
  now carry a 16% accent tint, an accent hairline and the arrow in label ink (8.3:1). The
  enabled state is unchanged.

## 1.0.0

First public build, ported from the mainframe-access design kit (contract v2).

- One plate per tool call, file card and diff; prose stays unframed; thinking rows stay bare.
- Prompt and composer: black face, full-accent hairline, wider bloom than the plates.
- Composer aligned to the transcript column with `translate: none` and 24 px insets.
- Sidebar seam glow painted as a pseudo-element strip over the thread, 72 px falloff.
- Selected chips (clarify letters, primary buttons) get the ground colour as ink: the app
  pairs its pale `ui_primary` with white text, which is unreadable at 13 px.
- 13 px body base, Chakra Petch plus JetBrains Mono, square corners throughout.

## Unreleased

- `vscode/`: the palette packaged as a VS Code colour theme extension, so it can be found through
  Hermes' "Browse VS Code marketplace" importer. Packaged and conversion-tested; not published
  yet (needs a Marketplace publisher and token).
- VS Code theme: `statusBar.noFolderBackground` and the debugging/prominent status items are themed
  now. A single-file window otherwise shows VS Code's default purple status bar on top of the green
  palette; that was the one visible defect in a real window.
