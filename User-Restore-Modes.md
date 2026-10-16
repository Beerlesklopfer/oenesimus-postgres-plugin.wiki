`ovfs` offers three ways to choose which backup state is shown. All three
produce the same kind of tree and directory listings; only the selection of
jobs differs.

## 1. One specific job

Exactly the entries of one job as they were saved in that job. For an
Incremental these are only the changed files.

```sql
SELECT ovfs.tree(42, '/etc/', 2);
SELECT * FROM ovfs.ls(ARRAY[42], '/etc/');
```

## 2. A given job chain

The caller (for example the director) passes the jobs, e.g. Full,
Differential and Incrementals. `ovfs` combines them into the state a restore
brings back:

- Per path and name the version of the newest job (`JobTDate`) wins. The order
  of the array does not matter.
- If a newer job recorded a deletion (`FileIndex = 0`), the entry is gone.
- Files of base jobs (`BaseFiles`) and delta parts (`DeltaSeq`) are included
  as Bareos does.

```sql
SELECT ovfs.tree(ARRAY[40, 41, 42], '/', 1);
SELECT * FROM ovfs.ls(ARRAY[40, 41, 42], '/home/');
```

## 3. The latest state of a client

The client's last Full up to now, selected as Bareos does for
`restore` → "Select the most recent backup for a client" (option 5):

1. the last Full of the FileSet (matched by name, so also across changed
   FileSet versions),
2. the last Differential after it,
3. all Incrementals after the Full or the Differential.

Only backups (`Type = 'B'`) with status `T` or `W` that started before now are
considered. Differentials and Incrementals count only if they are on an
enabled volume (`JobMedia` → `Media.Enabled = 1`).

```sql
SELECT ovfs.jobids_latest('pc-anna');                 -- e.g. {40,41,42}
SELECT ovfs.tree_latest('pc-anna', '/', 1);
SELECT * FROM ovfs.ls(ovfs.jobids_latest('pc-anna'), '/home/');
```

If the client has backups of several FileSets, name the FileSet:

```sql
SELECT ovfs.jobids_latest('pc-anna', fileset => 'LinuxAll');
```

If the Full itself is on no enabled volume, the chain consists of the
Differential and Incrementals only, as in Bareos. `ovfs` raises a WARNING
because a restore would be incomplete:

```
WARNING:  Full backup job 40 of client "pc-anna" is on no enabled volume;
          the chain [41, 42] lacks it and a restore would be incomplete
```

## Older versions of a file

All backed-up versions of one file of a client, newest first, with the
volumes that hold them:

```sql
SELECT jobid, level, starttime, size, mtime, volumes
FROM ovfs.versions('pc-anna', '/home/anna/', 'report.odt');
```

## What a restore needs

Every entry carries its restore identity:

- `jobid` and `fileindex` of the version that is restored.
- For hard links `link_fileindex`, the FileIndex of the first copy in the same
  job.
- For delta files `delta_seq` and `delta_parts`. `delta_parts` lists the base
  version and every earlier part that must be applied before this version.
- Files from a base job carry the `jobid` and `fileindex` of the base job.
