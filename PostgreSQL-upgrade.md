# PostgreSQL Major-Version Upgrade Guide

This guide describes a cautious major-version upgrade for a self-hosted OpenAFC deployment. It covers the `ratdb` and `bulk_postgres` services defined in `docker-compose.yaml`.

The repository's current database images use PostgreSQL 14; `bulk_postgres` also includes PostGIS. Before selecting a target, check the versions pinned in `ratdb/Dockerfile` and `bulk_postgres/Dockerfile`, the database client libraries used by the application, and the extensions supported by the target images. Pin the exact target image versions and digests before rehearsing.

## Plan and rehearse

PostgreSQL data directories cannot be reused across major versions. Use a logical dump and restore, or another documented PostgreSQL migration method. Do not start a newer major version against an older major version's data directory.

Before upgrading a live deployment:

1. Make an isolated clone of both databases and the deployment configuration. Keep the clone's Compose project, networks, ports, secrets, and storage isolated from other deployments.
2. Use the exact target database images and application images planned for the upgrade.
3. Rehearse a complete backup, restore, extension upgrade, application startup, and rollback from preserved old-version data.
4. Exercise the application paths that use both databases, including authentication, database migrations, and background services.
5. Record expected database versions, extension versions, roles, database names, and representative row counts before and after the rehearsal.

Do not treat a dry run as evidence that a restore or rollback works. Keep the old data directories or volumes unchanged until the new deployment has passed its acceptance checks.

## Pre-upgrade checks

- Confirm both database containers are healthy and record their exact image tags and server versions.
- Inspect `docker-compose.yaml` to identify each service's persistent storage source and destination. Confirm whether it is a host bind mount or a named volume.
- List installed extensions in every application database. Confirm each extension is available in the target image and has a supported upgrade path.
- Check for application-specific types, roles, ownership, grants, collations, and database settings that need to survive the restore.
- Confirm sufficient space for database dumps, new data directories or volumes, and rollback copies.
- Choose a maintenance window and identify all application services that can write to either database.

## Backup and cutover outline

Adapt these commands to the Compose project and storage layout in use. Validate every path and service name before running commands in a live environment.

```bash
umask 077
BACKUP_DIR="$(mktemp -d -t openafc-pg-backup.XXXXXXXX)"
chmod 700 "$BACKUP_DIR"

docker compose exec -T ratdb pg_dumpall -U postgres > "$BACKUP_DIR/ratdb.sql"
docker compose exec -T bulk_postgres pg_dumpall -U postgres > "$BACKUP_DIR/bulk_postgres.sql"
```

Verify both dump files are non-empty and readable, and preserve a separate copy of the current Compose configuration and environment settings. Use the deployment's normal secret mechanism when restoring credentials; do not place passwords in shell history or commit them to the repository.

At cutover, stop all services that write to either database and verify they have stopped. Stop each database cleanly before making a storage-level copy. Preserve the old data directories or volumes intact, then initialize the new major-version data stores using the target Compose configuration. Do not use `docker compose down -v` for this procedure.

Start the target database services and wait for readiness. Restore each dump into its corresponding database service:

```bash
docker compose exec -T ratdb psql -U postgres < "$BACKUP_DIR/ratdb.sql"
docker compose exec -T bulk_postgres psql -U postgres < "$BACKUP_DIR/bulk_postgres.sql"
```

If PostGIS is installed, verify the restored extension versions and run the upgrade procedure documented by the target PostGIS image when required. Then validate roles, ownership, grants, database migrations, and application behavior before returning writers to service.

## Post-upgrade verification

Confirm all of the following before considering the upgrade complete:

- Both database services report the intended PostgreSQL major and minor versions.
- Required extensions are installed at supported versions.
- Application roles can perform their expected reads and writes; read-only roles remain read-only.
- Database migrations completed successfully and representative application requests work.
- Background workers and scheduled services can connect to both databases.
- Logs show no restore, permission, or extension errors.
- A fresh backup of the new databases completes successfully.

## Rollback

If the upgraded deployment fails acceptance checks, stop the new application services and database containers. Restore the original Compose configuration and image tags, then restore the preserved old-version data directories or volumes to their original locations. Start the old database images only with their matching old-version data. Verify database readiness and application behavior before reopening the deployment.

Never point the old PostgreSQL image at a new-major data directory, or the new image at an old-major data directory. Keep rollback data until the new deployment and its backups have been verified.
