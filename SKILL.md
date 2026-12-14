---
name: paper-atelier-ui
description: >-
  Applies the "Warm Paper × Evidence Atelier" editorial frontend design system
  distilled from Evenly and FlowAssert. Use this skill whenever building or
  redesigning web apps, developer workbenches, verification/audit consoles,
  financial/ledger tools, or calm high-craft dashboards that should avoid
  generic neon dark templates in favor of tactile warm-paper light mode,
  separately composed warm-graphite dark mode, editorial serif headlines,
  dual-encoded status geometry, and concentric rounded controls.
---

# Paper Atelier UI Design System

An editorial, tactile frontend design system synthesizing **Evenly** (spatial rhythm, dark carbon anchor slabs, concentric pill controls, warm paper glow) and **FlowAssert "Evidence Atelier"** (verdict-first hierarchy, ink ledger rules, shape+color dual encoding, strict semantic vocabulary isolation).

Read [references/tokens.css](./references/tokens.css) for the drop-in dual-theme CSS variables and font fallbacks, and [references/component-patterns.md](./references/component-patterns.md) for exact component CSS/SVG recipes.

---

## 1. Core Design Laws

1. **Warm Paper First, Night Ledger Composed Separately**
   - Default to **Paper (Light)**: warm parchment canvas (`#f3efe6`–`#f5f3ee`), crisp near-white sheets (`#fbf9f4`/`#ffffff`), sunken wells (`#ece6d9`), carbon ink (`#1d1b16`), and a subtle top-right ambient radial light.
   - Compose **Night Ledger (Dark)** independently (`#14120e` canvas, `#1c1915` surface, `#24201b` raised, `#efe9dc` bone ink) — never programmatically invert light colors or use pure `#000000` + neon cyan/purple.
   - Support an explicit persisted light/dark toggle (`data-theme="light" | "dark"` set before first paint in `<head>`).

2. **Three-Font Editorial Division of Labor**
   - **Display / Verdict & Hero Metrics (`--font-display`)**: `Instrument Serif` (weight `400`, tight tracking `-0.02em`, `>= 20px` only) for conclusion headlines, big tabular KPI figures, and italic Roman exhibit numerals (`I, II, III...`).
   - **Interface Chrome (`--font-sans`)**: `Instrument Sans` or `Geist` for labels, buttons, body copy, and navigation.
   - **Observed Evidence (`--font-mono`)**: `IBM Plex Mono` or `Geist Mono` with `font-variant-numeric: tabular-nums` for code, IDs, timestamps, hashes, verdict seals, and uppercase micro-kickers (`10.5px`, `letter-spacing: 0.085em`).
   - Prefer self-hosted WOFF2 (`@fontsource/*`) with metric-matched `@font-face` fallbacks (`size-adjust` / `ascent-override`) to prevent layout shift (CLS).

3. **Verdict-First, Contrast-Anchored Layout**
   - Lead every workspace with a **one-sentence editorial conclusion** in Display Serif naming the contradiction or status upfront, paired with a stamped **Verdict Seal** on the right — never bury the answer inside a table.
   - Anchor the top KPI bento strip with **one Dark Carbon Ink Feature Slab** (`#181714` with subtle concentric ring arcs and a segmented proportional strip) contrasting against the warm paper cards beside it.
   - Use generous centered breathing room (`max-width: 1180px–1240px`), sticky frosted-paper topbars (`backdrop-filter: saturate(1.4) blur(14px)`), and ruled ledger lists (`1.5px solid var(--pa-rule)` top/bottom ink boundaries).

