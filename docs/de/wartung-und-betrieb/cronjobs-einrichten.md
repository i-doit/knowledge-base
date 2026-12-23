---
title: Cronjobs einrichten
description: Wiederkehrende Aufgaben in i-doit mit cron und der i-doit console automatisieren
icon:
status:
lang: de
---

# Cronjobs einrichten

Viele Aufgaben in i-doit lassen sich über die [i-doit console](../automatisierung-und-integration/cli/index.md) automatisieren, vom Neuaufbau des Suchindex über die LDAP-Synchronisation bis zum JDisc-Import. Damit das zuverlässig und ohne Handarbeit passiert, richtest du Cronjobs ein.

!!! info "Empfehlung"
    Die Einrichtung von Cronjobs ist optional, aber **dringend empfohlen**, am besten direkt nach der [Installation](../installation/index.md). Ohne Cronjobs werden keine Benachrichtigungen verschickt, der Suchindex veraltet und unfertige Objekte sammeln sich an.

## Wie funktioniert cron?

Cron ist der Standard-Zeitplaner unter Linux. Du legst fest, **wann** ein Befehl ausgeführt werden soll, und cron sorgt dafür, dass es passiert. Jede Zeile in der Crontab besteht aus fünf Zeitfeldern, gefolgt vom Befehl:

```
┌───────────── Minute (0-59)
│ ┌───────────── Stunde (0-23)
│ │ ┌───────────── Tag des Monats (1-31)
│ │ │ ┌───────────── Monat (1-12)
│ │ │ │ ┌───────────── Wochentag (0-7, 0 und 7 = Sonntag)
│ │ │ │ │
* * * * *  Befehl
```

**Häufige Muster:**

| Cron-Ausdruck | Bedeutung |
|---------------|-----------|
| `0 5 * * *` | Täglich um 05:00 Uhr |
| `*/15 * * * *` | Alle 15 Minuten |
| `0 */2 * * *` | Alle 2 Stunden (zur vollen Stunde) |
| `30 2 * * 1` | Jeden Montag um 02:30 Uhr |
| `0 3 1 * *` | Am 1. jedes Monats um 03:00 Uhr |
| `0 1 * * 1-5` | Montag bis Freitag um 01:00 Uhr |

