# Finance Functions for X Core

Shared, platform-neutral resources for the Finance Functions clients, including Finance Functions for Google Sheets (FFGS), Finance Functions for Excel (FFEX), and future integrations.

## Endpoint catalog

`config/endpoints.json` is the canonical public registry of provider and project-service addresses used by the clients. Keep credentials and API keys out of this file; each client stores its own secrets in its supported secret store.

Clients should validate `schemaVersion`, fetch the catalog from the repository's `main` branch, and cache a successful copy locally. Endpoint values may be changed here without releasing a new client version when the request and response contract stays compatible.

## Consumers

- FFGS loads this catalog into Google Apps Script Properties.
- FFEX and other clients can read the same JSON and keep their own local cache.
