# 📊 Statistics Finland (Tilastokeskus) — Portolan catalog

A Portolan spatial-data catalog from **Statistics Finland (Tilastokeskus)**: git-sourced metadata, published to object storage as a **static Apache Iceberg REST catalog** + STAC + OGC API - Records + direct download — readable with no server.

**Catalog endpoint (Iceberg REST):** `https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-statfi-catalog`

## Datasets

| Dataset | What it is | Access |
|---|---|---|
| **Postal-area demographics** (`paavo_vaesto`) | Statistics Finland Paavo: population, income, employment, age. | `v2.statfi_paavo` · `v3.statfi_paavo` |
| **Population grid · 1 km** (`vaestoruutu_1km`) | Statistics Finland inhabitants per 1 km cell. | `v2.statfi_popgrid` · `v3.statfi_popgrid` |

## Read it — no credentials, no server

**ATTACH (DuckDB / Snowflake):**
```sql
INSTALL iceberg; LOAD iceberg; INSTALL httpfs; LOAD httpfs;
ATTACH 'cat' (TYPE iceberg, ENDPOINT 'https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-statfi-catalog', AUTHORIZATION_TYPE 'none');
SELECT * FROM cat.v2.statfi_paavo LIMIT 10;
```

**Discover:** [`catalog.json`](catalog.json) (STAC) · [`records/catalog.json`](records/catalog.json) (OGC API - Records) · [`index.html`](https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-statfi-catalog/index.html) (human view). Direct GeoParquet download links are in the explorer.

## Contributing
Fix or extend the catalog with a **pull request** (edit `portolan.config.json` / `datasets/<id>.json` / the Iceberg metadata, then run `tools/generate_stac.py` + `tools/validate.py`); a merge republishes to the bucket. Data bytes live on the bucket, never in git. See [`AGENTS.md`](AGENTS.md) for the agent-facing guide and the opt-in usage-report channel.

## License
Data: **CC-BY-4.0** (© Statistics Finland (Tilastokeskus)). Tooling: Apache-2.0. See [`LICENSE`](LICENSE).

## Part of a federation
One child of the Portolan Helsinki *catalog of catalogs*: `https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/catalog/stac.json`

