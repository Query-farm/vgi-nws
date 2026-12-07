<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-nws</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-nws/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-nws/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-nws/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-nws?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/nws/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-nws</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A TypeScript VGI worker exposing **92 SQL functions** for the US National Weather
Service and National Water Prediction Service. It covers alerts, observations,
forecasts, gridded forecast variables, text bulletins, zone boundaries, office
briefings, spatial outlooks, river conditions, geographic gauge discovery,
observed rainfall, winter impacts, model streamflow, soil moisture, rainfall
anomalies, snowpack, storm reports, tropical features, marine and space-weather feeds,
and native MRMS radar grids. No API key is required.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/nws/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'nws' AS nws (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-nws'
);

-- Read the latest observation from the three stations nearest
-- Charlottesville, ranking the point's observation stations by approximate
-- distance in kilometres
SELECT s.station_id, s.name,
  round(
    111.2 * sqrt(
      (s.latitude - 38.0293) ^ 2 + (
        (s.longitude + 78.4767) * cos(radians(38.0293))
      ) ^ 2
    ),
    1
  ) AS distance_km,
  o.observed_at, o.temperature_c, o.wind_speed_m_s
FROM nws.main.stations_at(38.0293, -78.4767) s,
     LATERAL nws.main.latest_observation(s.station_id) o
ORDER BY distance_km, s.station_id
LIMIT 3;

-- Resolve Charlottesville to the name and website of its forecast office
-- and the name of its forecast zone
SELECT p.office_id, f.name AS office_name, f.website, p.forecast_zone,
  z.name AS zone_name
FROM nws.main.point(38.0293, -78.4767) p,
     LATERAL nws.main.office(p.office_id) f,
     LATERAL nws.main.zone('forecast', p.forecast_zone) z
ORDER BY p.office_id;

-- Find the forecast office and zone serving Charlottesville, Virginia
SELECT office_id, forecast_zone, grid_x, grid_y
FROM nws.main.point(38.0293, -78.4767);
```

## Documentation

- **[Orchard: vgi-nws](https://query.farm/products/orchard/connectors/nws/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/nws/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

### Discover alert event names

```sql
SELECT event FROM nws.main.alert_types() WHERE event ILIKE '%freeze%' ORDER BY event;
SELECT event, headline, expires FROM nws.main.alerts(area := 'VA', event := 'Freeze Warning') ORDER BY sent DESC;
```

`alerts` and `alerts_at` accept the exact `event` returned by `alert_types()`;
empty text includes all types. The dictionary lists supported types, including
ones with no active alerts. `storm_reports` uses a separate event vocabulary.
