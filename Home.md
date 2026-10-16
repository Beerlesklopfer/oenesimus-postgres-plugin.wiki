# OVFS Wiki

`ovfs` is a PostgreSQL extension for the Bareos catalog. It provides the
directory structure of backed-up jobs for restores: as a JSON tree of a chosen
depth, and as directory listings for loading a tree model on demand. It reads
the catalog unchanged (Bareos schema 2250) and needs no cache tables such as
BVFS (`PathHierarchy`, `PathVisibility`).

The extension is built for small machines: the catalog may run on a
single-board computer with 1–2 GB RAM. The memory of a call does not grow with
the size of the backup, only with the size of the result.

## User documentation

- [Installation and privileges](User-Installation)
- [Restore modes: one job, a job chain, the latest state](User-Restore-Modes)
- [Function reference](User-Functions)
- [Filling a tree model (MVC)](User-Tree-Model)

## Developer documentation

- [Architecture](Developer-Architecture)
- [Bareos semantics and sources](Developer-Bareos-Semantics)
- [Development environment, build and tests](Developer-Development)
- [Benchmarks: test catalog, environment, results](Benchmarks)

## Versions

| | |
|---|---|
| PostgreSQL | 19 (tested with 19rc1, image `postgres:19beta4-trixie`) |
| Bareos | 25.1.2-pre (`WIP/25.1.2-pre`, commit `fc2c79b6c43e`, catalog schema 2250) |
| pgrx | 0.19.3 |
| Extension | `ovfs` 0.1.0, schema `ovfs` |
