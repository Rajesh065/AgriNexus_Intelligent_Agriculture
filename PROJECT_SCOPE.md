# AgriNexus — Product and Engineering Scope

## Problem

Farm operators often manage field records, water use, crop observations, supplies and work assignments across disconnected spreadsheets and tools. AgriNexus demonstrates a unified workspace for these workflows.

## Intended users

- Farm owner / administrator
- Agronomist
- Irrigation operator
- Inventory manager
- Field worker

## Functional domains

### Field operations
Register growing areas, assign crops, track soil type and moisture, and review health status.

### Crop health
Present health indicators and recommendations. The current implementation uses illustrative values; production deployment should ingest verified agronomic observations, satellite imagery and sensor data.

### Irrigation
Display usage and zone controls. Production deployment should connect to an authenticated device gateway and require safety interlocks.

### Inventory
Maintain stock levels and reorder thresholds for seeds, fertilizer, equipment and crop-care products.

### Workforce
Create tasks, assign owners, set due dates and update status.

### Reporting
Export field, inventory and task records as CSV files.

## Non-functional considerations for production

- Validate and authorize every server-side mutation.
- Keep an audit trail for field and inventory changes.
- Encrypt sensitive data in transit and at rest.
- Apply tenant isolation for multiple farm organizations.
- Use backups and tested recovery procedures.
- Provide accessibility labels, keyboard navigation and sufficient contrast.
- Monitor API health, ingestion lag and background job failures.
- Treat AI-generated recommendations as decision support, not autonomous instructions.

## Roadmap

1. Replace localStorage with authenticated API persistence.
2. Add PostgreSQL/PostGIS schema and migrations.
3. Add user roles and organization membership.
4. Integrate weather and commodity data from verified providers.
5. Add IoT ingestion via MQTT and device registry.
6. Add geospatial field boundaries and map layers.
7. Add satellite imagery and crop-stress model pipeline.
8. Add notifications, audit logs and scheduled reports.
9. Add automated tests, CI and deployment manifests.
