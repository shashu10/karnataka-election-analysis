# How the Karnataka Map is Drawn

This project uses a combination of data preprocessing (Python) and frontend rendering (JavaScript/Plotly) to draw an interactive Karnataka map. The key feature is the "inset" map of Bangalore, which is achieved by scaling and offsetting the coordinates of Bangalore constituencies directly in the GeoJSON.

## 1. Data Preparation (GeoJSON Processing)

The map data is prepared using a Python script (seen in `Stationary/GeoJSON/geoJSON.ipynb`).

### Step 1: Source Data
The process starts with shapefiles converted to GeoJSON:
- `AC_Boundary_simplified.json`: The boundaries of all Assembly Constituencies (AC) in Karnataka.
- `BBMP.json`: A separate GeoJSON containing only the Bangalore (BBMP) region constituencies.

### Step 2: Scaling Bangalore (The "Inset" Effect)
To make the dense Bangalore constituencies visible, they are artificially magnified and moved to a side of the map (likely the Arabian Sea area or an empty corner).

The script does the following:
1.  **Calculates the center** of the BBMP region.
2.  **Scales** the coordinates relative to this center by a factor of **6.25**.
3.  **Offsets** the scaled coordinates:
    - `VERTICAL_OFFSET = 1.9` (shifts it North)
    - `HORIZONTAL_OFFSET = 0.6` (shifts it East)

This creates a "zoomed-in" version of Bangalore that sits "floating" next to the main map, but technically it is just a set of polygons in the same coordinate system, just displaced.

### Step 3: Combining and Cleaning
- The scaled BBMP features are appended to the main AC boundary features.
- Unnecessary properties are removed (keeping only `AC_CODE` and `AC_NAME`).
- Coordinate precision is reduced to 4 decimal places to minimize file size.
- The result is saved as `output.json`.

## 2. Frontend Rendering

The website uses **Plotly.js** to render the map. The logic is in `Website/js/scripts.js`.

### Step 1: Loading the Map Data
The function `loadGeoJSON()` fetches the prepared `data/output.json` file and stores it in a global variable `globalGeoJSON`. This happens once when the page loads.

### Step 2: Injecting GeoJSON
The plot data (e.g., `data/BJYmap2018.json`) contains the data to be plotted (like election results) but has a placeholder `null` for the `geojson` property.

The function `assignGeoJSON(plotData)` recursively traverses the plot configuration object. When it finds a key named `"geojson"` with a value of `null`, it assigns the `globalGeoJSON` object to it.

```javascript
if (key === "geojson" && data[key] === null) {
  data[key] = globalGeoJSON; // Assign global GeoJSON data
}
```

### Step 3: Plotting
Finally, `loadMapPlot` calls `Plotly.newPlot` with the modified data. Since the GeoJSON contains both the regular Karnataka map and the magnified/displaced Bangalore polygons, Plotly renders them together. The displacement done in Python ensures they don't overlap with the rest of the state.

## Summary

1.  **Python**: Takes standard map data -> Magnifies Bangalore -> Moves it -> Saves as `output.json`.
2.  **JavaScript**: Loads `output.json` -> Injects it into Plotly charts -> Renders the map.

This approach avoids the need for complex multi-view or subplot logic in the frontend; it essentially "hacks" the geography to present a better visualization.
