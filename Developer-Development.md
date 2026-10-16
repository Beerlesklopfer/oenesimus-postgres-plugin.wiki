Development and tests run in the container `postgres-dev` only, never on a
production Bareos server: a test can crash or exhaust the PostgreSQL backend.
The target is the newest PostgreSQL (19), not the version of a production
system.

## Container

`Containerfile` and `compose.yaml` in the repository root build the image
`localhost/postgres-mcp-dev`:

- base image `postgres:19beta4-trixie` (PostgreSQL 19rc1),
- `postgresql-server-dev-19`, `libclang-dev`, Rust (rustup, `clippy`),
- `cargo-pgrx` 0.19.3 in `/usr/local` (because `/opt/cargo` is a volume),
  initialised for PostgreSQL 19,
- OpenCode and the MCP adapter `opencode-mcp`, used by the development tooling.

The source is mounted at `/src/ovfs` (`./ovfs:/src/ovfs`). The database
listens on `127.0.0.1:15432`.

```sh
podman compose up -d --build
podman exec -it postgres-dev bash
```

## Build and install

```sh
cd /src/ovfs/ovfs
cargo pgrx install --release --pg-config /usr/lib/postgresql/19/bin/pg_config
psql -U postgres -d <catalog> -c 'DROP EXTENSION IF EXISTS ovfs; CREATE EXTENSION ovfs'
```

## Tests

```sh
cd /src/ovfs
cargo test -p ovfs-core                                    # unit tests, no database
cargo clippy --workspace --all-targets --features pg_test  # must be clean

cd /src/ovfs/ovfs
cargo pgrx test pg19 --runas postgres --pgdata /tmp/pgrx-test/data
```

`cargo pgrx test` must not run as root, hence `--runas postgres` and a data
directory the user `postgres` can write.

| Suite | What it covers |
|---|---|
| `ovfs-core` (`tree.rs`, `lstat.rs`) | LStat decoding, resolution rules (newest job, deletions, deltas, hard links, base order), depth limit, listing, JSON key order, non-UTF-8 names |
| `ovfs` (`lib.rs`, `#[pg_test]`) | SQL API against the original Bareos DDL: single job, chains, base jobs, delta parts, latest state incl. FileSet choice and volumes, `ls`, `versions`, errors |

The pg tests load `tests/fixtures/bareos-25.1.2-pre-postgresql.sql`, the
original `make_postgresql_tables` DDL of Bareos 25.1.2-pre. Its
`begin;`/`commit;` lines are removed while loading because SPI does not allow
transaction control; the file itself stays unchanged.

## Comparison with Bareos

The resolution was checked against Bareos' own restore query on a catalog of
1.25 million rows (Full of 1,050,502 entries, Incremental of 267,619 entries
with 20,000 deletions):

```sql
SELECT p.path, t.name, t.jobid, t.fileindex FROM (
  SELECT DISTINCT ON (f.name, f.pathid, f.deltaseq) f.jobid, f.fileindex, f.pathid, f.name
  FROM file f JOIN job USING (jobid) WHERE f.jobid IN (1, 2)
  ORDER BY f.name, f.pathid, f.deltaseq, jobtdate DESC) t
JOIN path p USING (pathid) WHERE t.fileindex > 0;
```

compared with the flattened `ovfs.tree(ARRAY[1,2], '/', 1000, 2000000)` and with `ovfs.ls` over
all 50,501 directories: 1,230,502 entries on both sides, no difference.

## Measuring memory

Peak memory of a call is the backend's `VmHWM`. Start the query in one
session and watch the backend from another:

```sh
psql -d <catalog> -c "SELECT count(*) FROM ovfs.ls(ARRAY[1,2], '/')" &
pid=$(psql -d <catalog> -Atc "SELECT pid FROM pg_stat_activity WHERE query LIKE '%ovfs.%' AND pid <> pg_backend_pid()")
while kill -0 "$pid" 2>/dev/null; do grep VmHWM /proc/$pid/status; sleep 0.1; done
```

About 133 MB of it are shared buffers (`shared_buffers = 128MB`), which a
plain scan of the same rows also shows.
