## Requirements

- PostgreSQL 19 holding the Bareos catalog (schema 2250, Bareos 25.1.x).
- Bareos creates the catalog database with `LC_COLLATE 'C'`. With that
  collation `ovfs` finds directories through the index `path_name_idx` and
  gets the rows already sorted. Other collations work as well but are slower:
  a prefix match and an explicit sort (see
  [Architecture](Developer-Architecture)).

## Install

The extension is built with pgrx and copied into the PostgreSQL installation
(see [Development](Developer-Development)):

```sh
cargo pgrx install --release --pg-config /usr/lib/postgresql/19/bin/pg_config
```

Then, in the catalog database:

```sql
CREATE EXTENSION ovfs;
```

`CREATE EXTENSION` needs a superuser (`superuser = true`, `trusted = false`)
because the extension loads a shared library. The functions live in the
schema `ovfs`.

To load a new build with the same version number:

```sql
DROP EXTENSION ovfs;
CREATE EXTENSION ovfs;
```

## Privileges

All functions are `SECURITY INVOKER`. They read the catalog with the privileges
of the calling role and find the tables through its `search_path`. A role gets
no access it does not already have.

| Function | needs `SELECT` on |
|---|---|
| `tree`, `ls` | `path`, `file`, `basefiles`, `job` |
| `jobids_latest` | `client`, `fileset`, `job`, `jobmedia`, `media` |
| `tree_latest` | everything `tree` and `jobids_latest` need |
| `versions` | `path`, `file`, `job`, `client`, `jobmedia`, `media` |

Example of a role that may only read restore trees:

```sql
CREATE ROLE restore_ui LOGIN;
GRANT USAGE ON SCHEMA ovfs TO restore_ui;
GRANT SELECT ON path, file, basefiles, job, client, fileset, jobmedia, media TO restore_ui;
```

A missing privilege is reported by PostgreSQL as usual:
`permission denied for table …`.