4. **Dual Encoding & Strict Vocabulary Isolation**
   - **Never encode state by color alone.** Always pair mineral ink hues with a unique geometric shape + label:
     - **Verified / Pass**: Solid circle + pine green (`#1d6b52` / `#2d6a46`)
     - **Mismatch / Block / Fail**: Solid rotated diamond + terracotta crimson (`#b8391c`)
     - **Pending / Review / Drift**: Quarter-filled ring + ochre amber (`#9c6b0c`)
     - **Unverified / Unknown**: Diagonal hatch (`135deg`) in dashed ring + neutral graphite (`#57534a`) — never reuse a failure shape for insufficient evidence.
   - **Isolate three visual vocabularies** (do not cross-pollinate their colors):
     1. *Verdicts* (solid seals + record cells + mineral state colors)
     2. *Data Access / Mode* (demo sandbox, offline, loading = neutral dashed/dotted stamps & broken tracks — zero verdict color)
     3. *Integrity / Provenance* (double-rule indigo or inverted carbon ink slab — never green/red verdict seals)

5. **Concentric Geometry & Zero Native Dropdown Leaks**
   - Respect concentric corner math: `outerRadius = innerRadius + padding` (e.g., `18px` card/popover with `6px` padding → `12px` option rows; `12px` segmented track with `3px` padding → `9px` active pill).
   - Enable progressive `@supports (corner-shape: squircle)` where appropriate, keeping `.rounded-full` circular.
   - **Never rely on native `<select>` popups inside rounded pill triggers**: Chromium/macOS draws sharp `0px` black-bordered menus and misaligns text vertically. Always build a custom rounded popover (`role="combobox"` + `role="listbox"`, matching outer radius, `w-max min-w-full` so trailing timestamps/metadata never truncate, Esc + outside-click dismiss).

---

## 2. Implementation Workflow

1. **Bootstrap Tokens First**: Copy [references/tokens.css](./references/tokens.css) into `src/styles/tokens.css`, load the three self-hosted fonts (`@fontsource/instrument-serif`, `@fontsource-variable/instrument-sans`, `@fontsource/ibm-plex-mono`), and wire `@theme inline` if using Tailwind v4.
2. **Build Core Primitives**: Implement `StatusGlyph`, `VerdictSeal`, `CarbonSlab`, `RecordCells`, `RuledLedger`, `SegmentedTabs`, `ConcentricSelect`, and `LedgerField` using [references/component-patterns.md](./references/component-patterns.md).
3. **Assemble Page Rhythm**:
   - Sticky minimal topbar (only active controls; remove decorative chrome/badges that compete with the headline).
   - Metadata breadcrumb kicker + Display Serif Verdict headline + Verdict Seal.
   - 3-column bento metrics strip (Dark Carbon Slab + Tactile Record/Mutant Cells Card + Secondary Context Card).
   - Segmented control switching split-pane ledgers, crisp paper-drafted SVG diagrams (with pill-backed edge labels and strided chart ticks), and dotted-baseline action forms.
4. **Verify Visually Before Finishing** (Mandatory Checklist):
   - Default first paint renders in Paper Light with zero flash; Dark Night Ledger toggle keeps contrast crisp on every card, table, and SVG.
   - Open every dropdown/popover and confirm matching rounded corners, perfectly centered trigger text, and zero label truncation.
   - Inspect every SVG graph/chart with dense data (20+ points / multi-edge graphs): confirm edge labels never collide with node borders and x-axis ticks stride cleanly without horizontal overlap or right-edge clipping.
   - Confirm `0` console errors, `0` failed requests, and keyboard focus rings (`--pa-ring`) remain visible on raised buttons and active tabs.

---

## 3. Anti-Patterns to Reject

- Generic pure-black/navy SaaS dashboards with glowing neon gradients or glassmorphic purple blobs.
- Status badges differentiated only by background hue with no shape or pattern distinction.
- Borrowing green/red verdict colors for "Demo Mode", "Loading", or "Connection Offline" notices.
- Native OS `<select>` menus hanging off rounded pill buttons.
- Dense 1,000-line raw tables or diffs placed above the fold instead of a Verdict headline and curated evidence hotspots.
- CJK headlines forced into ultra-thin serif weights without clean fallback hierarchy (`"Instrument Serif", "Iowan Old Style", Georgia, "Songti SC", serif`).
