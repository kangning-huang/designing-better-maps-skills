# Projections

Every flat map distorts — area, shape, distance, or direction; you cannot preserve all of them. The right choice flows from **what the map needs to do** (which property must stay true) and **how large an extent** it covers. Choosing by habit (whatever the data shipped in, or web Mercator by default) is the most common projection error in published figures.

## The decisive rules

1. **Thematic / statistical maps must be equal-area.** Any map where the reader compares quantities across areas — choropleth, density, dot density, anything where "this region has more than that one" is the point — must use an equal-area projection. A non-equal-area projection inflates some regions and shrinks others, distorting the exact comparison the map exists to make. This single rule prevents most published-figure projection mistakes.

2. **Navigation / direction / web tiles → conformal (Mercator family).** Conformal projections preserve local angles/shape, which is why Mercator underlies web maps and rhumb-line navigation. But Mercator grossly inflates high-latitude area — never use it for area comparison (the classic "Greenland looks bigger than Africa" failure).

3. **Small extents (city, neighborhood) → a local projected CRS.** Use the local UTM zone or national grid (units in meters). Distortion across a small extent is negligible regardless of family; the reason to project is to work in real distance units and to align with other local data.

## Selection by extent and purpose

| Extent | Purpose | Reasonable choices |
|---|---|---|
| World | Thematic / area comparison | Equal-area: Mollweide, Eckert IV, Equal Earth, Hobo-Dyer |
| World | General reference / compromise | Robinson, Winkel Tripel (compromise — minimizes overall distortion, preserves none exactly) |
| World | Navigation / web tiles | Web Mercator (EPSG:3857) — not for area |
| Continent / large country | Thematic | Albers Equal-Area Conic (mid-latitudes), Lambert Azimuthal Equal-Area |
| Continent / large country | Reference, shape-faithful | Lambert Conformal Conic |
| Country (mid-latitude, E-W extent) | Either | Albers Equal-Area Conic (equal-area) or Lambert Conformal Conic (conformal) |
| Polar regions | Any | Polar Lambert Azimuthal Equal-Area / Polar Stereographic |
| City / neighborhood | Any | Local UTM zone, national/state grid (EPSG of local CRS) |

## Property cheat-sheet

- **Equal-area** (Albers, Lambert Azimuthal, Mollweide, Eckert, Equal Earth): preserves area; distorts shape. Use for quantity comparison.
- **Conformal** (Mercator, Lambert Conformal Conic, Stereographic): preserves local shape/angles; distorts area. Use for navigation, shape fidelity.
- **Equidistant**: preserves distance from one or two points/lines only. Niche (e.g. ranges from a center).
- **Compromise** (Robinson, Winkel Tripel, Natural Earth): preserves nothing exactly, looks balanced. Use for general world reference where no single property is critical — not for measurement.

## Practical notes

- **Match thematic to equal-area, reference to compromise/conformal** as a default reflex, then override only with a reason.
- **State the projection in the caption** for any published figure. Readers (and reviewers) need it to interpret area and distance.
- **Reproject before analysis when area/length is computed**, not just for display — computing area in a geographic (lat/long) CRS or in Mercator gives wrong numbers. Equal-area CRS for area stats; equidistant/local for length.
- **Center the projection on the data** (set central meridian / standard parallels to the study region) to minimize distortion where it matters.
- **Web/interactive constraint**: tile basemaps lock you to Web Mercator. If you must overlay on tiles, acknowledge the area distortion and avoid area-comparison messages, or render a static equal-area figure instead.

## Tool hooks

```python
# GeoPandas: reproject to an equal-area CRS for a thematic map
gdf = gdf.to_crs("EPSG:5070")   # Albers Equal-Area (CONUS); pick the right one per region
# common: 3035 (Europe LAEA), 6933 (World Cylindrical Equal Area), local UTM e.g. 32650
```

```r
sf::st_transform(x, crs = 5070)   # same idea in sf
```

```javascript
// GEE displays in Web Mercator by default; for area stats reproject explicitly:
var area = img.multiply(ee.Image.pixelArea()).reduceRegion({
  reducer: ee.Reducer.sum(), geometry: region, scale: 30,
  crs: 'EPSG:6933'   // equal-area for correct area accounting
});
```
