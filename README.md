# U.S. Drought Map, Week by Week --> try it in Pages

![Project screenshot](dash.png)
![Project screenshot](dash-dark.png)


An interactive viewer for the weekly [U.S. Drought Monitor](https://droughtmonitor.unl.edu/) maps into a single unified file up to mid December, 2026. One in a style consistent with the Drought Monitor itself, and one in a Google MUI inspired modern look. Drag the time slider or press Play to watch drought spread and recede across the country over the past year.

## Features

- Weekly drought map (D0–D4) for December 23, 2025 through December 15, 2026
- Time slider, play/pause and step buttons (arrow keys work too)
- Percent of the lower 48 in each drought category, with week-over-week change
- Stacked area chart of the full year; click or drag on it to jump to a week
- Two looks: **Classic** and **Dark glass**, which adds terrain shading
- Works on desktop and mobile

## Files

| File | What it is |
|---|---|
| `index.html` | The page itself |
| `drought.json` | All 52 weekly maps (simplified) and the percent-area numbers |
| `relief_overlay.jpg` | Terrain shading used in the Dark glass view |

## Data sources

- **Drought:** U.S. Drought Monitor, produced by the National Drought Mitigation Center at the University of Nebraska-Lincoln, USDA and NOAA.
- **State boundaries:** U.S. Census Bureau, via `us-atlas`.
- **Terrain:** Natural Earth shaded relief (public domain).

Percent-area figures were calculated from the map polygons over the contiguous U.S. and may differ slightly from the Drought Monitor's published statistics. Maps are simplified for fast loading, so fine detail along boundaries is smoothed.

## Updating

The Drought Monitor releases a new map every Thursday. To add newer weeks, replace `drought.json` with an updated version.
