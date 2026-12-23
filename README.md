# gis-geometry-validator

Lightweight WGS84 spatial geometry validation utilities and coordinate precision checks.

## Coordinate Precision & Validation Scope

- **Datum**: WGS84 (`EPSG:4326`) geographic coordinates (`lon` in `[-180, 180]`, `lat` in `[-90, 90]`).
- **Precision Baseline**: 6 decimal places (~0.11 m at the equator) for general parcel boundaries; 7 decimal places (~1.1 cm) for survey-grade vertices.
- **Geometry Checks**: Ring closure, self-intersection detection, and degenerate segment filtering.
