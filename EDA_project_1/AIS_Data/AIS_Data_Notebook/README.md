# AIS Mapping Notebook

The `00_Introduction_Geopandas_shapely_folium_visualization.ipynb` notebook builds a small AIS sample in pandas, plots its positions with GeoPandas, and displays the vessels' ordered trajectories on an interactive Folium map. Run the notebook cells from top to bottom. The Folium cell displays the map in Jupyter and saves the map as `ais_vessel_trajectories.html` in the notebook's current working directory.

## Folium arguments used

- `folium.Map(location=[latitude, longitude], zoom_start=12, tiles="OpenStreetMap", control_scale=True)` sets the map center, initial zoom, tile style, and scale control.
- `folium.FeatureGroup(name=...)` groups each vessel's route so it can be toggled in the layer control.
- `folium.PolyLine(locations, color=..., weight=..., opacity=..., tooltip=...)` draws an ordered route. Folium locations use **(latitude, longitude)**.
- `folium.CircleMarker(location=..., radius=..., color=..., tooltip=...)` marks each route's start and end.
- `folium.LayerControl()` adds the route visibility control.
- `map.fit_bounds(...)` adjusts the view to include the plotted positions.
- `map.save(path)` writes the interactive map HTML; `display(map)` renders it in the notebook. The saved HTML contains the map, not a separate descriptive page.

## GeoPandas plotting

The notebook creates a GeoDataFrame from the pandas sample using Shapely `Point` objects and CRS `EPSG:4326`. `GeoDataFrame.plot(ax=..., color=..., markersize=...)` uses Matplotlib to make a **static** plot of the AIS positions. GeoPandas' `GeoDataFrame.explore(...)` can also create an interactive web map (typically backed by Folium when installed); for this example, Folium is used directly to draw time-ordered vessel routes, add start/end markers, and control map layers.

Shapely points use `(longitude, latitude)` as `(x, y)`, while Folium map locations use `[latitude, longitude]`. The trajectory code sorts each vessel's points by `BaseDateTime` before drawing the route.

## EDA project problem statement

[AIS Time Series EDA and Feature Engineering Assignment](https://docs.google.com/document/d/125yd11gZUa87InNme0VnXUWs05GLq6DbomACuomm2Fg/edit?usp=sharing)
