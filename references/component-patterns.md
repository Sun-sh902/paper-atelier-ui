# Paper Atelier Component Recipes

Reusable CSS and SVG primitives extracted from Evenly and FlowAssert. Every primitive consumes `--pa-*` tokens so both Paper (Light) and Night Ledger (Dark) work automatically.

---

## 1. Dark Carbon Anchor Slab (Evenly Bento Hero)

One high-contrast dark ink card anchoring a 3-column bento row (`grid-template-columns: 1.35fr 1fr 1fr`), decorated with concentric circle arcs and a segmented proportional strip:

```css
.pa-slab {
  position: relative;
  overflow: hidden;
  background: var(--pa-slab-bg);
  color: var(--pa-slab-ink);
  border: 1px solid var(--pa-slab-line);
  border-radius: var(--pa-radius-card);
  box-shadow: var(--pa-shadow-2);
}
.pa-slab::before,
.pa-slab::after {
  content: "";
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
}
.pa-slab::after {
  right: -46px; top: -46px; width: 170px; height: 170px;
  border: 1.5px solid color-mix(in oklab, var(--pa-verified) 65%, transparent);
  opacity: 0.45;
}
.pa-slab::before {
  right: 8px; top: -54px; width: 170px; height: 170px;
  border: 1.5px solid rgb(244 241 232 / 0.16);
  opacity: 0.6;
}
```

---

## 2. Dual-Encoded Status Glyphs (SVG, 16×16)

Always pair hue with distinct geometry:
- **Verified**: `<circle cx="8" cy="8" r="6.5" fill="currentColor" />`
- **Mismatch / Block**: `<rect x="3.2" y="3.2" width="9.6" height="9.6" rx="1.4" transform="rotate(45 8 8)" fill="currentColor" />`
- **Pending / Review**: `<circle cx="8" cy="8" r="5.9" fill="none" stroke="currentColor" stroke-width="1.7" /><path d="M8 3.6V8h4.4A4.4 4.4 0 0 0 8 3.6Z" fill="currentColor" />`
- **Unverified / Unknown**: Dashed circle (`stroke-dasharray="2.4 1.8"`) over diagonal 45° clipped hatch lines.

---

## 3. Verdict Seal vs. Demo Stamp vs. Integrity Seal

Keep the three vocabularies visually unmistakable:

```css
/* Verdict Seal: solid 1.5px stamped rectangle with state ink */
.pa-seal {
  display: inline-flex; align-items: center; gap: 7px;
  padding: 5px 11px 5px 9px; border-radius: 4px;
  border: 1.5px solid currentColor; white-space: nowrap;
  font-family: var(--pa-font-mono); font-size: 11px; font-weight: 600;
  letter-spacing: 0.09em; text-transform: uppercase;
}
.pa-seal[data-s="verified"] { color: var(--pa-verified-ink); background: var(--pa-verified-soft); }
.pa-seal[data-s="mismatch"] { color: var(--pa-mismatch-ink); background: var(--pa-mismatch-soft); }
.pa-seal[data-s="pending"]  { color: var(--pa-pending-ink);  background: var(--pa-pending-soft); }
.pa-seal[data-s="unverified"] {
  color: var(--pa-unverified-ink);
  background: var(--pa-hatch-soft), var(--pa-surface);
}

/* Access / Preview Stamp: dashed neutral register mark (never verdict color) */
.pa-stamp {
  display: inline-flex; align-items: center; gap: 6px; padding: 3px 9px;
  border: 1px dashed var(--pa-border-strong); border-radius: 999px;
  color: var(--pa-ink-2); background: var(--pa-surface);
  font-family: var(--pa-font-mono); font-size: 10.5px; letter-spacing: 0.07em; text-transform: uppercase;
}

/* Integrity Seal: double indigo border or inverted ink slab */
.pa-iseal[data-i="verified"] {
  color: var(--pa-brand-ink); background: var(--pa-surface);
  border: 3px double var(--pa-brand); border-radius: 2px;
}
.pa-iseal[data-i="failed"] {
  color: var(--pa-canvas); background: var(--pa-ink);
  border: 1.5px solid var(--pa-ink); border-radius: 2px;
}
```

