# Paper Atelier UI — Agent Skill

An open, portable **Agent Skill** (`SKILL.md` + `references/`) that teaches AI coding agents the **"Warm Paper × Evidence Atelier"** editorial frontend design system, distilled from [evenly](https://github.com/Sun-sh902/evenly) and [FlowAssert](https://github.com/Sun-sh902/FlowAssert).

> 面向 AI 编程 Agent 的通用前端设计 Skill：提炼自 [evenly](https://github.com/Sun-sh902/evenly) 与 [FlowAssert](https://github.com/Sun-sh902/FlowAssert) 的「温润纸墨 × 证据画室」设计体系，兼容 Antigravity、Codex CLI、Claude Code、Gemini CLI 与 Cursor。

---

## Design Principles Captured

1. **Warm Paper First, Night Ledger Composed Separately**: Tactile parchment light theme (`#f3efe6` / `#fbf9f4` / `#1d1b16`) paired with an independently composed warm-graphite dark theme (`#14120e` / `#1c1915` / `#efe9dc`) — never inverted, never neon-on-black.
2. **Three-Font Editorial Division of Labor**: `Instrument Serif` for verdict headlines and hero KPIs (with metric-matched CLS-free fallbacks), `Instrument Sans` / `Geist` for interface chrome, and `IBM Plex Mono` (`tabular-nums`) for evidence, diffs, hashes, and seals.
3. **Verdict-First, Contrast-Anchored Layout**: Lead with a one-sentence conclusion + stamped Verdict Seal, anchored by a high-contrast dark carbon ink slab (`#181714`) alongside tactile warm-paper cards.
4. **Dual Encoding & 3-Vocabulary State Isolation**: Never communicate state by color alone — pair mineral inks with distinct SVG geometry (circle / diamond / quarter-ring / diagonal hatch), and strictly separate *Verdicts*, *Data Access / Demo*, and *Evidence Integrity* vocabularies.
5. **Concentric Geometry & Custom Popovers**: Enforce `outerRadius = innerRadius + padding` (`18px` outer / `6px` padding / `12px` option rows) and replace native OS `<select>` popups inside rounded triggers with accessible concentric popovers.

---

## Repository Layout

```text
paper-atelier-ui/
├── SKILL.md                         # Main skill instructions (YAML frontmatter + laws + QA checklist)
└── references/
    ├── tokens.css                   # Drop-in Paper Light & Night Ledger Dark CSS tokens + CLS font fallbacks
    └── component-patterns.md        # Reusable CSS/SVG/HTML component recipes
```

---

## Installation

Works with any tool supporting the open `SKILL.md` Agent Skills convention (no vendor-specific directives):

### Option 1 — Universal CLI (`npx skills`)
```bash
npx skills add Sun-sh902/paper-atelier-ui
```

### Option 2 — Direct Git Clone (Pick Your Agent)

```bash
# Antigravity (global)
git clone https://github.com/Sun-sh902/paper-atelier-ui.git ~/.gemini/config/skills/paper-atelier-ui

# Codex CLI / Workspace-standard .agents (global)
git clone https://github.com/Sun-sh902/paper-atelier-ui.git ~/.agents/skills/paper-atelier-ui

# Claude Code (global)
git clone https://github.com/Sun-sh902/paper-atelier-ui.git ~/.claude/skills/paper-atelier-ui

# Cursor (global)
git clone https://github.com/Sun-sh902/paper-atelier-ui.git ~/.cursor/skills/paper-atelier-ui
```

### Option 3 — Project-Scoped (Shared via Git)
```bash
git clone https://github.com/Sun-sh902/paper-atelier-ui.git .agents/skills/paper-atelier-ui
```

---

## License

[MIT](./LICENSE) © 2026 Sun Spark
