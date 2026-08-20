# BhoomiRakshak AI — Backend

Unified Earth Observation & Environmental Early Warning Platform API.
Implements the **Processing → AI Analytics → Output** stages of the
pipeline from the pitch deck: it turns satellite-derived signals into
risk-scored, GIS-ready JSON for the dashboard.

## Stack
- **FastAPI** + **Pydantic** — REST API and typed schemas
- Risk engine — transparent weighted scorer standing in for the
  trained **XGBoost / Random Forest** models described in the deck
  (see the docstring in `app/risk_engine.py` for how to swap in real
  model artifacts later)
- In production, `app/data.py` is replaced by real connectors to
  **ISRO Bhuvan/Bhoonidhi**, **Copernicus Sentinel**, and
  **NASA Earthdata/Landsat**, and results are persisted to
  **PostgreSQL/PostGIS** instead of computed in memory per request

## Run it

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Open http://localhost:8000/docs for interactive Swagger docs.

## The 4 pillars

| Pillar | Key signals used |
|---|---|
| Flood & Waterlogging | NDWI (water extent), 72h rainfall, built-up density |
| Landslide Risk | DEM slope, surface-change anomaly, rainfall trigger |
| Drought Stress | NDVI (vegetation), NDWI, rainfall deficit |
| Urban Heat | Land-surface temperature anomaly, built-up cover, vegetation buffer |

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/regions` | Risk profile for every monitored region (map + table) |
| GET | `/api/regions/{region_id}` | Full hazard breakdown for one region |
| POST | `/api/regions/analyze` | Recompute a region's score (optionally scoped to specific hazards) |
| GET | `/api/alerts?min_level=moderate` | Priority-action alert feed |
| GET | `/api/dashboard/summary` | Header counters (critical/high/moderate/low, active alerts) |

## Sample region IDs (mock data)
`UP-VNS-01` Varanasi · `UK-JOS-02` Joshimath · `MH-MAR-03` Marathwada ·
`DL-NCR-04` Delhi NCR · `AS-BRM-05` Brahmaputra Basin · `KL_WYD_06` Wayanad

## Notes
- Outputs are **decision-support indicators, not guaranteed
  predictions** — matches the caveat in the pitch deck.
- CORS is wide open (`*`) for local dev with the React dashboard;
  restrict `allow_origins` before deploying.
