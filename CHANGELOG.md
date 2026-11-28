# Changelog

## 1.2.1

- Package identity: the Marketplace publisher id is `ion-shield-quad`, not `ionshieldquad`, so the
  extension id is `ion-shield-quad.lilythium-mainframe-access`. Repackaged with the corrected
  publisher; no theme or setting changed.

## 1.2.0

- Square corners, where VS Code allows them. 1.148 moved its panel radii onto a setting,
  `workbench.sizeCustomizations`, and neither a colour theme nor a `cornerRadius.*` colour key
  can reach it — the first attempt proved that by leaving every variable at its default. The
  extension now contributes `configurationDefaults` for the six panel tokens
  (`activityBar`, `primarySideBar`, `secondarySideBar`, `editorArea`, `panels`, `toolsPanel`),
  which measures 0 px live. The 2–12 px widget scale (`cornerRadius.small` … `xLarge`) is not
  customisable in 1.148, so inputs, menus and tab corners keep theirs.

## 1.0.2

- Fix: the Send control was invisible in **both** states, and Stop still was. The skin's composer
  reset — written to flatten every descendant surface inside `[data-slot="composer-dock"]` — also
  stripped the one control the app paints as a filled plate (`bg-foreground text-background`), so
  what was left was an arrow already in the ground colour on the ground, and later a stop square
  (`bg-current`) with no fill at all. Primary controls are now repainted explicitly — pale plate,
  ground ink, 2 px corners — and every `bg-current` fill inside the dock is restored, which also
  brings back the dictation waveform. Measured: plate on ground 16:1, stop square on plate 16:1,
  disabled plate `rgba(92,247,155,0.10)` with an accent hairline and label-ink arrow (8.3:1).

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
