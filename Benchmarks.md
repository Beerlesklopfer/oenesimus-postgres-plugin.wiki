All figures on this page come from one reproducible setup: the catalog of
`ovfs/bench/generate.sql`, measured with `ovfs/bench/run.sh`, checked with
`ovfs/bench/parity.sql`. Run them yourself to get figures for another
machine, for example the target SBC.

```sh
ovfs/bench/run.sh --setup      # create database ovfs_bench, load DDL and data
ovfs/bench/run.sh              # warm runs
ovfs/bench/run.sh --cold       # cold runs (needs sudo to drop the page cache)
podman exec -i -u postgres postgres-dev psql -X -d ovfs_bench < ovfs/bench/parity.sql
```

## Test catalog "pc-1m"

The size of a PC backup, about a million files. The data is deterministic
(`generate.sql`, no random values). The database is created like Bareos
creates its catalog: `ENCODING 'SQL_ASCII' LC_COLLATE 'C' LC_CTYPE 'C'`. The
schema is the original Bareos 25.1.2-pre DDL (catalog version 2250).

```mermaid
flowchart LR
    Root["/"] --> Data["/data/"]
    Data --> D1["/data/d1/ … /data/d500/<br/>500 directories"]
    D1 --> S["/data/dN/s1/ … /data/dN/s100/<br/>50,000 leaf directories"]
    S --> F["file-1.dat … file-20.dat (Full)<br/>inc-1.dat … inc-4.dat (Incremental)"]
```

| | |
|---|---|
| client / FileSet / volume | `fd1` / `LinuxAll` / `Full-0001` (enabled, both jobs on it) |
| directories | 50,502: `/`, `/data/`, 500 × `/data/dN/`, 50,000 × `/data/dN/sM/` |
| job 1, Full, 2026-10-09 00:00 UTC | 50,502 directory rows + 20 files per leaf = **1,050,502 rows** |
| job 2, Incremental, 2026-10-10 00:00 UTC | 4 new files per leaf (200,000), `file-1.dat` changed in every leaf (50,000), `file-2.dat` deleted in the leaves of `d1`–`d200` (20,000 rows with FileIndex 0) = **270,000 rows** |
| catalog | 1,320,502 `File` rows, 50,502 `Path` rows, 265 MB database |
| chain 1 + 2 | 1,230,502 live entries |
| LStat | directories mode `040755`, files mode `0100644`, size 4711, mtime 1700000000 |

## Test environment

Recorded by `run.sh` on 2026-10-16:

| | |
|---|---|
| CPU | AMD Ryzen 9 9950X 16-Core Processor, 16 cores / 32 threads, up to 5.75 GHz |
| RAM | 62.2 GiB; module type and speed not recorded (`dmidecode` needs root) |
| disk holding the database | WDC WD20EZRZ-00Z5HB0, 2 TB, rotating (HDD), bus SATA, link 6.0 Gbps |
| file system | btrfs on `/dev/sdb1`, single device, subvolume `/@podman`, `noatime`, `space_cache=v2`; volume directory with btrfs compression attribute (`c`) |
| I/O scheduler | `mq-deadline` |
| OS | Debian 13, kernel 6.12.111+deb13-amd64 |
| container | podman 5.4.2, rootless, no memory or CPU limit |
| PostgreSQL | 19rc1 (Debian 19~rc1-1.pgdg13+1), image `postgres:19beta4-trixie` |
| PostgreSQL settings | `shared_buffers = 128MB`, `work_mem = 4MB`, `effective_cache_size = 4GB`, `max_parallel_workers_per_gather = 2`, `random_page_cost = 4`, `jit = off` (image defaults) |
| extension | `ovfs.so` release build (906,304 bytes), pgrx 0.19.3 |

## Method

- **Warm runs:** one unmeasured warm-up, then 5 measured runs per scenario,
  each in a new `psql` session (new backend). The table shows the median time.
  With 62 GiB RAM the whole 265 MB database is in the operating system's page
  cache after the warm-up, so **the HDD is not read during warm runs**. The
  figures show CPU and memory cost, not disk speed.
- **Time:** `psql \timing` of the query, i.e. execution in the backend
  including sending the result to `psql` in the same container.
- **Peak RSS (VmHWM):** high-water mark of the backend's resident memory. It
  includes shared memory pages the backend touched (shared buffers, up to
  128 MB), so it is not the memory `ovfs` allocates.
- **Peak private (RssAnon):** the backend's private memory, sampled every
  20 ms. This is what `ovfs` and the executor allocate.
- **Cold runs** (`--cold`: restart PostgreSQL, `sync`, drop the page cache
  before each scenario) were not measured yet: dropping the page cache needs
  root. They are what shows the effect of the HDD.

## Results (warm)

| Scenario | Result | Time (median of 5) | Peak RSS (VmHWM) | Peak private (RssAnon) |
|---|---|---|---|---|
| `tree(ARRAY[1,2], '/', 1)` | 308 bytes | 1575.6 ms | 156 MB | 11 MB |
| `tree(ARRAY[1,2], '/', 2)` | 83,379 bytes | 1570.6 ms | 156 MB | 11 MB |
| `tree(ARRAY[1,2], '/', 3)` | 8,643,591 bytes | 1587.1 ms | 172 MB | 20 MB |
| `tree(ARRAY[1,2], '/data/d7/', 1)` | 17,027 bytes | 8.1 ms | 124 MB | 3 MB |
| `tree(ARRAY[1,2], '/', 1000, 2000000)` (everything) | 175,657,990 bytes | 1900.8 ms | 653 MB | 491 MB |
| `tree_latest('fd1', '/', 2)` | 83,379 bytes | 1571.2 ms | 156 MB | 11 MB |
| `ls(ARRAY[1,2], '/')` | 1 row | 1608.3 ms | 156 MB | 11 MB |
| `ls(ARRAY[1,2], '/data/')` | 500 rows | 1603.7 ms | 156 MB | 11 MB |
| `ls(ARRAY[1,2], '/data/d7/s3/')` | 23 rows | 2.1 ms | 29 MB | 4 MB |
| `jobids_latest('fd1')` | 2 jobs | 1.7 ms | 25 MB | 4 MB |
| `versions('fd1', '/data/d7/s3/', 'file-1.dat')` | 2 versions | 2.2 ms | 27 MB | 3 MB |

Reading the results:

- Calls near the root take about 1.6 s whatever their depth: counting
  `entries` reads all 1.32 million rows below. Their private memory stays at
  11 MB.
- Calls on deeper directories take milliseconds.
- Only the complete tree needs memory in proportion to the backup, for its
  176 MB of text (held twice: buffer and `json` value).

## Correctness on this catalog

`parity.sql` compares `ovfs` with Bareos' own restore query
(`select_recent_version_with_basejob_and_delta`, then `FileIndex > 0`):

| Check | Result |
|---|---|
| Bareos query | 1,230,502 entries |
| `tree(ARRAY[1,2], '/', 1000, 2000000)`, flattened | 1,230,502 entries, 0 differences |
| `ls` over all 50,501 directories | 1,230,501 rows (all but the root), 0 file differences |
