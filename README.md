# Site_View: Smart Farm Manager (Gestor Agrícola Inteligente)

**English** | [Português](README.pt-BR.md)

<img src="Logo_Gestor.png" alt="Gestor Agrícola Inteligente logo" width="160">

A single-file Streamlit app for recording field-level crop data and reviewing it as tables, charts and an interactive map. Each record covers the crop, soil, cover crop, irrigation, cost, yield, a photo and the field's boundaries, and everything is stored in SQLite.

> **Status:** prototype built in August 2025. The user interface is in Portuguese.

## Overview

You pick one of 100 predefined fields ("Talhão 1" to "Talhão 100") and save a record for a given date and season (A or B). Saving the same field, date and season again updates the existing record (an upsert on that key). The app reads all records back into a history table, comparison charts, a per-field view and a map.

## Key features

The app has five tabs:

- **Edit field.** Enter:
  - the date and season
  - the crop (soybean, corn, cotton or none)
  - the soil texture (sand, silt or clay)
  - the cover crop (nine options, including brachiaria, millet and crotalaria)
  - an irrigation toggle with hourly flow (m³/h) and daily volume (labelled "ml" in the UI)
  - the production cost (R$/ha) and yield (bags/ha)
  - the southwest and northeast corner coordinates
  - a JPG/PNG photo
- **Overview.** The full history table.
- **Comparative analysis.** Bar charts of yield and production cost by crop and season, using the latest record for each field and season.
- **Field view.** The field's latest record, with metrics, irrigation and soil details, and the stored photo.
- **Map.** A Folium map with one rectangle per field, built from its two corners. Fields are colored by crop and have pop-ups. You can switch between OpenStreetMap and satellite base layers.

## Tech stack

Python · Streamlit · SQLite (`sqlite3`) · pandas · Plotly Express · Folium + streamlit-folium · Pillow

## Project structure

```
Site_View/
├── app.py            # the whole app: database helpers, sidebar, five tabs
├── Logo_Gestor.png   # logo
└── requirements.txt
```

On first run, the app creates the database file `fazenda_final.db` in the working directory. It is not committed.

## Getting started

Use **Python 3.11 or earlier.** The pinned `pandas==2.0.3` publishes wheels only for CPython 3.8–3.11.

```bash
git clone https://github.com/anielloheronville/Site_View.git
cd Site_View
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
```

Before you install, edit `requirements.txt` and replace `streamlit==1.30.0` with a 1.40 or later release. The code calls `st.image(..., use_container_width=True)`, a parameter that Streamlit 1.30.0 does not have, so the pinned version fails when it renders the sidebar. Then run:

```bash
pip install -r requirements.txt
streamlit run app.py               # http://localhost:8501
```

No environment variables or API keys are needed.

## Data

- **No bundled data.** Everything is entered by the user and stored locally in `fazenda_final.db`, with photos saved as BLOBs.
- **Base maps.** OpenStreetMap tiles (© OpenStreetMap contributors, ODbL) and Google satellite tiles requested directly from a tile URL.

## Known limitations

Each item notes what it would take to fix it.

- **Dependency pins conflict with the code.** Streamlit needs to be 1.40 or later, and `pandas==2.0.3` limits Python to 3.11. Fix: refresh the pins together and test them.
- **Broken sidebar logo.** The sidebar loads `Logo_Gestor.jpg` from GitHub, but the committed file is `Logo_Gestor.png`. Fix: load the local file instead.
- **"Average" charts are not averages.** The comparison charts pass raw rows to `px.bar` without aggregating them. Fix: aggregate with `groupby(...).mean()` first.
- **Single-user scope.**
  - The field list is fixed at 100 names.
  - There is no farm or field management and no authentication.
  - Data lives in one local SQLite file.

  Fix: farm/field CRUD, user accounts and a hosted database (for example, PostgreSQL/PostGIS).
- **Simple geometry.** Each field is a latitude/longitude rectangle defined by two corners, and coordinates of 0.0 count as "not set". Fix: polygon boundaries (GeoJSON or shapefile import).
- **Photo storage.** Images are stored inside the database, which makes it grow quickly. Fix: object storage, with only the paths kept in the database.
- **Satellite tiles.** The map calls Google's tile endpoint directly. Fix: a licensed imagery provider for production use.

## Next steps

- Update the pins, fix the logo path and aggregate the comparison charts.
- Add polygon boundaries, CSV export and a multi-user database.

## See also

[Gestor_Agronomico](https://github.com/anielloheronville/Gestor_Agronomico), a later farm-analytics prototype by the same author.
