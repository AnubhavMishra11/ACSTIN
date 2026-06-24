# NYC Voronoi Accident Prediction

Voronoi-based accident risk prediction system using Graph Attention Networks, Transformer encoders, and spatio-temporal fusion. Supports multi-city deployment via an automated pipeline.

## Project Structure

```
nyc_voronoi_project/
├── api/                    # FastAPI backend
│   ├── app.py              # Main API routes
│   ├── city_pipeline.py    # End-to-end city automation pipeline
│   ├── predictor.py        # Model inference wrapper
│   ├── automation.py       # Voronoi generation for new cities
│   ├── heatmap.py          # Heatmap data computation
│   └── live_fetcher.py     # Live weather & calendar data
├── src/                    # Core ML source package
│   ├── config.py           # Model & training configuration
│   ├── main.py             # Standalone Voronoi generation script
│   ├── data/               # Data loading & preprocessing
│   ├── features/           # Feature extraction (spatial, road, calendar, voronoi)
│   ├── model/              # Model architecture & training
│   └── reporting/          # Report generation
├── data/                   # NYC base data (geojson, csv, weather, calendar)
├── cities/                 # Per-city pipeline outputs
├── checkpoints/            # NYC model checkpoints
├── results/                # Model results & reports
├── uploads/                # User-uploaded crash CSVs
├── frontend-react/         # React frontend (Vite)
├── requirements.txt        # Python dependencies
└── .gitignore
```

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Start the API server
uvicorn api.app:app --reload --port 8000

# Start the frontend dev server
cd frontend-react && npm install && npm run dev
```

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/api/health` | GET | Health check |
| `/api/cities` | GET | List available cities |
| `/api/predict` | POST | Run prediction with custom inputs |
| `/api/live` | GET | Live weather-based prediction |
| `/api/heatmap` | GET | Risk heatmap data |
| `/api/voronoi-geojson` | GET | Voronoi cell boundaries |
| `/api/results` | GET | Model performance metrics |
| `/api/automate-full` | POST | Full pipeline for new cities |
