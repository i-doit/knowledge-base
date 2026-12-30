---
title: Migration from XAMPP to the i-doit Windows Installer
description: "This article describes how to migrate an i-doit installation running under XAMPP on Windows to a Windows Server set up with the i-doit Windows Installer."
icon: material/microsoft-windows
status:
lang: en
---

# Migration from XAMPP to the i-doit Windows Installer

This article describes how to migrate an i-doit installation running under [XAMPP](../installation/manual-installation/microsoft-windows-server/idoit-via-XAMPP.md) on Windows to a Windows Server set up with the [i-doit Windows Installer](../installation/manual-installation/microsoft-windows-server/index.md).
The procedure is the same as for the [migration from Linux to Windows](migration-linux-to-windows.md): the i-doit directory and the two databases are exported from the old system and imported on the new one.
The Windows Installer replaces the XAMPP stack, so you no longer maintain Apache, PHP and MariaDB yourself.

## Preparations and Assumptions

!!! warning "Both systems must be on the same i-doit version!"
    The Windows Installer always installs the current i-doit version.
    Update your XAMPP installation to this version first, following the [update guide](update-guide.md).
    Observe the [system requirements](../installation/system-requirements.md) of the target version, in particular the PHP version of your XAMPP package.

Before you start:

*   **Create a backup**: Create a [backup](../maintenance-and-operation/backup-and-restore/index.md) or a snapshot of the XAMPP system.
*   **Inform users**: Notify all colleagues in advance about the migration and the planned downtime.
*   **Identify interfaces**: Which third-party systems ([Nagios](../i-doit-add-ons/nagios.md), [((OTRS)) Community Edition](../automation-and-integration/service-desk/otrscommunity-help-desk.md), [additional](../consolidate-data/index.md)) access i-doit? Deactivate data access during the migration, running [Tasks](../automation-and-integration/cli/index.md), [Backups](../maintenance-and-operation/backup-and-restore/index.md) and monitoring.
*   **Target system**: We recommend a new Windows Server on which the Windows Installer has already been run. Apache, PHP and MariaDB are then already configured. If you want to reuse the XAMPP server, it is not enough to stop XAMPP: the Apache service and the MariaDB of the XAMPP system must be removed before you run the Windows Installer, see [Reusing the XAMPP server](#reusing-the-xampp-server).
*   **Paths and URL**: Under XAMPP, i-doit is usually located in `C:\xampp\htdocs\idoit` and is reached via `http://<server>/idoit/`. The Windows Installer places i-doit directly in the document root `C:\ProgramData\i-doit\apache-2.4\htdocs`, and Apache listens on port 8080 by default, so the new URL is `http://<server>:8080/`. Bookmarks, API clients and connectors must be adjusted accordingly.
*   **Credentials**: Have the password of the MySQL system user (`root`) of your XAMPP system ready. The database user (usually `idoit`), its password and the name of the system database are in the file `src\config.inc.php` of your i-doit directory (`$g_db_system`). The name of the tenant database is in the table `isys_mandator` of the system database. In this article we use `idoit_system` and `idoit_data`; adjust the names to your installation. In the following, we use "MySQL" also for MariaDB.

## Export Data from XAMPP

The steps follow the setup described in [i-doit via XAMPP](../installation/manual-installation/microsoft-windows-server/idoit-via-XAMPP.md): Apache runs as the Windows service `Apache2.4`, and MariaDB is installed separately as the service `MariaDB`.
If you still run the MariaDB bundled with XAMPP, stop the modules in the XAMPP Control Panel instead and use `C:\xampp\mysql\bin\mysqldump.exe`.

1. **Stop Apache**: Open the command prompt as administrator and stop the Apache service with `net stop Apache2.4`, so no more requests arrive. MariaDB continues running.
2. **Back up files**: Compress the i-doit directory `C:\xampp\htdocs\idoit` as `C:\i-doit.zip`, e.g. via the context menu **Send to > Compressed (zipped) folder**.
3. **Export databases**: Navigate to the `bin` folder of your MariaDB installation, e.g. `C:\Program Files\MariaDB 10.11\bin\`, and execute:

        mysqldump.exe -uroot -p idoit_system > C:\idoit_system.sql
        mysqldump.exe -uroot -p idoit_data > C:\idoit_data.sql

4. **Stop MariaDB**: Stop the database service with `net stop MariaDB`.
5. **Transfer the files**: Copy `C:\i-doit.zip`, `C:\idoit_system.sql` and `C:\idoit_data.sql` to `C:\` on the new Windows Server, e.g. via a network share or Remote Desktop.

!!! info "Check the first line of the dump"
    Some MariaDB versions write the line `/*!999999\- enable the sandbox mode */` or `/*M!999999\- enable the sandbox mode */` into the first line of a dump (see the [list of affected versions](migration-linux-to-windows.md#export-database-from-linux)). This includes MariaDB 10.11.19.
    Older MariaDB versions cannot import this line, so it depends on the MariaDB version of your Windows Installer system whether the import works. In our test, MariaDB 10.11.10 imported such a dump without errors.
    You only need to delete the line in an editor if the import aborts with the error described below.

### Reusing the XAMPP server

If the Windows Installer is to run on the same server, remove the old services after the export. Otherwise the installation fails:

1.  Remove the Apache service of XAMPP. As long as a service named `Apache2.4` exists, the Windows Installer stops at the system check, even if the service is not running:

        C:\xampp\apache\bin\httpd.exe -k uninstall

2.  Uninstall the separately installed MariaDB under **Add or remove programs**. If it is still installed, the installation of the MariaDB shipped with the Windows Installer fails (`msiexec.exe` exits with code 1603). The exported dumps and the data folder, e.g. `C:\Program Files\MariaDB 10.11\data`, are kept.
3.  Run the [Windows Installer](../installation/manual-installation/microsoft-windows-server/index.md) and continue with the import.

## Import Data on the Windows Installer System

All commands are executed in the command prompt of the new Windows Server (press ++windows+r++, type `cmd` and press Enter).
The Windows Installer uses the following [credentials](../installation/manual-installation/microsoft-windows-server/index.md#credentials): MariaDB `root` with the password `idoit`.

### Stop Apache

```batch
C:\ProgramData\i-doit\apache-2.4\bin\httpd.exe -k stop
```

### Files

Extract `C:\i-doit.zip` into the directory `C:\ProgramData\i-doit\apache-2.4\htdocs` and overwrite all existing files.
Make sure that the contents of the `idoit` folder land directly in `htdocs`, i.e. `C:\ProgramData\i-doit\apache-2.4\htdocs\index.php` exists and not `C:\ProgramData\i-doit\apache-2.4\htdocs\idoit\index.php`.
Then delete the contents of the folder `C:\ProgramData\i-doit\apache-2.4\htdocs\temp\`, which only contains cached files.
This also replaces the file `src\config.inc.php`, so the database user and the Admin Center credentials of your XAMPP installation apply again.

### Database

Log in to the MySQL client:

```batch
C:\ProgramData\MariaDB\bin\mysql.exe -uroot -p
```

Delete the databases created by the Windows Installer and create them again:

```sql
DROP DATABASE idoit_data;
DROP DATABASE idoit_system;
CREATE DATABASE idoit_data;
CREATE DATABASE idoit_system;
```

Grant the database user from `src\config.inc.php` access to the new databases. Replace `mypasswd` with the password from `src\config.inc.php`:

```sql
GRANT ALL PRIVILEGES ON idoit_system.* TO idoit@localhost IDENTIFIED BY 'mypasswd';
GRANT ALL PRIVILEGES ON idoit_data.* TO idoit@localhost IDENTIFIED BY 'mypasswd';
```

The connection to a tenant database uses the user stored for the tenant in the table `isys_mandator` of the system database, which is not necessarily the user from `src\config.inc.php`. After the import described below, check which user each tenant uses:

```sql
SELECT isys_mandator__title, isys_mandator__db_name, isys_mandator__db_user, isys_mandator__db_host, isys_mandator__db_port FROM idoit_system.isys_mandator;
```

If a tenant uses a different user, create it with the password it had under XAMPP and grant it access to its tenant database in the same way. Otherwise the login to this tenant fails.

Exit the MySQL client with `exit;` and import the dumps from the XAMPP installation:

```batch
C:\ProgramData\MariaDB\bin\mysql.exe -uroot -p idoit_system < C:\idoit_system.sql
C:\ProgramData\MariaDB\bin\mysql.exe -uroot -p idoit_data < C:\idoit_data.sql
```

!!! danger "If the error **`ERROR at line 1: Unknown command '\-'`** occurs:"
    The dump starts with the sandbox line described above.
    Remove the first line from the SQL file and repeat the import.

Finally, check whether the settings still contain absolute paths of the XAMPP installation, e.g. for the upload directories:

```sql
SELECT isys_settings__key, isys_settings__value FROM idoit_system.isys_settings WHERE isys_settings__value LIKE '%xampp%';
SELECT isys_settings__key, isys_settings__value FROM idoit_data.isys_settings WHERE isys_settings__value LIKE '%xampp%';
```

Relative paths like `upload/files/` and `upload/images/` are fine. Adjust absolute paths to the new directory `C:\ProgramData\i-doit\apache-2.4\htdocs\`.

### Configuration

If you adjusted `php.ini` or `my.ini` under XAMPP, transfer the settings you still need to the [configuration files](../installation/manual-installation/microsoft-windows-server/index.md#configuration) of the Windows Installer.
Do not copy the XAMPP files as a whole, because the paths in them refer to `C:\xampp`.

### Start Apache

```batch
C:\ProgramData\i-doit\apache-2.4\bin\httpd.exe -k start
```

Open `http://localhost:8080/` on the new server and log in. The instance has now been migrated from XAMPP to the Windows Installer.

## Post-Processing

1. **Scheduled tasks**: Adjust tasks in the Windows Task Scheduler that call `console.php` (e.g. LDAP synchronization, notifications). They must use `C:\ProgramData\i-doit\php\php.exe` and the new i-doit directory instead of `C:\xampp\php\php.exe` and `C:\xampp\htdocs\idoit`.
2. **URL**: Inform the users about the new URL (port 8080, without `/idoit/`) and adjust API clients and connectors.
3. **HTTPS**: If the XAMPP installation was reachable via HTTPS, set up [HTTPS](../installation/manual-installation/microsoft-windows-server/index.md#set-up-https-optional) for the Windows Installer as well.
4. **Antivirus**: Create the [exceptions](../installation/manual-installation/microsoft-windows-server/index.md#improved-website-loading) for the new i-doit directories.
5. Perform tests and reactivate the interfaces to third-party tools.
6. Make sure that the [backups](../maintenance-and-operation/backup-and-restore/index.md) point to the new directories and are running.
7. Once everything works, uninstall XAMPP or remove the old server.

The actual migration (without preparation and post-processing) usually takes no longer than two hours.

## Further Readings

*   [Microsoft Windows Server](../installation/manual-installation/microsoft-windows-server/index.md): installation, configuration files and credentials of the Windows Installer
*   [Migration from Linux to Windows](migration-linux-to-windows.md): the same procedure with a Linux system as source
*   [Update PHP and MariaDB on Windows](update-php-and-mariadb-for-windows.md): keeping the Windows Installer stack up to date
