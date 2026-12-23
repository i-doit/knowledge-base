---
title: Docker on Ubuntu GNU/Linux
description: Install i-doit as Docker containers on Ubuntu GNU/Linux
icon: material/ubuntu
status:
lang: en
---

!!! note "Tested with i-doit **38** and **Ubuntu 24.04 LTS (Noble Numbat)**"

This guide describes the manual installation of i-doit as Docker containers on Ubuntu GNU/Linux.

## System Requirements

The general [system requirements](../system-requirements.md) apply. Additionally required:

- **Docker** ≥ 24 with Compose plugin
- Root privileges or `sudo` access
- Internet connection

## Install Docker

First, install the required base packages:
<!-- cSpell:disable -->
```sh
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg unzip wget jq default-mysql-client
```
<!-- cSpell:enable -->
Docker is set up using the official install script:
<!-- cSpell:disable -->
```sh
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo apt-get install -y docker-compose-plugin
```
<!-- cSpell:enable -->

## Create Project Structure

Create a directory for the i-doit Docker setup:
<!-- cSpell:disable -->
```sh
sudo mkdir -p /opt/idoit-docker/{config,html,mysql_data}
cd /opt/idoit-docker
```
<!-- cSpell:enable -->

## Create Dockerfile

The Dockerfile builds a PHP Apache image with all PHP extensions required by i-doit:
<!-- cSpell:disable -->
```sh
sudo nano /opt/idoit-docker/Dockerfile
```
<!-- cSpell:enable -->
<!-- cSpell:disable -->
```dockerfile
FROM php:8.4-apache
RUN apt-get update && apt-get install -y \
    libpng-dev libjpeg-dev libldap2-dev libpq-dev libzip-dev \
    libmemcached-dev zlib1g-dev libxml2-dev default-mysql-client cron \
    && rm -rf /var/lib/apt/lists/*
RUN docker-php-ext-configure gd --with-jpeg \
    && docker-php-ext-configure ldap --with-libdir=lib/x86_64-linux-gnu/ \
    && docker-php-ext-install -j$(nproc) gd pdo pdo_mysql pdo_pgsql ldap xml zip mysqli opcache sockets
RUN pecl install memcached && docker-php-ext-enable memcached
RUN a2enmod rewrite headers
WORKDIR /var/www/html
```
<!-- cSpell:enable -->

`pdo_pgsql` (and `libpq-dev`) is only needed for the JDisc add-on. If you use the OTRS ticket connector, add `soap` to `docker-php-ext-install`.

## Create Configuration Files

### PHP Configuration
<!-- cSpell:disable -->
```sh
sudo nano /opt/idoit-docker/config/php.ini
```
<!-- cSpell:enable -->
<!-- cSpell:disable -->
```ini
allow_url_fopen = Yes
file_uploads = On
max_execution_time = 300
max_input_vars = 10000
memory_limit = 256M
post_max_size = 128M
short_open_tag = On
upload_max_filesize = 128M
date.timezone = Europe/Berlin
session.gc_maxlifetime = 604800
```
<!-- cSpell:enable -->

!!! tip "The `memory_limit` can be increased to `512M` if needed, e.g. for large reports or many objects."

### MariaDB Configuration
<!-- cSpell:disable -->
```sh
sudo nano /opt/idoit-docker/config/mariadb.cnf
```
<!-- cSpell:enable -->
<!-- cSpell:disable -->
```ini
[mysqld]
innodb_buffer_pool_size = 1G
innodb_log_file_size = 512M
max_allowed_packet = 128M
max_connections = 200
innodb_file_per_table = 1
innodb_flush_log_at_trx_commit = 1
innodb_flush_method = O_DIRECT
tmp_table_size = 32M
max_heap_table_size = 32M
sort_buffer_size = 262144
join_buffer_size = 262144
innodb_sort_buffer_size = 64M
innodb_stats_on_metadata = 0
sql-mode = ""
```
<!-- cSpell:enable -->

!!! info "Unlike MySQL 8.0, MariaDB still provides the query cache. The `query_cache_*` settings are optional and not part of this example. The official i-doit database image uses `query_cache_type = 1` and `query_cache_size = 80M`."

### Cron Configuration

The cron container handles i-doit background tasks:
<!-- cSpell:disable -->
```sh
sudo nano /opt/idoit-docker/config/idoit-cron
```
<!-- cSpell:enable -->
<!-- cSpell:disable -->
```
# Search index (hourly)
0 * * * * www-data /usr/local/bin/php /var/www/html/console.php search-index --user admin --password admin --tenantId 1 --no-interaction >> /var/log/apache2/cron.log 2>&1
# Cleanup (daily)
0 3 * * * www-data /usr/local/bin/php /var/www/html/console.php auth-cleanup --user admin --password admin --tenantId 1 --no-interaction >> /var/log/apache2/cron.log 2>&1
15 3 * * * www-data /usr/local/bin/php /var/www/html/console.php system-objectcleanup --objectStatus 1 --user admin --password admin --tenantId 1 --no-interaction >> /var/log/apache2/cron.log 2>&1
# Flows add-on (every minute, only if the add-on is installed)
* * * * * www-data /usr/local/bin/php /var/www/html/console.php flows:time-trigger --user admin --password admin --tenantId 1 --no-interaction >> /var/log/apache2/cron.log 2>&1
* * * * * www-data /usr/local/bin/php /var/www/html/console.php flows:perform --user admin --password admin --tenantId 1 --no-interaction >> /var/log/apache2/cron.log 2>&1
```
<!-- cSpell:enable -->

!!! info "The jobs are based on those of the official i-doit container image. `--user` and `--password` are the credentials of an i-doit user with administrator rights in the tenant with ID `1` (default after installation: `admin` / `admin`)."