!!! tip "Tipp"
    Mit [crontab.guru](https://crontab.guru/) kannst du Cron-Ausdrücke testen, bevor du sie einsetzt.

Neben cron eignen sich unter Linux auch [anacron](https://de.wikipedia.org/wiki/Cron) oder [systemd.timer](https://www.freedesktop.org/software/systemd/man/systemd.timer.html), um Befehle regelmäßig auszuführen.

## Die i-doit console

Alle automatisierbaren Aufgaben laufen über die `console.php` im Installationsverzeichnis von i-doit. Der Grundaufruf sieht so aus:

```bash
sudo -u www-data php /var/www/html/console.php COMMAND \
    --user admin --password admin --tenantId 1
```

- `sudo -u www-data`: Ausführung als Webserver-User (wichtig für die Dateirechte)
- `/var/www/html/`: Pfad zu deiner i-doit-Installation (bitte anpassen!)
- `--user` / `--password`: ein i-doit-Benutzer mit ausreichenden Rechten
- `--tenantId 1`: die ID des Mandanten (bei nur einem Mandanten immer `1`)

!!! tip "Konfigurationsdateien statt langer Befehlszeilen"
    Statt bei jedem Aufruf alle Parameter auf die Befehlszeile zu schreiben, kannst du sie in einer `.ini`-Datei ablegen und mit `--config` oder `-c` angeben. Das ist sicherer (kein Passwort in der Shell-History) und übersichtlicher, gerade bei umfangreichen Befehlen wie `ldap-sync` oder `import-jdisc` mit vielen Parametern.

    ```bash
    php console.php search-index -c /var/www/html/search-index.ini
    ```

    Eine ausführliche Anleitung mit Beispielen für die einzelnen Befehle findest du unter [Konfigurationsdateien für die i-doit console](../automatisierung-und-integration/cli/configuration-files.md#beispiel-fur-den-befehl-search-index).

Eine vollständige Liste aller Befehle findest du unter [Befehle und Optionen](../automatisierung-und-integration/cli/befehle-und-optionen.md).

## Crontab bearbeiten

Öffne die Crontab des Webserver-Users:

```bash
sudo crontab -e -u www-data
```

Trage hier die gewünschten Jobs ein. Nach dem Speichern sind sie sofort aktiv, ein Neustart ist nicht nötig.

## Empfohlene Cronjobs

### Essentielle Jobs (täglich)

Diese Jobs solltest du in jeder i-doit-Installation einrichten:

```bash
## i-doit Cronjobs
## Pfad anpassen: /var/www/html/ = dein i-doit-Installationsverzeichnis

# Suchindex neu aufbauen: damit die Suche aktuelle Ergebnisse liefert
5 1 * * *   php /var/www/html/console.php search-index --user admin --password admin --tenantId 1 > /dev/null 2>&1

# Benachrichtigungen versenden: z. B. auslaufende Verträge, Zertifikate
10 1 * * *  php /var/www/html/console.php notifications-send --user admin --password admin --tenantId 1 > /dev/null 2>&1

# Logbuch archivieren: ältere Einträge auslagern
15 1 * * *  php /var/www/html/console.php logbook:archive --user admin --password admin --tenantId 1 > /dev/null 2>&1

# Rechte-Cache bereinigen: verwaiste Einträge entfernen
20 1 * * *  php /var/www/html/console.php auth-cleanup --user admin --password admin --tenantId 1 > /dev/null 2>&1

# Unfertige Objekte löschen: Objekte mit dem Status "unfertig" entfernen
25 1 * * *  php /var/www/html/console.php system-objectcleanup --objectStatus 1 --user admin --password admin --tenantId 1 > /dev/null 2>&1

# Caches leeren
30 1 * * *  rm -rf /var/www/html/temp/* > /dev/null 2>&1
```

!!! tip "Keine Passwörter in der Crontab"
    Statt `--user` und `--password` in jeder Zeile zu wiederholen, legst du die Zugangsdaten in einer [Konfigurationsdatei](../automatisierung-und-integration/cli/configuration-files.md#beispiel-fur-den-befehl-search-index) ab und gibst sie mit `-c` an.

!!! warning "Auf das Zeitfenster achten"
    Führe die Jobs **nachts** aus, wenn niemand arbeitet. Während der Ausführung sollte kein anderer Zugriff auf i-doit stattfinden, weder über die Web GUI noch durch zusätzliche Scripte oder von externen Applikationen über die API. Die Jobs sollten mindestens einmal pro Tag laufen.

### LDAP-Synchronisation

Wenn du Benutzer aus einem [LDAP-Verzeichnis](../benutzerauthentifizierung-und-verwaltung/ldap-verzeichnis/index.md) synchronisierst:

```bash
# LDAP-Sync: Benutzer und Gruppen alle 2 Stunden aus dem AD synchronisieren
0 */2 * * *  php /var/www/html/console.php ldap-sync --ldapServerId 1 --user admin --password admin --tenantId 1 > /var/www/html/log/ldap-sync.log 2>&1
```

- `--ldapServerId 1`: die ID deines LDAP-Servers (zu finden unter Verwaltung > LDAP)
- Das Log landet in `/var/www/html/log/ldap-sync.log` und hilft bei der Fehlersuche.

Der LDAP-Sync hat viele Parameter (Filter, Mapping, Gruppen). Statt sie alle in die Crontab zu schreiben, nutzt du eine [Konfigurationsdatei](../automatisierung-und-integration/cli/configuration-files.md#beispiel-fur-den-befehl-ldap-sync), dort findest du ein vollständiges Beispiel mit Attribut-Mapping und allen Optionen.

### JDisc-Import

Wenn du [JDisc Discovery](../daten-konsolidieren/jdisc/index.md) für die automatische Inventarisierung nutzt:

```bash
# JDisc-Import: Netzwerkscan täglich um 04:00 Uhr importieren
0 4 * * *  php /var/www/html/console.php import-jdisc --profile 1 --group 2 --mode 4 --user admin --password admin --tenantId 1 > /var/www/html/log/jdisc-import.log 2>&1
```

- `--profile 1`: die ID des JDisc-Profils (zu finden unter Verwaltung > Import > JDisc)
- `--group 2`: die JDisc-Servergruppe
- `--mode 4`: der Import-Modus (4 = Aktualisieren und Erstellen)

### CSV-Import

Für wiederkehrende [CSV-Importe](../daten-konsolidieren/csv-datenimport/index.md):

```bash
# CSV-Import: neue Assets jeden Montag um 03:00 Uhr importieren
0 3 * * 1  php /var/www/html/console.php import-csv --importFile /data/import/assets.csv --importProfileId 1 --user admin --password admin --tenantId 1 > /var/www/html/log/csv-import.log 2>&1
```

### Report-Export

```bash
# Report "Auslaufende Verträge" jeden Freitag um 08:00 Uhr exportieren
0 8 * * 5  php /var/www/html/console.php report-export --reportId 42 --exportPath /var/www/html/exports/ --user admin --password admin --tenantId 1 > /dev/null 2>&1
```

## Alle Jobs in einem Script bündeln

Statt jeden Befehl einzeln in die Crontab zu schreiben, kannst du alle essentiellen Jobs in einem Bash-Script bündeln, das du sowohl manuell als auch automatisiert aufrufen kannst. Das erleichtert die Pflege.

### Script: idoit-jobs

Lege das Script an:

```bash
sudo nano /usr/local/bin/idoit-jobs
```

Inhalt:

```bash
#!/bin/bash
set -euo pipefail

## Konfiguration: an deine Installation anpassen
INSTALL_PATH="/var/www/html"
CONSOLE="php ${INSTALL_PATH}/console.php"
USER="admin"
PASS="admin"
TENANT="1"
AUTH="--user $USER --password $PASS --tenantId $TENANT"

## Jobs ausführen
echo "$(date): Starting i-doit jobs..."

$CONSOLE logbook:archive $AUTH
$CONSOLE auth-cleanup $AUTH
$CONSOLE system-objectcleanup --objectStatus 1 $AUTH
$CONSOLE search-index $AUTH
$CONSOLE notifications-send $AUTH

# Caches leeren
rm -rf ${INSTALL_PATH}/temp/*

# Nicht mehr benötigte Update-Pakete löschen
rm -rf ${INSTALL_PATH}/updates/versions/*

echo "$(date): Jobs completed."
```

Mach es ausführbar:

```bash
sudo chmod +x /usr/local/bin/idoit-jobs
```

Wird das Script ausgeführt, werden folgende Arbeiten erledigt:

*   Ältere [Logbuch](../grundlagen/logbuch.md)-Einträge werden archiviert.
*   Der Cache für [Benutzerrechte](../effizientes-dokumentieren/rechteverwaltung/index.md) wird bereinigt.
*   ["Unfertige" Objekte](../grundlagen/lebens-und-dokumentationszyklus.md) werden unwiderruflich gelöscht.
*   Der [Suchindex](../effizientes-dokumentieren/suche.md) wird neu aufgebaut.
*   [Benachrichtigungen](../auswertungen/benachrichtigungen.md) werden per E-Mail versendet.
*   Datei-Caches im **temp/**-Verzeichnis werden geleert.
*   Nicht mehr benötigte [Update-Pakete](update-einspielen.md) werden gelöscht.

Für den automatischen Aufruf legst du eine eigene Datei für cron an:

```bash
sudo nano /etc/cron.d/i-doit
```

Diese Datei befüllst du mit folgendem Inhalt:

```bash
## i-doit cron jobs
5 1 * * *   www-data    /usr/local/bin/idoit-jobs > /var/www/html/log/cronjobs.log 2>&1
```

Jeden Tag um 1:05 Uhr wird mit den Rechten des Apache-Users **www-data** das Script **idoit-jobs** ausgeführt. Anders als in der Crontab eines Users steht in `/etc/cron.d/` vor dem Befehl der Name des Users, unter dem er läuft.

### Script: idoit (Console-Wrapper)

Wenn du die console.php häufig von Hand aufrufst, hilft ein Wrapper-Script:

```bash
sudo nano /usr/local/bin/idoit
```

Inhalt:

```bash
#!/bin/bash
set -euo pipefail

INSTALL_PATH="/var/www/html"
APACHE_USER="www-data"

if [ "$(whoami)" != "$APACHE_USER" ]; then
    sudo -u "$APACHE_USER" php "${INSTALL_PATH}/console.php" "$@"
else
    php "${INSTALL_PATH}/console.php" "$@"
fi
```

```bash
sudo chmod +x /usr/local/bin/idoit
```

!!! attention "sudo"

    Das Script erlangt automatisch die richtigen Rechte durch den Einsatz von **sudo**.

    Dem angemeldeten User muss daher das Ausführen von **sudo** erlaubt sein. Unter Debian GNU/Linux wird der User dazu der Gruppe **sudo** zugewiesen. Dafür sind **root**-Rechte erforderlich:

    ```bash
    usermod -aG sudo "$(whoami)"
    ```

    Unter [SLES](../installation/manuelle-installation/suse/index.md) ist die Option **Defaults targetpw** gesetzt, die diesen Mechanismus verhindert. Daher muss diese Option in der Datei **/etc/sudoers** auskommentiert werden.

Danach rufst du die console so auf:

```bash
idoit search-index --user admin --password admin --tenantId 1
```

## Fehlerbehandlung

### Nur Fehler per E-Mail

Richte ein SMTP-Relay ein (z. B. mit [msmtp](https://marlam.de/msmtp/) oder [sSMTP](https://wiki.debian.org/sSMTP)), dann melden Cronjobs Fehler automatisch per E-Mail. Das Script **idoit-jobs** produziert allerdings eine Menge Ausgaben auf der Shell. Mit dem Tool **chronic** aus dem Paket [**moreutils**](https://joeyh.name/code/moreutils/) werden nur Fehler gemeldet, erfolgreiche Läufe bleiben still:

```bash
sudo apt install moreutils
```

In `/etc/cron.d/i-doit` sieht das so aus:

```bash
## i-doit cron jobs

MAILTO="sysadmin@i-doit.example.net"

5 1 * * *   www-data    test -x /usr/local/bin/idoit-jobs && /usr/bin/chronic /usr/local/bin/idoit-jobs
```

!!! attention "chronic unter SLES"

    Das Paket **moreutils** und somit das Tool **chronic** sind kein Bestandteil von [SLES](../installation/manuelle-installation/suse/index.md). Daher muss **chronic** manuell aus dem Git-Repository geholt werden:

        git clone https://git.joeyh.name/git/moreutils.git
        sudo install -m 755 moreutils/chronic /usr/bin/chronic
        wget -O - https://cpanmin.us | perl - --sudo App::cpanminus
        sudo cpanm --notest --install IPC::Run

### Log-Dateien prüfen

Schlägt ein Job fehl, schau in die Logs:

```bash
# Cronjob-Log
cat /var/www/html/log/cronjobs.log

# i-doit-Systemlog
tail -50 /var/www/html/log/system_*.log

# PHP-Fehlerlog
tail -50 /var/log/php/error.log
```

## Windows

Die hier beschriebenen Bash-Scripte funktionieren unter Windows nicht. Lege gleichwertige Batch- oder PowerShell-Scripte an und nutze für die Automatisierung die Windows-Aufgabenplanung. Die Befehle der `console.php` bleiben gleich, nur der Aufruf unterscheidet sich:

```powershell
php C:\i-doit\console.php search-index --user admin --password admin --tenantId 1
```

Siehe auch [Automatisierung und Cronjobs unter Windows](../automatisierung-und-integration/automatisierung-und-cronjobs.md).
