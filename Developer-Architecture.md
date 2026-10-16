## Crates

```
ovfs/                       Cargo workspace
├── ovfs-core/              catalog logic, no PostgreSQL dependency (plain cargo test)
│   └── src/
│       ├── lstat.rs        decoder for File.LStat (Bareos base64 digits)
│       └── tree.rs         resolution of job chains, TreeWriter, DirLister
├── ovfs/                   pgrx extension
│   ├── ovfs.control
│   └── src/lib.rs          SQL functions, catalog queries, cursor streaming
└── tests/fixtures/
    └── bareos-25.1.2-pre-postgresql.sql   original Bareos DDL for the pg tests
```

`ovfs-core` holds everything that can be tested without a database: decoding,
version resolution, JSON writing and listing. `ovfs` holds the SQL, the
cursor loop and the type mapping.

## Data flow

```
catalog ──SQL, sorted by path, name──► cursor (10,000 rows per fetch)
                                         │  SPI_freetuptable after each batch
                                         ▼
                                       Entry (one row)
                                         │
                                         ▼
                                       Grouper ── all rows of one (path, name) ──► Versions::resolve
                                                                                     │
                                         ┌───────────────────────────────────────────┘
                                         ▼
                              TreeWriter (tree)          DirLister (ls)
                              stack of open dirs,        children of dir,
                              JSON text buffer           counters for subdirs
                                         │                    │
                                         ▼                    ▼
                                    json (JsonText)      SETOF rows
```

### Sorted input

`ROWS_SQL` reads `File` rows of the chain plus the `File` rows that base jobs
contribute (`BaseFiles`), and sorts them by the bytes of `Path.Path`, then
`File.Name`:

- In a `C` collation database (as Bareos creates it) the filter is a range
  `path >= root AND path < upper(root)` on `path_name_idx`, and
  `ORDER BY path, name` follows byte order. The planner uses the index for
  small subtrees and a sort bounded by `work_mem` for large ones.
- In other collations the filter is `starts_with(path, root)` and the sort key
  is `textsend(path), textsend(name)` (bytea, byte order).

Byte order of paths is depth-first order: `/a/` < `/a/b/` < `/a/b/c/` <
`/a/c/`. All versions of one entry are adjacent, and a directory's own row
(`name = ''`) comes before everything else in that directory.

### Grouper and resolution

`Grouper` collects the adjacent rows of one (path, name) into `Versions` and
hands them on when the key changes. `Versions::resolve` applies the Bareos
rules (see [Bareos semantics](Developer-Bareos-Semantics)) and returns the version a
restore uses, with its delta parts, or nothing if the entry is deleted or not
restorable.

### TreeWriter

Keeps a stack of frames, one per directory from the root to the current path.
A frame's header is written only once something live is found at or below it
(`open`). Deleted subtrees therefore leave no trace and need no look-ahead.
At the depth limit a frame is not opened. Live entries below it are counted
in `entries`, and the frame is written as one node with `entries` when it is
closed.

The JSON is written directly into a byte buffer (`write_text`,
`write_number`, `write_attrs`); there is no intermediate `serde_json::Value`
tree. Strings are escaped with `serde_json::to_writer`.

### DirLister

Keeps the files of `dir` and one counter per direct subdirectory. Rows deeper
down only increment the counter of their first path component. Output: files
in input order, then the subdirectories that have an own live row or live
entries below them.

### Returning json

pgrx 0.19's `JsonString` cannot be returned from a function. `JsonText` is a
newtype that implements `IntoDatum` (text varlena with `JSONOID`), `BoxRet`
and `SqlTranslatable` (`json`). This avoids parsing the text into a value just
to return it.

## Memory

The design target is a single-board computer with 1–2 GB RAM and the catalog
of a PC backup (about a million files). The memory of a call is:

| Part | Size |
|---|---|
| cursor batch | 10,000 rows, freed after each batch |
| current entry | its versions (usually one) |
| `TreeWriter` | stack depth × frame + the JSON text |
| `DirLister` | children of `dir` |
| sort | `work_mem` (spills to disk) |

Two things had to be fixed to get there; keep them in mind when changing the
code:

- pgrx does not free `SPI_tuptable` after `SpiCursor::fetch`. Without the
  explicit `SPI_freetuptable` every batch stays in memory until
  `Spi::connect` returns.
- A `serde_json::Value` tree of a million nodes needs several times the size
  of its text. Write JSON text directly.

Measured peaks for 1.25 million catalog rows (backend `VmHWM`, including about
133 MB of shared buffers):

| Version | `ls(chain, '/')` | `tree(chain, '/', unlimited)` |
|---|---|---|
| rows in a `Vec`, tree in `BTreeMap`, `serde_json::Value` | 1.0 GB | 2.5 GB |
| sorted stream, `TreeWriter` / `DirLister` | 160 MB | 500 MB (text twice) |

## Order of children

Because the writer follows the input order, children are files first (by
name bytes), then directories (by the bytes of name + `/`). Sorting siblings
by name alone would need to hold a whole directory subtree, which defeats the
streaming. The view can sort, and `ls` can be sorted in SQL
(`ORDER BY kind, name`).
