<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Bureau of Economic Analysis (BEA) Economic Accounts in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-bea/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-bea/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-bea/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-bea?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/bea/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-bea</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Query Bureau of Economic Analysis datasets from DuckDB through a Python VGI worker.
Supports national accounts, regional accounts, industry accounts, international
accounts, and other datasets returned by BEA's discovery API.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/bea/">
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

ATTACH 'bea' AS bea (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-bea@v0.2.0 vgi-bea-worker'
);

-- Show the columns datasets() returns without an API key: binding the
-- function with LIMIT 0 resolves its schema and makes no BEA API request
SELECT * FROM bea.main.datasets() LIMIT 0;

-- Discover BEA datasets
SELECT dataset_name, description
FROM bea.main.datasets()
ORDER BY dataset_name;

-- Discover dataset parameters
SELECT parameter_name, is_required, description
FROM bea.main.parameters('NIPA')
ORDER BY parameter_name;
```

## Documentation

- **[Orchard: Query Bureau of Economic Analysis (BEA) Economic Accounts](https://query.farm/products/orchard/connectors/bea/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/bea/#catalog): the full list of functions and tables with their arguments and columns.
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
