# Construction Takeoff AI — Starter Kit

**Date:** 2025-08-29

This starter kit gives you a working scaffold for an app that ingests plan sheets (PDF), runs AI-assisted detection on symbols/lines/rooms, lets a human calibrate/approve, and exports quantities mapped to your cost items (CSI).

## What you get

- **FastAPI backend** with endpoints to create a project, upload plans, run processing, and export takeoffs.
- Modular processors for **PDF ingest**, **computer vision detection**, and **quantity math**.
- A tiny **estimate assembler** that maps detected quantities to unit-cost items via `assemblies.yaml`.
- **Postman collection** to poke the API.
- **Docker compose** (optional) for quick local spin-up.
- Clear setup steps and TODOs to adapt for your trade mix (drywall, HVAC, electrical, GC).

> Real-world accuracy requires a review loop. This design is “AI-suggest + human-approve,” not 100% unsupervised magic.

## Architecture (MVP)

```
Client (simple HTML/your future UI)
   ↓ upload PDF(s)
FastAPI (/backend)
   ├── /processors/pdf_ingest.py   # extract vectors/text, detect page scale
   ├── /processors/cv_detect.py    # YOLO/Mask-based symbol/room detection (pluggable)
   ├── /processors/quantity.py     # lengths, areas, counts, scaling
   ├── /estimating/assembler.py    # maps quantities → assemblies → cost lines
   └── /data                       # plans, intermediates, outputs
Workers (optional later: Celery/Redis) for heavy CPU jobs
Storage: local fs (S3 in prod), Postgres (in prod), Redis queue (in prod)
```

## Quick start

1) **Install Python 3.10+** and (optionally) Docker.
2) `cd backend && python -m venv .venv && source .venv/bin/activate`
3) `pip install -r requirements.txt`
4) `uvicorn main:app --reload`
5) Import `postman_collection.json` into Postman and try:
   - `POST /projects` → create a project
   - `POST /projects/{id}/plans` (form-data file upload)
   - `POST /projects/{id}/process?detect=rooms,doors,walls` → run pipeline
   - `GET  /projects/{id}/takeoff` → quantities by layer + assemblies
   - `GET  /projects/{id}/estimate` → simple rolled-up estimate

### Optional: Docker

```
docker compose up --build
```

## Scaling & calibration

- If the sheet declares scale in the title block, we parse it; otherwise we require **two-click calibration** (known distance between two points).
- PDF vector paths are preferred. If the plan is rasterized, we fall back to CV + OCR.
- DWG/DXF ingestion can be added later (e.g., via `ezdxf`).

## Training your detectors

- Place your labeled data under `ml/data/` (YOLO format is supported).
- Update `ml/yolo.yaml` and `processors/cv_detect.py` to point to your model weights.
- Start with symbols you care about (e.g., doors, windows, receptacles, fixtures, diffusers).
- Add semantic segmentation for walls/rooms if you need automatic areas/lengths from raster pages.

## Estimating logic (assemblies)

`backend/estimating/assemblies.yaml` maps detected items to unit costs. Examples include:
- **09 29 00 Gypsum Board**: linear feet of wall and height → SF gypsum; fasteners, mud/tape, labor.
- **26 50 00 Lighting**: counts and fixture types → material + labor.
- **23 00 00 HVAC**: RTU counts/tonnage (manual entry or AI extracted) → rigging, curbs, ductwork per SF, controls.

You can wire this to your own cost database or Procore/PlanSwift exports later.

## Roadmap

- Review UI (React/Next.js) with: scale calibrator, sheet navigator, layer toggles, “approve/edit” for each quantity.
- DXF/DWG native path; Plan room polygonizer with room labels via OCR.
- Vendor quotes and regional cost multipliers.
- Export to Excel/CSV/Procore/PlanSwift/STACK.

## Disclaimer

Blueprints vary wildly. Always include a human approval step before sending numbers to clients.