## Create docker-compose.yml
<!-- cSpell:disable -->
```sh
sudo nano /opt/idoit-docker/docker-compose.yml
```
<!-- cSpell:enable -->
<!-- cSpell:disable -->
```yaml
services:
  idoit-db:
    image: mariadb:10.11
    restart: always
    environment:
      MARIADB_ROOT_PASSWORD: idoit_secure_password
      MARIADB_ROOT_HOST: "%"
    volumes:
      - ./mysql_data:/var/lib/mysql
      - ./config/mariadb.cnf:/etc/mysql/conf.d/idoit.cnf:ro

  idoit-memcached:
    image: memcached:alpine
    restart: always

  idoit-web:
    build: .
    restart: always
    ports:
      - "80:80"
    volumes:
      - ./html:/var/www/html
      - ./config/php.ini:/usr/local/etc/php/conf.d/idoit.ini:ro
    environment:
      - DB_HOST=idoit-db
    depends_on:
      - idoit-db
      - idoit-memcached

  idoit-cron:
    build: .
    restart: always
    command: ["cron", "-f"]
    volumes:
      - ./html:/var/www/html
      - ./config/php.ini:/usr/local/etc/php/conf.d/idoit.ini:ro
      - ./config/idoit-cron:/etc/cron.d/idoit:ro
    depends_on:
      - idoit-db
      - idoit-memcached
```
<!-- cSpell:enable -->

!!! warning "Replace `idoit_secure_password` with a strong, unique password."

After installation, point i-doit to the Memcached container. There is no separate form for this: under **Administration → [Tenant Name] management → Expert settings**, add the following keys with **Add additional setting** and save:

- `memcache.host`: `idoit-memcached`
- `memcache.port`: `11211`

## Download i-doit

Download the i-doit 39 installation package and extract it into the HTML directory:
<!-- cSpell:disable -->
```sh
cd /opt/idoit-docker
wget -O idoit.zip https://login.i-doit.com/downloads/idoit-39.zip
sudo unzip -q -o idoit.zip -d html/
rm idoit.zip
sudo chown -R 33:33 html/
sudo find html/ -type d -exec chmod 775 {} \;
sudo find html/ -type f -exec chmod 664 {} \;
```
<!-- cSpell:enable -->

## Start Containers
<!-- cSpell:disable -->
```sh
cd /opt/idoit-docker
sudo docker compose build --no-cache
sudo docker compose up -d
```
<!-- cSpell:enable -->

The first start takes a few minutes as the PHP image is built and all extensions are compiled.

## Set Up i-doit

Once the database is ready, i-doit is configured via the command line:
<!-- cSpell:disable -->
```sh
# Wait for the database to be ready
until sudo docker compose exec -T idoit-web php -r "try { new PDO('mysql:host=idoit-db', 'root', 'idoit_secure_password'); exit(0); } catch (PDOException \$e) { exit(1); }" 2>/dev/null; do
    echo "Waiting for database..."
    sleep 3
done

# Install i-doit system
sudo docker compose exec -T --user 33 idoit-web php console.php install \
    -u root -p "idoit_secure_password" --host="idoit-db" -d idoit_system \
    -U idoit -P "idoit_secure_password" --admin-password "admin123" -n

# Create tenant
sudo docker compose exec -T --user 33 idoit-web php console.php tenant-create \
    -u root -p "idoit_secure_password" -U idoit -P "idoit_secure_password" \
    -d idoit_data -t "My Company" -n
```
<!-- cSpell:enable -->

After installation, i-doit is accessible at `http://<IP-address>/`.

!!! success "Default credentials after installation"
    - **i-doit**: User `admin`, password `admin`
    - **Admin Center**: User `admin`, password `admin123`

## Backup

The following script creates daily backups of the database and i-doit directory under `/opt/idoit-backup/`:
<!-- cSpell:disable -->
```sh
sudo mkdir -p /opt/idoit-backup
sudo nano /opt/idoit-backup/backup.sh
```
<!-- cSpell:enable -->
<!-- cSpell:disable -->
```sh
#!/bin/bash
DATE=$(date +%Y-%m-%d)
BACKUP_DIR="/opt/idoit-backup"
INSTALL_DIR="/opt/idoit-docker"

# Backup database
docker compose -f "${INSTALL_DIR}/docker-compose.yml" exec -T idoit-db \
    mysqldump -u root -pidoit_secure_password --all-databases \
    > "${BACKUP_DIR}/db_${DATE}.sql"

# Backup i-doit directory (excluding cache and temp)
tar czf "${BACKUP_DIR}/html_${DATE}.tar.gz" \
    --exclude="${INSTALL_DIR}/html/temp" \
    --exclude="${INSTALL_DIR}/html/log" \
    "${INSTALL_DIR}/html/"

# Keep the 28 most recent backup files (14 daily runs), delete the rest
find "${BACKUP_DIR}" -name "*.sql" -o -name "*.tar.gz" | xargs ls -t | tail -n +29 | xargs rm -f 2>/dev/null

echo "Backup ${DATE} complete."
```
<!-- cSpell:enable -->
<!-- cSpell:disable -->
```sh
sudo chmod +x /opt/idoit-backup/backup.sh
```
<!-- cSpell:enable -->
To run the script automatically every day:
<!-- cSpell:disable -->
```sh
echo "0 2 * * * root /opt/idoit-backup/backup.sh >> /opt/idoit-backup/backup.log 2>&1" \
    | sudo tee /etc/cron.d/idoit-backup
```
<!-- cSpell:enable -->

## Next Step

The installation is complete. Next, activate a license and configure initial settings:

[Continue to **Setup**](../manual-installation/setup.md)
