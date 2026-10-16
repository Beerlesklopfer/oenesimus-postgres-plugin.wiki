A complete backup tree of a PC is easily several hundred MB of JSON. Building
it, sending it and parsing it into a model takes long and needs a lot of
memory on both sides. `ovfs` is therefore meant to be used lazily:

1. Load the top levels with `tree` and a small `depth`.
2. Load every further directory with `ls` when the user expands it.

```
 view expands /home/anna/      model                      catalog (ovfs)
 ───────────────────────────►  canFetchMore(index)?
                               └ node has "entries" and
                                 no "children" yet
                               fetchMore(index) ─────────► SELECT * FROM ovfs.ls(chain, '/home/anna/')
                               ◄───────────────────────── rows: name, kind, path, entries, …
                               beginInsertRows / endInsertRows
```

## 1. Fix the job chain

Determine the chain once per restore session and pass the same array to every
call. Otherwise a backup that finishes in the meantime would change the tree
while the user browses it.

```sql
SELECT ovfs.jobids_latest('pc-anna');        -- e.g. {40,41,42}
```

## 2. Load the top levels

```sql
SELECT ovfs.tree(ARRAY[40,41,42], '/', 2);
```

- Nodes with `children` are complete.
- Nodes with `entries` and without `children` are not loaded yet. `entries`
  tells the view whether to show an expand arrow (`entries > 0`) and can be
  shown as a count.

## 3. Load a directory on expand

```sql
SELECT name, name_b64, path, kind, jobid, fileindex, size, mtime, entries
FROM ovfs.ls(ARRAY[40,41,42], '/home/anna/');
```

Every directory row carries `path` (the argument for its own `ls`) and
`entries`. Files carry their restore identity (`jobid`, `fileindex`, delta
parts, `link_fileindex`).

For directories with very many files (mail directories, caches), read the
rows through a cursor and insert them into the model in batches, so the view
stays responsive:

```sql
BEGIN;
DECLARE dir CURSOR FOR SELECT * FROM ovfs.ls(ARRAY[40,41,42], '/home/anna/.cache/thumbnails/normal/');
FETCH 500 FROM dir;   -- repeat until no rows come back
CLOSE dir;
COMMIT;
```

## 4. Restore selection

The model holds the restore identity of every loaded node. A selected
directory that was never expanded is restored as a whole; the director can
resolve it with the same chain (`ls` recursively, or `tree` with a large depth
for that subtree).

## Sizes and timings

Measured on the development container (desktop CPU) with a catalog of
1.25 million rows: a Full with 1,050,502 entries and an Incremental with
267,619 entries, 20,000 of them deletions, in 50,502 directories. The peak
memory is the backend's resident memory, including about 133 MB of shared
buffers.

| Call | Result | Time | Peak memory |
|---|---|---|---|
| `tree(chain, '/', 1)` | 308 bytes | 1.6 s | 160 MB |
| `tree(chain, '/', 2)` | 83 KB | 1.6 s | 160 MB |
| `tree(chain, '/', 3)` | 8.6 MB | 1.6 s | 177 MB |
| `tree(chain, '/data/d7/', 1)` | 17 KB | 4 ms | – |
| `ls(chain, '/data/d7/s3/')` | 24 rows | 1 ms | – |
| `ls(chain, '/')` | 1 row | 1.8 s | 160 MB |
| `tree(chain, '/', 1000, 2000000)` (everything) | 176 MB | 1.9 s | 513 MB |

The time for directories near the root is spent counting `entries` over the
whole subtree; deeper directories are answered in milliseconds. A full tree
needs memory for its text twice (result and the `json` value), so on an SBC
keep `depth` small and use `ls`.
