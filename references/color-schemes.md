# Color Schemes

Color is where map design most often goes wrong, because color carries two separable signals — **lightness** (reads as order/magnitude) and **hue** (reads as category/difference in kind) — and mismatching them to the data's measurement level produces a map that lies about its data. Pick the scheme *type* first from the data, then a specific palette, then verify robustness.

## Contents
1. Scheme type selection
2. Sequential schemes
3. Diverging schemes
4. Qualitative schemes
5. Number of classes
6. Colorblind-safety & grayscale legibility
7. Schemes to avoid
8. Rendering a continuous RGB / ternary legend
9. Tool hooks (matplotlib, R, GEE, D3)

---

## 1. Scheme type selection

| Data | Has meaningful midpoint? | Scheme type |
|---|---|---|
| Numeric, ordered (low→high) | No | **Sequential** |
| Numeric, ordered | Yes (change, anomaly, deviation, +/–) | **Diverging** |
| Ordinal (ranked categories) | — | Sequential (single hue) |
| Nominal (categories, no order) | — | **Qualitative** |
| Binary | — | Two well-separated hues, or sequential 2-class |

The "meaningful midpoint" test for diverging: is there a value (often zero, a mean, or a reference baseline) where the meaning flips sign — above it means one thing, below it means the opposite? Temperature anomaly, population change, election margin, log-ratio: diverging. Raw temperature, density, elevation: sequential.

---

## 2. Sequential schemes

Light = low, dark = high. Lightness does the work, so these survive grayscale and are the safest default for ordered data.

- **Single-hue** (e.g. light→dark blue): cleanest, most clearly "ordered," fewer classes distinguishable.
- **Multi-hue** (e.g. yellow→orange→red): more distinguishable classes because hue shifts alongside lightness; still monotonic in lightness so still reads as ordered.

Standard named families (used across tools): Blues, Greens, Greys, Oranges, Purples, Reds (single-hue); YlOrRd, YlGnBu, BuPu, GnBu, OrRd, PuBuGn, viridis/magma/inferno/cividis (perceptually-uniform multi-hue, excellent for continuous raster fields).

For continuous remote-sensing / climate surfaces (LST, NDVI, precipitation), prefer a **perceptually uniform** sequential map (viridis, cividis, magma) — equal data steps look like equal visual steps, unlike older ramps.

---

## 3. Diverging schemes

Two sequential ramps meeting at a light/neutral center. The center should sit at the meaningful midpoint of the data, not the middle of the value range — set the colormap's center value explicitly or the map will mislead.

Standard named families: RdBu, BrBG, PuOr, RdYlBu, PiYG, RdGy, coolwarm. For climate anomalies, RdBu (reversed: blue cool/negative, red warm/positive) matches reader expectation.

Pitfall: a diverging scheme on data with **no** real midpoint invents a false "neutral" point and splits a single gradient into two apparent regimes. Only use diverging when the midpoint means something.

---

## 4. Qualitative schemes

Distinct hues at roughly **equal lightness and saturation**, so no category looks more important or "higher" than another. For nominal data only.

Standard named families: Set1, Set2, Set3, Dark2, Paired, Tableau10, Accent.

Constraints:
- Keep to ~7–8 categories max; beyond that, hues stop being distinguishable. If you have more categories, group them, or reconsider whether a map is the right display.
- Reserve hue meaning when conventions exist (water = blue, vegetation = green, fire/heat = red) — fighting convention costs the reader effort.
- Qualitative schemes generally **fail grayscale** (equal lightness → indistinguishable in B&W). Fine for screen; for print categories that may be photocopied, add a redundant channel (pattern/texture/labels) or accept the limitation knowingly.

---

## 5. Number of classes

- Readable range: **3–7** classes for classed maps; 5 is a sound default.
- More classes = more information but less discriminable, worsening in print and grayscale.
- Single-hue sequential tolerates fewer distinct classes than multi-hue.
- For continuous/unclassed fills (common in raster work), this doesn't apply — but provide a clear continuous legend with labeled stops.

---

## 6. Colorblind-safety & grayscale legibility

Two checks every print/shared map should pass:

**Colorblind-safety** (~8% of men have red-green deficiency):
- viridis/cividis families are colorblind-safe by construction — strong defaults.
- Among diverging, BrBG, PuOr, RdBu are reasonably safe; **avoid red-green diverging (RdYlGn)** as the primary signal.
- For qualitative, prefer palettes designed for it (Tableau10, Okabe-Ito) over Set1.
- Verify by simulating deuteranopia/protanopia, or by choosing pre-vetted palettes.

**Grayscale legibility** (photocopy / B&W print / bad projector):
- Sequential and good diverging schemes pass because lightness is monotonic — the signal survives.
- Qualitative schemes fail; redundantly encode categories if grayscale survival matters.
- Quick test: convert to grayscale and check the classes are still ordered and distinct.

For publication, treat both as requirements, not nice-to-haves — reviewers and readers encounter figures in B&W and on uncalibrated screens.

---

## 7. Schemes to avoid

- **Rainbow / jet** as a sequential ramp: non-monotonic lightness creates false boundaries (sharp perceived edges where data is smooth) and hides real structure; not colorblind-safe; not grayscale-legible. Replace with viridis or a single-/multi-hue sequential.
- **Qualitative scheme for ordered data**: implies categories where there's a sequence.
- **Sequential scheme for categories**: implies an order that doesn't exist.
- **Diverging scheme with no real midpoint**: fabricates a neutral regime.
- **Saturated full-bleed fills** behind labels: kills legibility; mute or add casings.

