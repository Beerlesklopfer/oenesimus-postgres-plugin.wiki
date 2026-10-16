`ovfs` reproduces how Bareos selects files for a restore. All references are
to Bareos `WIP/25.1.2-pre`, commit
[`fc2c79b6c43e`](https://github.com/bareos/bareos/tree/fc2c79b6c43eb5752e98ebd86116593dbbbe0c68).

## Catalog conventions

| Convention | Source |
|---|---|
| `Path.Path` always ends with `/` (`/`, `/etc/`, `C:/`) | catalog convention, relied on by every path query |
| a directory's attributes are a `File` row with `Name = ''` | `core/src/dird/ua_tree.cc` `InsertTreeHandler` (`*row[1] == 0` → directory) |
| `FileIndex = 0` marks a deletion (accurate mode) | `GetFileList`: `WHERE FileIndex > 0` |
| `DeltaSeq > 0` marks a delta part | `core/src/dird/ua_tree.cc` |
| files of a base job are referenced through `BaseFiles` | `core/src/cats/dml/0034_select_recent_version_with_basejob.postgresql` |

## LStat

`File.LStat` is `struct stat` encoded by `EncodeStat`
(`core/src/lib/attribs.cc`) as space-separated numbers in Bareos' own base64
digits (`core/src/lib/base64.cc`, `ToBase64`/`FromBase64`): digits `A–Z a–z
0–9 + /`, most significant digit first, an optional leading `-`. Field order:

```
st_dev st_ino st_mode st_nlink st_uid st_gid st_rdev st_size st_blksize
st_blocks st_atime st_mtime st_ctime LinkFI st_flags data_stream
```

`ovfs-core/src/lstat.rs` decodes `mode`, `uid`, `gid`, `size`, `mtime` and
`LinkFI`.

## Resolution of a job chain

The restore tree is built by `BareosDb::GetFileList`
(`core/src/cats/sql_get.cc`) with
`select_recent_version_with_basejob_and_delta`
(`core/src/cats/dml/0035_…postgresql`) and inserted by `InsertTreeHandler`
(`core/src/dird/ua_tree.cc`). `Versions` in `ovfs-core/src/tree.rs` follows the
same steps:

1. **Rows:** `File` rows of the chain, plus `File` rows of base jobs that the
   chain references in `BaseFiles`. The latter count with the base job's
   `JobId`, `FileIndex` and `JobTDate`.
2. **Per (Name, PathId, DeltaSeq) the newest wins:** `DISTINCT ON … ORDER BY
   JobTDate DESC`. Bareos leaves ties open; `ovfs` breaks them by `JobId`,
   then by the rule of step 5, then by `FileId`, so the result is
   deterministic.
3. **Deletions drop out:** `WHERE FileIndex > 0` after step 2. A deletion that
   wins hides all older versions of that sequence number.
4. **Apply in time order:** `ORDER BY JobTDate, FileIndex`. A version with
   `DeltaSeq = 0` starts the entry. A version with `DeltaSeq = n + 1` extends
   the current version `n` (the previous one becomes a delta part,
   `TreeAddDeltaPart`). A delta part without its predecessor removes an entry
   that was just created and is skipped otherwise.
5. **Within one job** (`InsertTreeHandler`): the last copy of a file wins, but
   the first copy of a hard link (`LinkFI != 0`).

Directories go through the same resolution with their own row (`Name = ''`).
A directory is shown if its own row is live or anything below it is live.

## Latest state of a client

Bareos `restore` option 5 (`SelectBackupsBeforeDate` in
`core/src/dird/ua_restore.cc`) with `uar_last_full_no_pool`, `uar_full`,
`uar_dif` and `uar_inc` (`core/src/cats/dml/0021`–`0024`):

| Step | Query | Condition |
|---|---|---|
| last Full | `uar_last_full_no_pool` | client, FileSet name, `Level = 'F'`, `JobStatus IN ('T','W')`, `Type = 'B'`, `StartTime < now`, newest `JobTDate` |
| Full in chain | `uar_full` | only if on an enabled volume (`JobMedia` → `Media.Enabled = 1`) |
| Differential | `uar_dif` | `Level = 'D'`, `JobTDate` after the Full, on an enabled volume, newest |
| Incrementals | `uar_inc` | `Level = 'I'`, `JobTDate` after Full or Differential, on an enabled volume |

The Full anchors the chain even if it is on no enabled volume; Bareos then
restores only Differential and Incrementals. `ovfs` keeps that behaviour and
raises a WARNING.

Not implemented: the pool filter (`uar_last_full` with `pool=`), the
"before date" variant, and the hint that an Archive job (`Type = 'A'`) would
match.

FileSet choice: Bareos asks when no FileSet is given (`uar_sel_fileset`).
`ovfs` takes the FileSet if the client has backups of exactly one, otherwise
it raises an error listing them. Unlike `uar_sel_fileset`, only backup jobs
(`Type = 'B'`) are considered, so restore jobs do not add FileSets.

## Versions of a file

`.bvfs_versions` (`Bvfs::GetAllFileVersions` in `core/src/cats/bvfs.cc`,
`core/src/cats/dml/0063_bvfs_versions_6`): all `File` rows of path and name
for a client, of job types `B`, `A`, `a` (and `C` with copies), whose
FileIndex lies within a `JobMedia` range. `ovfs.versions` aggregates the
volumes per version (Bareos returns one row per volume) and sorts newest
first (Bareos: by `FileId`).

## BVFS is not used

BVFS (`.bvfs_update`, `.bvfs_lsdirs`, `.bvfs_lsfiles`) works on the cache
tables `PathHierarchy` and `PathVisibility`, which must be filled per job
before browsing. `ovfs` resolves directly from `Path` and `File` and needs no
cache. The BVFS console commands stay available in the director for Bareos
clients (WebUI); `ovfs` is the Onesimus path.
