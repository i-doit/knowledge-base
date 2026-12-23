---
title: SUSE Linux Enterprise Server 15 SP7
description: "Welche Pakete zu installieren und zu konfigurieren sind, erklären wir in wenigen Schritten in diesem Artikel."
icon: simple/suse
status:
lang: de
---

!!! note "Getestet mit i-doit **39.3** und **SUSE Linux Enterprise Server 15 SP7**"

Welche Pakete zu installieren und zu konfigurieren sind, erklären wir in wenigen Schritten in diesem Artikel.

## Systemvoraussetzungen

Es gelten die allgemeinen [Systemvoraussetzungen](../../systemvoraussetzungen.md).

Dieser Artikel bezieht sich auf **SUSE Linux Enterprise Server 15 SP7**. Eine frühere Fassung dieses Artikels wurde mit [**openSUSE Leap 15.6**](https://www.opensuse.org/) getestet. Um zu bestimmen, welche Version eingesetzt wird, kann auf der Konsole dieser Befehl ausgeführt werden:

```sh
cat /etc/os-release
```

Als Systemarchitektur sollte ein x86 in 64bit zum Einsatz kommen:

```sh
uname -m
```

**x86_64** bedeutet 64bit, **i386** oder **i686** lediglich 32bit.

## Installation der Pakete

Die Repositories von SUSE Linux Enterprise Server (SLES) 15 SP7 bringen alle nötigen Pakete mit, um

-   den **Apache** HTTP Server 2.4,
-   die Script-Sprache **PHP** 8.3,
-   das Datenbankmanagementsystem **MariaDB** 11.8 und
-   den Caching-Server **memcached**

zu installieren.

Unter SLES muss das System zuerst registriert werden, sonst stehen keine Repositories zur Verfügung. PHP gehört zum Modul **Web and Scripting**, das zusätzlich aktiviert werden muss. Ersetze `<REGCODE>` durch deinen Registrierungscode:

```sh
sudo SUSEConnect -r <REGCODE>
sudo SUSEConnect -p sle-module-web-scripting/15.7/x86_64
```

Unter openSUSE Leap entfällt dieser Schritt, die Pakete sind in den Standard-Repositories enthalten.

!!! warning "openSUSE Leap 15.6"

    openSUSE Leap 15.6 installiert PHP 8.2 und MariaDB 10.11. i-doit läuft damit, das Setup zeigt aber die Warnung "WARNING! We discourage the use of PHP version below 8.3" (i-doit rät von PHP-Versionen unter 8.3 ab). Für eine neue Installation ist SLES 15 SP7 mit PHP 8.3 die bessere Wahl.

Mit zypper werden zunächst die Pakete aktualisiert:

```sh
sudo zypper refresh && sudo zypper -n update
```

Nun werden die von i-doit benötigten Pakete installiert:

```sh
sudo zypper -n install apache2 mariadb mariadb-client memcached sudo unzip wget php8 php8-cli php8-fpm php8-ctype php8-curl php8-dom php8-fileinfo php8-gd php8-iconv php8-ldap php8-mbstring php8-mysql php8-opcache php8-openssl php8-pdo php8-phar php8-sockets php8-tokenizer php8-xmlreader php8-xmlwriter php8-zip php8-zlib
```

Optionale Pakete: `php8-soap` (nur für den OTRS-Ticket-Connector) und `php8-pgsql` (nur für das JDisc Add-on). Alle PHP Extensions findest du in den [Systemvoraussetzungen](../../systemvoraussetzungen.md).

Damit die notwendigen Dienste beim Booten gestartet werden, ist dieser Befehl erforderlich:

```sh
sudo systemctl enable apache2 php-fpm mariadb memcached
```

Anschließend erfolgt der Start der Dienste:

```sh
sudo systemctl start apache2 php-fpm mariadb memcached
```

!!! info "Für **HTTPS** müssen weitere Schritte durchgeführt werden die hier nicht behandelt werden, siehe [Sicherheit und Schutz](../../../wartung-und-betrieb/sicherheit-und-schutz.md)"

## Konfiguration

Die installierten Pakete für Apache HTTP Server, PHP und MariaDB bringen bereits Konfigurationsdateien mit. Es empfiehlt sich, abweichende Einstellungen in gesonderten Dateien zu speichern, anstatt die vorhandenen Konfigurationsdateien anzupassen. Bei jedem Paket-Upgrade würden die abweichenden Einstellungen bemängelt oder überschrieben werden. Die Einstellungen der Standardkonfiguration werden durch die benutzerdefinierten ergänzt bzw. überschrieben.

### PHP-FPM Konfiguration

Die Standard-Pool-Konfiguration wird angepasst, damit PHP-FPM über den richtigen Socket läuft und den Apache-User verwendet:

```sh
sudo sed -i "s|^listen = .*|listen = /run/php-fpm/php-fpm.sock|" /etc/php8/fpm/php-fpm.d/www.conf
sudo sed -i "s|^;*listen.owner = .*|listen.owner = wwwrun|" /etc/php8/fpm/php-fpm.d/www.conf
sudo sed -i "s|^;*listen.group = .*|listen.group = www|" /etc/php8/fpm/php-fpm.d/www.conf
sudo sed -i "s|^user = .*|user = wwwrun|" /etc/php8/fpm/php-fpm.d/www.conf
sudo sed -i "s|^group = .*|group = www|" /etc/php8/fpm/php-fpm.d/www.conf
```

### AppArmor

Ist AppArmor mit dem Profil `php-fpm` aktiv (Paket `apparmor-profiles`, prüfen mit `sudo aa-status | grep php-fpm`), erlaubt das Profil nur Sockets unterhalb von `/run/php-fpm/` und verbietet den Lesezugriff auf `/srv/www/htdocs`. PHP-FPM startet dann nicht, oder i-doit antwortet mit HTTP 403. Gib das Webverzeichnis in der lokalen Profilerweiterung frei und lade das Profil neu:

```sh
echo "/srv/www/htdocs/ r," | sudo tee -a /etc/apparmor.d/local/php-fpm
echo "/srv/www/htdocs/** rwlk," | sudo tee -a /etc/apparmor.d/local/php-fpm
sudo apparmor_parser -r /etc/apparmor.d/php-fpm
```

Listet `aa-status` kein `php-fpm`, überspringe diesen Schritt.

### PHP Konfiguration

Zunächst wird eine neue Datei erstellt und mit den nötigen Einstellungen befüllt:

```sh
sudo vi /etc/php8/conf.d/i-doit.ini
```

!!! example "Diese Datei erhält folgende von uns vorgegebenen Inhalt. Für mehr Informationen zu den Parametern, schaue dir auf [PHP.net](https://www.php.net/manual/en/install.fpm.configuration.php) vorbei"

Diese Datei erhält folgenden Inhalt:

```ini
allow_url_fopen = Yes
file_uploads = On
max_execution_time = 300
max_file_uploads = 42
max_input_time = 60
max_input_vars = 10000
memory_limit = 256M
post_max_size = 128M
register_argc_argv = On
short_open_tag = On
upload_max_filesize = 128M
display_errors = Off
display_startup_errors = Off
error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT
log_errors = On
default_charset = "UTF-8"
default_socket_timeout = 60
date.timezone = Europe/Berlin
session.gc_maxlifetime = 604800
session.cookie_lifetime = 0
mysqli.default_socket = /var/run/mysql/mysql.sock
```

Das `memory_limit` muss bei Bedarf z.B. bei sehr großen Reports oder umfangreichen Dokumenten erhöht werden.
Der Wert (in Sekunden) von `session.gc_maxlifetime` sollte größer oder gleich dem **Session Timeout** in den [Systemeinstellungen](../systemeinstellungen.md) von i-doit sein.
Der Parameter `date.timezone` sollte auf die lokale Zeitzone angepasst werden (siehe [Liste unterstützter Zeitzonen](http://php.net/manual/de/timezones.php)).

### Apache HTTP Server

Es wird eine neue VHost-Konfiguration erzeugt:

```sh
sudo vi /etc/apache2/vhosts.d/i-doit.conf
```

In dieser Datei wird die VHost-Konfiguration angepasst und gespeichert:

```conf
ServerName i-doit
<VirtualHost *:80>
    ServerAdmin i-doit@example.net

    DirectoryIndex index.php
    DocumentRoot /srv/www/htdocs
    <Directory /srv/www/htdocs>
    ## See https://httpd.apache.org/docs/2.4/mod/core.html#allowoverride
    AllowOverride None

    ## Apache Web server configuration file for i-doit
    ##
    ## This file requires:
    ##
    ## - Apache HTTPD >= 2.4 with enabled modules:
    ##   - rewrite
    ##   - expires
    ##   - headers
    ##   - authz_core
    ##
    ## For performance and security reasons we put these settings
    ## directly into the VirtualHost configuration and explicitly set
    ## "AllowOverride None". After each i-doit update check if the .htaccess file, in the i-doit directory,
    ## has changed and add the changes in the VirtualHost configuration.
    ##
    ## See the i-doit Knowledge Base for more details:
    ## <https://kb.i-doit.com/>

    ## Disable directory indexes:
    Options -Indexes +SymLinksIfOwnerMatch

    <IfModule mod_authz_core.c>
        RewriteCond %{REQUEST_METHOD}  =GET
        RewriteRule "^$" "/index.php"

        ## Deny access to meta files:
        <Files "*.yml">
            Require all denied
        </Files>

        ## Deny access to hidden files:
        <FilesMatch "^\.">
            Require all denied
        </FilesMatch>

        ## Deny access to bash scripts:
        <FilesMatch "^(controller|.*\.sh)$">
            Require all denied
        </FilesMatch>

        ## Deny access to all PHP files…
        <Files "*.php">
            Require all denied
        </Files>

        ## Deny access to wrongly created config backup files like ...inc.php.0123123 instead of ...inc.012341.php
        <FilesMatch "\.php\.\d+$">
            Require all denied
        </FilesMatch>

        ## …except some PHP files in root directory:
        <FilesMatch "^(index\.php|controller\.php|proxy\.php)$">
            <IfModule mod_auth_kerb.c>
                Require valid-user
            </IfModule>
            <IfModule !mod_auth_kerb.c>
                Require all granted
            </IfModule>
        </FilesMatch>

        ## …except some PHP files in src/:
        <FilesMatch "^(jsonrpc\.php|mcp\.php)$">
            Require all granted
        </FilesMatch>

        ## …except some PHP files in src/tools/php/:
        <FilesMatch "^(rt\.php|barcode_window\.php|barcode\.php)$">
            Require all granted
        </FilesMatch>

        ## …except some PHP files in src/tools/php/qr/:
        <FilesMatch "^(qr\.php|qr_img\.php)$">
            Require all granted
        </FilesMatch>

        ## …except some PHP files in src/tools/js/:
        <FilesMatch "^js\.php$">
            Require all granted
        </FilesMatch>
    </IfModule>

    ## Deny access to some directories:
    <IfModule mod_alias.c>
        RedirectMatch 403 /imports/.*$
        RedirectMatch 403 /log/.*$
        RedirectMatch 403 /temp/.*(?<!\.(css|xsl))$
        RedirectMatch 403 /upload/files/.*$
        RedirectMatch 403 /upload/images/.*$
        RedirectMatch 403 /vendor/.*$
    </IfModule>

    ## Cache static files:
    <IfModule mod_expires.c>
        ExpiresActive On
        # A2592000 = 30 days
        ExpiresByType image/svg+xml A2592000
        ExpiresByType image/gif A2592000
        ExpiresByType image/png A2592000
        ExpiresByType image/jpg A2592000
        ExpiresByType image/jpeg A2592000
        ExpiresByType image/ico A2592000
        ExpiresByType text/css A2592000
        ExpiresByType text/javascript A2592000
        ExpiresByType image/x-icon "access 1 year"
        ExpiresDefault "access 2 week"

        <IfModule mod_headers.c>
            Header append Cache-Control "public"
        </IfModule>
    </IfModule>

    ## Pretty URLs:
    <IfModule mod_rewrite.c>
        RewriteEngine On
        RewriteCond %{HTTP:Authorization} .+
        RewriteRule ^ - [E=HTTP_AUTHORIZATION:%0]
        RewriteRule favicon\.ico$ images/favicon.ico [L]
        RewriteCond %{REQUEST_FILENAME} !-l
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule .* index.php [L,QSA]
    </IfModule>

    ## Deny access to all ini files…
    <Files "*.ini">
        Require all denied
    </Files>

    </Directory>

    TimeOut 600
    ProxyTimeout 600

    LogLevel warn
    ErrorLog /var/log/apache2/error_log
    CustomLog /var/log/apache2/access_log combined

    <FilesMatch "\.php$">
        <If "-f %{REQUEST_FILENAME}">
            SetHandler "proxy:unix:/run/php-fpm/php-fpm.sock|fcgi://localhost"
        </If>
    </FilesMatch>
</VirtualHost>
```

!!! note "i-doit liefert abweichende Apache-Einstellungen in Dateien mit dem Namen .htaccess mit. Diese müssen nach jedem Update geprüft und in der VirtualHost Konfiguration aktualisiert werden."

Im nächsten Schritt werden die nötigen Apache2 HTTP Server Module aktiviert und die Dienste neu gestartet. Der Befehl `a2enmod` nimmt unter SUSE nur ein Modul pro Aufruf an:

```sh
sudo a2enmod rewrite
sudo a2enmod proxy
sudo a2enmod proxy_fcgi
sudo a2enmod headers
sudo systemctl restart apache2 php-fpm
```

### MariaDB

Damit MariaDB eine gute Performance liefert und sicher betrieben werden kann, sind einige, wenige Schritte nötig, die penibel ausgeführt werden sollten. Dies fängt an mit einer sicheren Installation. **Den Empfehlungen sollte gefolgt werden**. Der Benutzer **root** sollte ein sicheres Passwort erhalten:

```sh
sudo mysql_secure_installation
```

Damit i-doit beim Setup den Benutzer **root** verwenden darf, wird ein Passwort gesetzt:

!!! note "Bitte 'passwort' durch ein sicheres Passwort ersetzen"

```sh
sudo mysql -uroot -e "SET PASSWORD FOR 'root'@'localhost' = PASSWORD('passwort'); FLUSH PRIVILEGES;"
```

Der Modus für das Herunterfahren von InnoDB muss noch geändert werden:

```sh
sudo mysql -uroot -p -e "SET GLOBAL innodb_fast_shutdown = 0"
```

Für die abweichenden Konfigurationseinstellungen wird eine neue Datei erstellt:

```sh
sudo vi /etc/my.cnf.d/99-i-doit.cnf
```

Diese Datei enthält die neuen Konfigurationseinstellungen. **Für eine optimale Performance sollten diese Einstellungen an die (virtuelle) Hardware angepasst werden**:

```ini
[mysqld]
# This is the number 1 setting to look at for any performance optimization
# It is where the data and indexes are cached: having it as large as possible will
# ensure MySQL uses memory and not disks for most read operations.
#
# Typical values are 1G (1-2GB RAM), 5-6G (8GB RAM), 20-25G (32GB RAM), 100-120G (128GB RAM).
innodb_buffer_pool_size = 1G
# Use multiple instances if you have innodb_buffer_pool_size > 10G, 1 every 4GB
innodb_buffer_pool_instances = 1
# Redo log file size, the higher the better.
# MySQL/MariaDB writes two of these log files in a default installation.
innodb_log_file_size = 512M
innodb_sort_buffer_size = 64M
sort_buffer_size = 262144 # default
join_buffer_size = 262144 # default
max_allowed_packet = 128M
max_heap_table_size = 32M
query_cache_min_res_unit = 4096
query_cache_type = 1
query_cache_limit = 5M
query_cache_size = 80M
tmp_table_size = 32M
max_connections = 200
innodb_file_per_table = 1
# Disable this (= 0) if you have only one to two CPU cores, change it to 4 for a quad core.
innodb_thread_concurrency = 0
# Disable this (= 0) if you have slow harddisks
innodb_flush_log_at_trx_commit = 1
innodb_flush_method = O_DIRECT
innodb_lru_scan_depth = 2048
table_definition_cache = 1024
table_open_cache = 2048
table_open_cache_instances = 8
innodb_stats_on_metadata = 0
sql-mode = ""
```

Abschließend wird MariaDB neu gestartet:

```sh
sudo systemctl restart mariadb
```

!!! note "Unter SLES 15 SP7 (MariaDB 11.8) meldet das MariaDB-Log `innodb_file_per_table` und `innodb_flush_method` als veraltet und `innodb_buffer_pool_instances` und `innodb_thread_concurrency` als entfernt. Unter openSUSE Leap 15.6 (MariaDB 10.11) meldet es nur `innodb_buffer_pool_instances` und `innodb_thread_concurrency` als entfernt. MariaDB startet trotzdem."

## Nächster Schritt

Das Betriebssystem ist nun vorbereitet, sodass i-doit installiert werden kann:

[Weiter zu **Setup**](../setup.md)
