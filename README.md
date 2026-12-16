# Flights: airport route graph explorer

An interactive Dash app that turns a flight routes dataset into a graph and lets you explore it on a map. Built as a university lab (2024); the interface is in Spanish.

## What it does

- Builds an undirected graph with **NetworkX**: airports are nodes and each route is an edge weighted by its great-circle distance (haversine formula, in km).
- Draws airports and routes on an interactive **Plotly Mapbox** map.
- For a selected airport, shows its city, country and coordinates.
- Finds the **10 airports with the longest shortest paths** from the selected one (Dijkstra on distance) and draws those routes.
- Finds the path with the fewest stops between an origin and a destination airport and draws it.
- Can show every connection in the dataset at once.

## Stack

Python, pandas, NetworkX, Plotly, Dash.

## Run it

The dataset is not included. You need a CSV with one row per route and these columns:
`Source Airport Code`, `Source Airport Name`, `Source Airport City`, `Source Airport Country`, `Source Airport Latitude`, `Source Airport Longitude`, `Destination Airport Code`, `Destination Airport Latitude`, `Destination Airport Longitude`.

```bash
pip install pandas networkx plotly "dash<3"
python Laboratorio.py      # asks for the CSV path, then serves the app at http://127.0.0.1:8050
```

The script uses `app.run_server`, which Dash 3 removed, so install Dash 2 (or change it to `app.run`).

## Structure

```
Laboratorio.py   graph construction, path queries and the Dash app
LICENSE          GPL-3.0
```
