# AgriNexus — Intelligent Agriculture Operations Platform

A responsive agriculture operations dashboard prototype for managing fields, crop health, irrigation, inventory, workforce tasks, market signals and reports.

## Run locally

This is a dependency-free frontend demo. You do not need Node.js or a database to run it.

1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. Use the sidebar to navigate between modules.

For a local HTTP server (recommended):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Working functionality

- Hash-based navigation across all modules; direct links and browser back/forward work.
- Responsive sidebar on mobile.
- Add, edit and delete field records.
- Add, edit and delete inventory records.
- Create tasks, update task status and delete tasks.
- Search and filter field, inventory and task tables.
- Irrigation zone toggle controls (demo state).
- Preference toggles and workspace settings validation.
- CSV export for fields, inventory and tasks.
- Persistent records using browser `localStorage`.
- Resettable demo data.
- Toast feedback and confirmation prompts.

## Modules

1. Overview
2. Field operations
3. Crop health intelligence
4. Smart irrigation
5. Inventory management
6. Market intelligence
7. Tasks & workforce
8. Reports & analytics
9. Workspace settings

## Important scope notes

This is a functional frontend prototype with illustrative sample data. Weather, market prices, AI recommendations and irrigation device controls are simulated. No real sensors, external APIs, cloud database, authentication provider or AI model are connected. Do not use sample prices or recommendations for operational decisions.

## Suggested production architecture

- Next.js + TypeScript frontend
- FastAPI backend
- PostgreSQL with PostGIS for farm/field geospatial data
- Redis for background jobs and caching
- MQTT broker for IoT sensor ingestion
- OAuth2/OIDC authentication and role-based authorization
- Docker-based deployment and CI/CD