---

## 8. Rendering a continuous RGB / ternary legend

If you do use a three-variable RGB/ternary encoding (see the multivariate decision rule in SKILL.md — usually for specialist audiences), the legend is a filled triangle whose every interior point is the barycentric mix of the three corner colours. **Do not draw it as a scatter of square markers** — that tiles poorly and looks pixelated and unprofessional, the single most common way these legends are botched.

The clean technique (the `tricolore`-package standard): build a **high-resolution RGBA raster** over the triangle's bounding box, set alpha=0 outside the triangle, and draw it with a single `imshow(interpolation="bilinear")`. matplotlib anti-aliases the alpha edge, giving a smooth triangle. Per-pixel max-normalisation (`rgb / rgb.max(axis=2)`) makes the corners pure primaries and saturates the interior — matching the usual `rgb / rgb.max()` hue-normalisation used on the map points, so legend and data share one colour logic.

```python
import numpy as np

def ternary_rgb_legend(ax, res=600, labels=("R-factor", "G-factor", "B-factor")):
    A = np.array([0.5, np.sqrt(3)/2])   # top         → channel R
    B = np.array([0.0, 0.0])            # lower-left   → channel G
    C = np.array([1.0, 0.0])            # lower-right  → channel B
    xs = np.linspace(0, 1, res); ys = np.linspace(0, np.sqrt(3)/2, res)
    X, Y = np.meshgrid(xs, ys)
    det = (B[1]-C[1])*(A[0]-C[0]) + (C[0]-B[0])*(A[1]-C[1])     # cartesian→barycentric
    a = ((B[1]-C[1])*(X-C[0]) + (C[0]-B[0])*(Y-C[1])) / det
    b = ((C[1]-A[1])*(X-C[0]) + (A[0]-C[0])*(Y-C[1])) / det
    c = 1 - a - b
    inside = (a >= 0) & (b >= 0) & (c >= 0)
    rgb = np.clip(np.dstack([a, b, c]), 0, 1)
    m = rgb.max(axis=2, keepdims=True)
    rgb = np.divide(rgb, m, out=np.zeros_like(rgb), where=m > 1e-9)  # vivid corners
    rgba = np.dstack([rgb, inside.astype(float)])                   # mask via alpha
    ax.imshow(rgba, origin="lower", extent=[0, 1, 0, np.sqrt(3)/2],
              interpolation="bilinear")
    ax.plot(*np.array([A, B, C, A]).T, color="0.35", lw=0.8)       # thin outline
    ax.text(*A, labels[0], ha="center", va="bottom", fontsize=8, fontweight="bold")
    ax.text(*B, labels[1], ha="right",  va="top",    fontsize=8, fontweight="bold")
    ax.text(*C, labels[2], ha="left",   va="top",    fontsize=8, fontweight="bold")
    ax.set_aspect("equal"); ax.axis("off")
```

Conventions: keep it a small inset (~2–2.5 in per side); fill it, don't grid it (one thin outline is enough); label each corner = 100% of that factor outside the vertex. Caveat worth knowing: raw RGB primaries are perceptually unequal (blue reads darker, green brighter), so the blue corner looks visually under-weighted — for a perceptually balanced key, mix in CIE-Lab instead, but raw RGB is publication-standard for 3-band composites. The libraries `python-ternary` / `mpltern` are built for plotting data *inside* a ternary frame, not for a continuous RGB fill — the `imshow` raster above is cleaner and fully under your control.

## 9. Tool hooks

Named palettes carry across ecosystems, so the spec is portable.

**matplotlib / seaborn**
```python
# sequential continuous (raster field)
plt.imshow(arr, cmap="viridis")          # or "cividis", "magma"
# diverging, centered on a meaningful midpoint (e.g. 0 for anomaly)
import matplotlib.colors as mcolors
norm = mcolors.TwoSlopeNorm(vmin=arr.min(), vcenter=0, vmax=arr.max())
plt.imshow(arr, cmap="RdBu_r", norm=norm)
# classed choropleth
gdf.plot(column="rate", scheme="natural_breaks", k=5, cmap="YlOrRd", legend=True)  # needs mapclassify
# qualitative
gdf.plot(column="landuse", categorical=True, cmap="tab10", legend=True)
```

**R**
```r
library(RColorBrewer)
brewer.pal(5, "YlOrRd")     # sequential
brewer.pal(7, "RdBu")       # diverging
brewer.pal(8, "Set2")       # qualitative
# or viridis:: scale_fill_viridis_c() / _d() in ggplot2
```

**Google Earth Engine (JS)**
```javascript
// continuous palette = lightest→darkest, low→high
var seq = ['fde725','5ec962','21918c','3b528b','440154'];  // viridis-like, reversed
Map.addLayer(img, {min: lo, max: hi, palette: seq}, 'field');
// diverging: build two ramps meeting at neutral; set min/max symmetric about the midpoint
var div = ['2166ac','67a9cf','d1e5f0','f7f7f7','fddbc7','ef8a62','b2182b']; // RdBu reversed
Map.addLayer(anom, {min: -m, max: m, palette: div}, 'anomaly');
```

**D3 / web**: `d3.interpolateViridis`, `d3.interpolateRdBu`, `d3.schemeTableau10`.
