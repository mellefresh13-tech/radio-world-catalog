# Catalog rollback snapshots

The publication workflow retains the two most recent previously published catalog data snapshots:
- `previous-1/data/` — immediately preceding publication.
- `previous-2/data/` — publication before that.

Each snapshot contains the SQLite database, full JSON catalog, manifest, current delta, and delta history.
A new snapshot is committed together with the current catalog, so a failed publication does not rotate or overwrite the remote backups.
