# Upgrading from 6.x to 7.x

The upgrade to 7.x is done by the regular deployment (see [Upgrades](Upgrades) and [Deployment](Deployment)). The most important change is the **migration of the database from PostgreSQL 10 to 15**, which the deployment carries out automatically. Please read this page completely before upgrading.

## What changes with 7.0

* **PostgreSQL 15:** The database is migrated from PostgreSQL 10 to 15 and runs on port `5415` instead of `5432`. The PostgreSQL 10 packages are removed afterwards.
* **Old borrow removed:** Only the new borrow app is available, under `/borrow`. Old links to `/app/borrow` are redirected. The borrow app is now always installed and started.
* **Database cleanup:** The migrations of 7.0 drop the tables `hidden_fields`, `addresses`, `numerators` and `old_empty_contracts` and the column `inventory_pools.address_id`, and delete orphaned rows in the procurement tables (requesters, category viewers and inspectors of non-existing users).
* **Ruby 3.1** for the legacy application; it is installed on the server by the deployment.

## Requirements

* **leihs 6.9.0 or later.** The migration aborts with "Migration 636 is NOT present; upgrade Leihs to 6.9.0 or later before upgrading to 7.x" otherwise.
* **Operating system:** Debian 11 (bullseye), Ubuntu 20.04 (focal) or Ubuntu 22.04 (jammy). These are the systems supported by both 6.9 and 7.0. Upgrade the operating system only after the upgrade to 7.x (see below).
* **Disk space** for the PostgreSQL 10 cluster, a full data dump in `/tmp` and the new PostgreSQL 15 cluster at the same time, i.e. roughly three times the size of the database.
* **Internet access** of the server to `apt.postgresql.org`.
* **A git checkout** of the leihs repository with all submodules initialized on the control machine (the deployment builds its archives with `git archive`).

## Before upgrading

1. **Make a backup and copy it off the server.** The deployment does **not** back up the database before the migration (the backup step of the deployment runs after it). On 6.9.x, e.g. run the backup playbook and copy the dump from `/leihs/var/db-backups/` (`latest.pgbin`) to a safe place:

        bin/ansible-playbook -i <your-inventory> db-backup_play.yml -e db_backup_on_deploy=true

   Keep this backup until the upgrade has been verified. It can only be restored on leihs 6.x.
2. **Check whether you need data from the dropped tables** (see "What changes with 7.0"), e.g. on 6.9.x:

        SELECT count(*) FROM addresses;
        SELECT count(*) FROM hidden_fields;
        SELECT count(*) FROM numerators;
        SELECT count(*) FROM old_empty_contracts;

3. **Adjust your Ansible inventory:**
   * Remove overrides of `postgres_version` and `database.port`, if any (7.0 uses `15` and `5415`).
   * Remove the variables `LEIHS_DEPLOY_NEW_BORROW_APP`, `LEIHS_NEW_BORROW_APP_DEFAULT_TO_MOBILE`, `LEIHS_NEW_BORROW_APP_SHOW_NOTICE_IN_LEGACY` and `LEIHS_NEW_BORROW_APP_SHOW_NOTICE_IN_LEGACY_TEXTS`; they are no longer used.
4. **Plan for a long deployment.** Dump and restore of the database take time depending on its size (each step is limited to one hour). Increase timeouts of your deployment pipeline accordingly and schedule a maintenance window; leihs is stopped during the migration.

## Upgrading to 7.0.1

Upgrade to **7.0.1** first, not to 7.0.0: 7.0.0 contains a bug in the backup script (wrong database port), which is fixed in 7.0.1.

1. Check out version 7.0.1 of the leihs repository in your instance repository, including its submodules, e.g.:

        cd leihs
        git fetch --tags
        git checkout 7.0.1
        git submodule update --init --recursive

2. Run the deployment as usual, e.g. `bin/ansible-playbook -i <your-inventory> deploy_play.yml` in the `deploy` directory.

During the deployment, the following happens on the server when PostgreSQL 10 is installed:

1. It checks that leihs is at version 6.9.0 or later.
2. The leihs services are stopped.
3. The data is dumped from PostgreSQL 10 to `/tmp/leihs_pg10_data.pgbin`.
4. PostgreSQL 15 is installed on port `5415`, the database is created and the data is restored into it.
5. The PostgreSQL 10 packages are purged.
6. The deployment continues as usual: the database migrations of 7.0 are run and leihs is started.

## After the upgrade

* Check that leihs is running and that the data is complete.
* Make a new backup (`db-backup_play.yml` as above) and check that `/leihs/var/db-backups/latest.pgbin` is up to date.
* The dump `/tmp/leihs_pg10_data.pgbin` is not deleted by the deployment. Delete it once the upgrade has been verified.
* Bookmarks to the old borrow pages (other than `/app/borrow`) may no longer work. If an upstream proxy is in place, make sure it passes `/borrow` through (see [Reverse Proxy](Reverse-Proxy)).

## If the migration fails

The migration is not designed to be run again after a partial failure:

* As long as the PostgreSQL 10 packages are installed, the old data is untouched. If the migration failed after the new database had been created, drop the `leihs` database on port `5415` before running the deployment again.
* If the PostgreSQL 10 packages have already been purged, restore the backup made before the upgrade.

## Upgrading further within 7.x

**Important:** The migration from PostgreSQL 10 to 15 is only part of the deployment up to version 7.13.3. Deploying 7.14.0 or later directly on a server with PostgreSQL 10 does **not** migrate the data; it creates a new, empty database instead. Always upgrade to 7.0.1 (or any version up to 7.13.3) first.

After that, later 7.x versions can be deployed as usual. The following versions require changes to the inventory or the setup:

| Version | Change |
| --- | --- |
| 7.6.0 | The default variables of the deployment are defined in a role (`roles/defaults`) instead of `all.yml`; an inventory linking to `deploy/all.yml` must be adjusted. Debian 12 (bookworm) is supported. The configuration of the local Apache under `/etc/apache2/sites-enabled/leihs*` and `/etc/apache2/leihs` is recreated on every deployment (`reverse_proxy_clean_slate`); use the custom configuration templates instead of manual changes. |
| 7.9.0 | The variable `db_backup_nigthly_enabled` is renamed to `db_backup_nightly_enabled`. **With the old name, nightly backups are disabled.** Ubuntu 24.04 (noble) is supported. |
| 7.14.0 | The variable `database` (with `host`, `port`, `username`, `password`, `database`) is replaced by `database_host`, `database_port`, `database_username`, `database_password` and `database_name`. Debian 13 (trixie) is supported; the playbook `upgrade_bookworm_to_trixie_play.yml` upgrades a server from Debian 12 to 13 (see [Deployment](Deployment)). |
| 7.15.0 | Debian 11 (bullseye) is no longer supported. Upgrade the operating system before, e.g. to Debian 12. |

The requirements on the control machine change within 7.x as well (versions of Ansible, Python, Java etc.); see the README of the [Leihs Deploy Project](https://github.com/leihs/leihs_deploy) of the respective version. Also check the [release notes](https://github.com/leihs/leihs/releases) of each version.