---

## 4. Record / Mutant Cells Matrix

One crisp square per unit of evidence (record, mutant, test case):

```css
.pa-cells { display: flex; flex-wrap: wrap; gap: 4px; }
.pa-cell { width: 10px; height: 10px; border-radius: 2px; flex: none; }
.pa-cell[data-s="verified"]   { background: var(--pa-verified); }
.pa-cell[data-s="mismatch"]   { background: var(--pa-mismatch); }
.pa-cell[data-s="pending"]    { background: transparent; box-shadow: inset 0 0 0 1.75px var(--pa-pending); }
.pa-cell[data-s="unverified"] { background: var(--pa-hatch); box-shadow: inset 0 0 0 1px var(--pa-unverified); }
```

---

## 5. Ruled Ledger & Dotted-Baseline Form Fields

```css
.pa-ledger {
  border-top: 1.5px solid var(--pa-rule);
  border-bottom: 1.5px solid var(--pa-rule);
}
.pa-ledger > * + * { border-top: 1px solid var(--pa-border); }

.pa-field { display: grid; gap: 4px; padding: 10px 0; }
.pa-field + .pa-field { border-top: 1px solid var(--pa-border-subtle); }
.pa-field input,
.pa-field textarea {
  font-family: var(--pa-font-mono); font-size: 12.5px; color: var(--pa-ink);
  background: transparent; border: 0; border-bottom: 1px dotted var(--pa-border-strong);
  padding: 4px 0 5px; width: 100%; outline: none;
}
/* 2px solid focus avoids 1.5px subpixel rounding at 1x DPR */
.pa-field input:focus,
.pa-field textarea:focus {
  border-bottom: 2px solid var(--pa-brand);
  padding-bottom: 4px;
}
```

---

## 6. Concentric Rounded Popover Selector (Replaces Native `<select>`)

```html
<!-- Outer trigger: height 36px -> radius 18px (perfect semicircle pill) -->
<!-- Popover menu: radius 18px, padding 6px -> inner option radius 12px -->
<div class="relative">
  <button
    type="button"
    role="combobox"
    aria-expanded="true"
    aria-haspopup="listbox"
    class="inline-flex h-9 items-center justify-center gap-2 rounded-[18px] border px-4 text-center font-mono text-[12px] leading-none"
  >
    <span class="truncate">feat/branch · 76 · 03:49</span>
    <span aria-hidden="true">⌄</span>
  </button>

  <div
    role="listbox"
    class="absolute left-0 top-[calc(100%+6px)] z-50 max-h-[340px] min-w-full w-max max-w-[440px] overflow-y-auto rounded-[18px] border p-1.5"
  >
    <button role="option" aria-selected="true" class="flex w-full items-center gap-2.5 rounded-[12px] px-3 py-2 text-left font-mono text-[12px]">
      ✓ feat/branch · 76 · 03:49
    </button>
  </div>
</div>
```

---

## 7. Paper-Drafted SVG Diagrams & Dense Trend Charts

- **Graph edge labels**: Always render a canvas-tinted backing `<rect rx="4" fill="var(--pa-canvas)" opacity="0.92">` behind `<text>` and leave `>= 90px` clear horizontal corridor between columns so labels never collide with node borders.
- **Dense x-axis ticks**: When `points.length > 6`, stride labels (`Math.ceil((n - 1) / 5)` keeping first and last ticks) and give `padR >= 56px` so the rightmost label never clips.
- **Inline character diff**: Underline rather than noisy full-block fill (`border-bottom: 2px solid var(--pa-mismatch)` for removed/contradicted, `var(--pa-brand)` for source/expected).
