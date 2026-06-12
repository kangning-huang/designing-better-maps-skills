# Type & Symbols

Symbols encode the data; type names the places and tells the reader how to read it. Both are governed by one idea: **match the visual variable to the data's measurement level**, and build a clear hierarchy so the eye knows what matters.

## Contents
1. Visual variables (Bertin)
2. Symbol design by geometry
3. Proportional symbol scaling
4. Type hierarchy
5. Label placement conventions
6. Legibility floors & casings

---

## 1. Visual variables

Each visual variable communicates a different *kind* of relationship. Using the wrong one makes the reader work or misleads them.

| Visual variable | Reads as | Best for |
|---|---|---|
| **Size** | "how much" — magnitude | Quantity, count, magnitude (proportional symbols) |
| **Lightness / value** | order, "more/less" | Ordered numeric (choropleth), ordinal |
| **Hue** | "different kind" — category | Nominal categories |
| **Saturation** | secondary order/intensity | Emphasis, intensity (use sparingly) |
| **Shape** | category (point data) | Nominal point types |
| **Orientation** | category / direction | Direction, secondary category |
| **Texture / spacing** | order or category | Redundant channel (esp. for grayscale) |

Key consequences:
- Encode **magnitude** with size or lightness, never hue alone — hue has no inherent order.
- Encode **category** with hue or shape, never lightness/size — those imply ranking.
- When a map must survive grayscale, carry the signal on **lightness or texture**, since hue collapses.

---

## 2. Symbol design by geometry

**Points** — vary by size (quantity) or hue/shape (category). Keep symbol set small and distinct. For dense point data consider transparency, clustering, or dot density instead of overlapping markers.

**Lines** — vary by width (magnitude/importance: rivers thicken downstream, roads by class), value/lightness (order), hue/dash (category). Establish a width hierarchy so primary features read above secondary ones.

**Areas** — vary by fill lightness (choropleth) or hue (category). Keep boundaries quiet — thin, low-contrast strokes — unless the boundary itself is the message; heavy outlines fight the fill and fragment the map.

---

## 3. Proportional symbol scaling

Scale by **area, not radius**. If you map a value to the radius linearly, a value twice as large draws a circle four times the area, badly overstating it. Map value to area (radius ∝ √value), or use perceptual scaling (apparent-magnitude / Flannery) which slightly over-sizes large symbols to counter the human tendency to underestimate big circles.

In the legend, show a few representative values (small/medium/large) with their actual symbol sizes — nested or stacked circles — so readers can calibrate.

```python
# matplotlib: size ∝ value (area), so radius ∝ sqrt(value)
sizes = k * df["value"]           # marker 's' is area in points^2 → linear in value is correct
plt.scatter(x, y, s=sizes)
```

---

## 4. Type hierarchy

Type should have a clear, **limited** hierarchy so importance is legible at a glance:

- Few levels, strong steps: e.g. title > major-region labels > feature labels > minor annotation. If two levels look similar, the hierarchy isn't doing its job — increase the contrast (size/weight) or merge them.
- **One or two type families** maximum. A common pairing is one sans-serif (labels, clean at small sizes) and one serif (titles, or water features by convention). One family with weight/style variation is also clean.
- Use **weight, size, case, and style** (italic) to separate levels — not many fonts.

---

## 5. Label placement conventions

Readers carry expectations from generations of maps; meeting them reduces effort:

- **Italics for water / hydrography** (oceans, rivers, lakes) — a near-universal convention.
- **Point labels**: default to upper-right of the point; if blocked, try the other quadrants in a standard priority (upper-right → lower-right → upper-left → lower-left). Keep the label clearly nearer its own point than any other.
- **Linear features**: labels follow the line, curved along it, placed where the line is straightest; repeat on long features.
- **Area features**: label centered within the area, may be spaced/letter-tracked to span it; curve to follow the area's shape if elongated.
- **Avoid**: labels crossing feature boundaries, labels overlapping other labels, labels upside-down or steeply rotated, labels detached so far the reader can't pair them.
- Resolve collisions by moving, prioritizing (label important features first), or dropping low-priority labels — clutter costs more than completeness.

---

## 6. Legibility floors & casings

- **Minimum size**: set a real floor for the medium. Print at journal column width punishes tiny type — labels below ~6–7 pt vanish. Screen/slide can go a touch smaller relative to canvas but still needs a floor. When in doubt, larger.
- **Halos / casings**: when labels sit on busy or dark fill, add a thin light halo (or dark halo on light fill) to lift them off the background. Keep it subtle — a thick halo looks crude and eats the map. Same for line casings (a contrasting outline on roads) to separate them from fill.
- **Contrast**: ensure text-to-background contrast survives the worst viewing case (B&W print, projector). Dark text on light fill is safest; reserve light-on-dark for deliberate emphasis with enough contrast.
- **Don't over-label**: every label competes for attention. Label what serves the message; let the basemap carry the rest or leave it implied.
