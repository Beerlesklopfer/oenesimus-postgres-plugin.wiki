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

`ovfs/bench/parity.sql` compares `ovfs` with Bareos' own restore query on the
benchmark catalog "pc-1m" (see [Benchmarks](Benchmarks)):

```sh
ovfs/bench/run.sh --setup
podman exec -i -u postgres postgres-dev psql -X -d ovfs_bench < ovfs/bench/parity.sql
```

Result: 1,230,502 entries from the Bareos query and from the flattened
`ovfs.tree`, and 1,230,501 rows from `ovfs.ls` over all directories (all but
the root), with no differences.

## Benchmarks

`ovfs/bench/run.sh` records the test environment (CPU, RAM, disk model, bus
and type, file system, container, PostgreSQL settings, extension build) and
measures every scenario; see [Benchmarks](Benchmarks).

`cargo pgrx test` installs a **debug build** of the extension into the same
PostgreSQL installation (65 MB instead of 0.9 MB, about 3× slower). Run
`cargo pgrx install --release` again before measuring; `run.sh` prints the
size and build time of the loaded `ovfs.so`.
