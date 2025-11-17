# Mapping Prejudice in Denver

This repository contains a small analysis pipeline that retrieves racially restrictive deed language for Denver (from Colorado’s open data portal), cleans the records, plots them on a Cartopy/Matplotlib map, and summarizes the answers to five research questions. The working code and virtual environment live inside the `demo/` directory.

## Repository Structure

- `demo/project_script.py` – main script; fetches/cleans the API data, renders the map, prints answers, and writes Markdown tables + `map.png`.
- `demo/README.md` – presentation-ready summary that embeds the map and lists each question with the latest answers.
- `demo/data/denver_neighborhoods.geojson` – neighborhood polygons used to spatially join deed points.
- `demo/bin`, `demo/lib`, etc. – Python virtual environment with the required packages (Cartopy, GeoPandas, Matplotlib, Requests, etc.).

## Running the Analysis

```bash
cd demo
./bin/python project_script.py
```

The script will:

1. Download records from `https://data.colorado.gov/resource/3qth-7k3v.json`.
2. Rename/clean key columns, extract lat/lon, and compute diagnostics (missing data, unique statements).
3. Plot all deed locations over filtered Denver neighborhoods (15"x15" Plate Carrée map) and save `map.png`.
4. Calculate neighborhood-level occupant concentrations (Question 2) and deed counts (Question 4), updating `demo/README.md` tables.
5. Print textual answers for Questions 1–5 in the terminal, including narrative summaries of the racialized statements and suggested contextual datasets.

If the network request fails (e.g., offline work), you can temporarily download the JSON file manually and modify `fetch_data` to read from disk until connectivity returns.

## Updating Results

Whenever you rerun `project_script.py`, remember to:

1. Check `map.png` and `demo/README.md` for changes (tables are auto-updated).
2. Review terminal output for any errors or missing-data warnings.
3. Commit the updated artifacts if you want to capture a snapshot of the latest analysis.

For questions or future enhancements (e.g., caching data, adding tests, exporting CSVs), feel free to open an issue or extend the main script.
