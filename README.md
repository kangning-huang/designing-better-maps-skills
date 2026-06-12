# Designing Better Maps — a Claude skill

A skill that guides map design from scratch using established cartographic
principles: color, projection, type, symbols, visual hierarchy, and layout. It
treats map design as a chain of dependent decisions — each one constraining the
next — and ends every session with a concrete **design spec** you can hand to
your plotting code (matplotlib, R, GEE, QGIS, ArcGIS).

It works both ways:
- **From scratch** — "make a map of X," "what colors for this data," "which projection?"
- **Critique mode** — hand it an existing map and it audits color, symbols,
  projection, hierarchy, type, and layout against the principles.

## What's inside

- `SKILL.md` — the decision chain (brief → map type → classification → color →
  symbols → projection → hierarchy → type → layout), critique mode, and the
  design-spec template.
- `references/color-schemes.md` — sequential / diverging / qualitative selection,
  colorblind-safety and grayscale checks, multivariate & ternary encoding, the
  hue-normalization magnitude trap and the **hue × opacity** fix, and a recipe for
  rendering a clean continuous RGB/ternary legend.
- `references/projections.md` — equal-area-for-thematic rule, extent/purpose
  selection table, and tool hooks.
- `references/type-and-symbols.md` — Bertin's visual variables, proportional-symbol
  scaling, type hierarchy, label placement, legibility floors.

Several techniques in here were hardened against real publication figures —
including dark-theme basemaps for luminous point data, two-channel
hue × opacity encoding for multivariate composites, and the barycentric-raster
ternary legend.

## Install

**Claude Code** — clone into your skills directory:

```bash
git clone https://github.com/kangning-huang/designing-better-maps-skills.git \
  ~/.claude/skills/designing-better-maps
```

The skill activates whenever you're making or critiquing a map. You can also copy
the folder into a project's `.claude/skills/` to scope it to one project.

## License

See [LICENSE](LICENSE).
