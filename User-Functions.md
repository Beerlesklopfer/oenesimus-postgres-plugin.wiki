All functions are in the schema `ovfs`, are `STABLE`, `PARALLEL SAFE` and
`SECURITY INVOKER` (see [Installation](User-Installation) for privileges).

| Function | Returns | Purpose |
|---|---|---|
| [`tree(jobid, root, depth, …)`](#tree) | `json` | tree of one job |
| [`tree(jobids, root, depth, …)`](#tree) | `json` | tree of a job chain |
| [`tree_latest(client, root, depth, …)`](#tree_latest) | `json` | tree of the client's latest state |
| [`ls(jobids, dir)`](#ls) | rows | direct children of one directory |
| [`jobids_latest(client, …)`](#jobids_latest) | `integer[]` | job chain of the client's latest state |
| [`versions(client, path, name, …)`](#versions) | rows | all versions of one file |

## Paths

- `root`, `dir` and `path` are directories in catalog form. A missing
  trailing `/` is added: `'/etc'` means `'/etc/'`. Windows paths look like
  `'C:/Users/'`.
- They are compared byte by byte with `Path.Path`. `%` and `_` have no special
  meaning.
- An empty string or a NUL character is an error (`invalid directory: ""`).

## tree

```sql
ovfs.tree(jobid   integer,   root text, depth integer, max_entries bigint DEFAULT 1000000) RETURNS json
ovfs.tree(jobids  integer[], root text, depth integer, max_entries bigint DEFAULT 1000000) RETURNS json
```

The directory tree below `root` as one JSON document, down to `depth` levels:

| `depth` | content |
|---|---|
| 0 | `root` only, with `entries` |
| 1 | `root` and its direct children |
| n | n levels below `root` |

Directories at the depth limit have no `children` but `entries`; load them
with [`ls`](#ls) when they are expanded. For a complete export pass a depth
larger than the directory depth of the backup (e.g. `1000`).

- `jobid` / `jobids`: see [Restore modes](User-Restore-Modes).
- `max_entries`: the most nodes the result may have. It protects the memory
  of the server; the catalog itself is read as a stream and costs no memory.
- Returns `NULL` if nothing live remains at or below `root`, and for `NULL`
  arguments (the function is `STRICT`).

Because `tree(integer, …)` and `tree(integer[], …)` both exist, a bare `NULL`
needs a type: `ovfs.tree(NULL::int, '/', 1)`.

### JSON format

Example (values shortened):

```json
{"name":"/data/d7/","path":"/data/d7/","type":"directory",
 "jobid":1,"fileid":9,"fileindex":9,"mode":16877,"uid":0,"gid":0,"size":0,"mtime":1700000000,
 "children":[
   {"name":"notes.txt","type":"file","jobid":2,"fileid":1210,"fileindex":201,
    "mode":33188,"uid":1000,"gid":1000,"size":4711,"mtime":1792150000},
   {"name":"s1","path":"/data/d7/s1/","type":"directory","jobid":1,"fileid":509,"fileindex":509,
    "mode":16877,"uid":0,"gid":0,"size":0,"mtime":1700000000,"entries":24}
 ]}
```

| Key | in | meaning |
|---|---|---|
| `name` | all | name; for the top node the root path |
| `name_b64` | all | only if the name is not UTF-8: the exact bytes, base64. `name` then holds a lossy readable form |
| `path` | directories | catalog path, ends with `/`; argument for `ls` |
| `path_b64` | directories | like `name_b64`, for the path |
| `type` | all | `directory`, `file`, `symlink` or `other` (devices, FIFOs, sockets) |
| `jobid`, `fileindex` | entries with a catalog row | restore identity of the version |
| `fileid` | entries with a catalog row | `File.FileId` of the version |
| `delta_seq`, `delta_parts` | delta files | sequence number and `[{"jobid","fileindex"}, …]` of the base version and earlier parts, in order |
| `mode`, `uid`, `gid`, `size`, `mtime` | entries with a catalog row | from `File.LStat`; `mode` includes the file type bits, `mtime` is Unix time |
| `link_fileindex` | hard links | FileIndex of the first copy in the same job |
| `children` | directories within the depth | child nodes |
| `entries` | directories at the depth limit | number of live entries below (files and directories with an own catalog row) |

A directory that was not backed up itself (only something below it) has no
`jobid`, `fileindex` or attributes.

Keys always come in this order, `children` last, so a client reading the text
as a stream knows a node before its children arrive.

**Order of children:** files first, sorted by the bytes of the name, then
directories, sorted by the bytes of name + `/`. This is the order of the
catalog index. It differs from plain name order only for directory names that
contain characters below `/` (space, `!`, `#`, `-`, `.` and similar):
`a.b/` comes before `a/`. Sort in the view if a different order is wanted.

## tree_latest

```sql
ovfs.tree_latest(client text, root text, depth integer,
                 fileset text DEFAULT NULL, max_entries bigint DEFAULT 1000000) RETURNS json
```

`tree(jobids_latest(client, fileset), root, depth, max_entries)` in one call.
`client` must not be `NULL`.

## ls

```sql
ovfs.ls(jobids integer[], dir text) RETURNS TABLE (
    name text, name_b64 text, path text, path_b64 text, kind text,
    jobid integer, fileid bigint, fileindex integer,
    delta_seq integer, delta_parts json,
    mode bigint, uid bigint, gid bigint, size bigint, mtime bigint,
    link_fileindex bigint, entries bigint)
```

The direct children of `dir`, one row each, in the order of `tree` (files
first, then directories). The columns are the keys of the JSON format;
`kind` is the JSON `type`. `path` and `entries` are set for directories only.
Directories with nothing live at or below them are left out.

For one job pass a one-element array: `ovfs.ls(ARRAY[42], '/etc/')`.

Memory is the children of `dir`: everything below is streamed and only
counted for `entries`.

## jobids_latest

```sql
ovfs.jobids_latest(client text, fileset text DEFAULT NULL) RETURNS integer[]
```

The job chain of the client's latest state, ordered by `JobTDate`; see
[Restore modes](User-Restore-Modes#3-the-latest-state-of-a-client). `fileset`
may be left out if the client has backups of one FileSet only. `client` must
not be `NULL`.

## versions

```sql
ovfs.versions(client text, path text, name text, copies boolean DEFAULT false) RETURNS TABLE (
    jobid integer, level text, job_type text, jobtdate bigint, starttime timestamp,
    fileid bigint, fileindex integer, delta_seq integer, md5 text,
    mode bigint, uid bigint, gid bigint, size bigint, mtime bigint,
    volumes text[], inchanger boolean)
```

Every backed-up version of the file `name` in directory `path` of `client`,
newest first (`JobTDate`, then `FileId`). `name = ''` lists the versions of the
directory itself.

- Jobs of type `B`, `A` and `a`; with `copies => true` also copy jobs (`C`).
- A version is listed only if its FileIndex lies in a `JobMedia` range, i.e.
  it is on a volume. Deletion records are therefore not listed.
- `volumes` are the volumes holding the version; `inchanger` is true if one
  of them is in a changer.

This follows `.bvfs_versions` of Bareos.

## Errors and warnings

| Message | Cause |
|---|---|
| `invalid directory: "…"` | empty path or a NUL character |
| `depth must not be negative, got …` | `depth < 0` |
| `max_entries must be positive, got …` | `max_entries < 1` |
| `the tree has more than N entries; choose a smaller depth or a deeper root` | result larger than `max_entries` |
| `jobids must not be empty` / `jobids must not contain NULL` | invalid job list |
| `job N does not exist` / `jobs [N, M] do not exist` | unknown JobIds |
| `client "…" does not exist` | unknown client |
| `client "…" has no backups` | no backup job of that client |
| `client "…" has backups of several FileSets [...]; choose one` | `fileset` needed |
| `no Full backup of client "…" with FileSet "…" found` | no Full for that FileSet |
| `no job of client "…" with FileSet "…" is on an enabled volume` | nothing restorable |
| WARNING `Full backup job N of client "…" is on no enabled volume; …` | chain without its Full, a restore would be incomplete |
| `argument 0 must not be null` | `NULL` client in `jobids_latest` / `tree_latest` |

## Known limitations

- Arguments are `text` and must be valid UTF-8. A directory whose path is not
  UTF-8 is listed (with `path_b64`) but cannot be passed to `ls` or `tree`.
- `entries` and the decision whether a directory is shown need everything
  below it. Expanding a top-level directory of a large backup therefore reads
  the whole subtree (about 1.6 s for 1.32 million catalog rows on a desktop
  CPU, see [Benchmarks](Benchmarks); slower on an SBC), even though it needs little memory.
