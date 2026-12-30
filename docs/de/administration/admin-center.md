---
title: Admin-Center
description: Das Admin-Center ist die zentrale, mandantenübergreifende Administrationsoberfläche von i-doit.
icon: admin-center
status:
lang: de
---

# Admin-Center

Das Admin-Center ist die zentrale, mandantenübergreifende Administrations-Oberfläche von i-doit. Hier konfigurierst du systemweite Einstellungen, verwaltest Mandanten und Lizenzen und installierst Add-ons.

!!! tip "Add-ons und Subskriptionen sind nun auch über das [Add-on & Subscription Center](add-on-and-subscription-center.md) verwaltbar."

## Zugangsdaten und Anmeldung

Für das Admin-Center gelten **separate Zugangsdaten** — nicht dein normaler i-doit Login. Du legst sie bei der [Installation von i-doit](../installation/manuelle-installation/setup.md) fest.

Du erreichst das Admin-Center auf zwei Wegen:

1. Über den Link **Admin-Center** unterhalb der i-doit Login-Maske
2. Direkt über die URL `https://deine-instanz/admin/`

[![Anmeldung](../assets/images/de/administration/admin-center/1-ac.png)](../assets/images/de/administration/admin-center/1-ac.png)

!!! warning "Passwort vergessen?"
    Wenn du dich nicht mehr einloggen kannst, kann das Passwort nur über das [i-doit console utility](../automatisierung-und-integration/cli/index.md) zurückgesetzt werden.

!!! info "Englische Oberfläche"
    Das Admin-Center ist vollständig auf Englisch gehalten.

## Übersicht (Home)

Zeigt die installierte i-doit-Version. Unter **Actions** kannst du das **i-doit environment info file** herunterladen — eine XML-Datei mit Systemeinstellungen, die beim [Troubleshooting](troubleshooting/index.md) sehr hilfreich ist.

[![Übersicht](../assets/images/de/administration/admin-center/3-ac.png)](../assets/images/de/administration/admin-center/3-ac.png)

## Mandanten (Tenants)

Hier verwaltest du Mandanten — relevant bei Multi-Mandanten-Lizenzen. Du kannst neue Mandanten erzeugen, bestehende (de-)aktivieren oder löschen.

!!! warning "Ein gelöschter Mandant lässt sich nur über ein [Backup](../wartung-und-betrieb/daten-sichern-und-wiederherstellen/index.md) wiederherstellen."

[![Mandanten](../assets/images/de/administration/admin-center/4-ac.png)](../assets/images/de/administration/admin-center/4-ac.png)

## Lizenzen (Licenses)

Hier spielst du deine [Lizenz](../wartung-und-betrieb/lizenzierung.md) ein.

[![Lizenzen](../assets/images/de/administration/admin-center/5-ac.png)](../assets/images/de/administration/admin-center/5-ac.png)

## Add-ons

Hier installierst und verwaltest du [i-doit Add-ons](../i-doit-add-ons/index.md).

[![Add-ons](../assets/images/de/administration/admin-center/6-ac.png)](../assets/images/de/administration/admin-center/6-ac.png)

## System settings

[![Admin Center System Settings](../assets/images/de/administration/admin-center-system-settings.png)](../assets/images/de/administration/admin-center-system-settings.png)

!!! info "Seit i-doit v25"
    Die system-weiten Einstellungen sind seit Version 25 ins Admin Center gewandert. Mandanten-spezifische Einstellungen findest du weiterhin unter [Verwaltung → Experteneinstellungen](verwaltung/mandanten-name-verwaltung/experteneinstellungen.md).

### Login

| Einstellung                   | Beschreibung                                                                                                                                      |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Welcome message for login** | Text der auf der Anmeldeseite angezeigt wird — z.B. "Wartungsfenster: Sonntag 02:00-06:00 Uhr" oder Hinweise für neue Benutzer. HTML ist möglich. |

### Proxy

Wenn deine i-doit-Installation keinen direkten Internetzugang hat (z.B. für Lizenzprüfung oder das Add-on & Subscription Center), konfiguriere hier den HTTP-Proxy.

| Einstellung           | Beschreibung                                |
| --------------------- | ------------------------------------------- |
| **Active**            | Proxy aktivieren/deaktivieren               |
| **Host/IP-Address**   | Hostname oder IP des Proxy-Servers          |
| **Port**              | Proxy-Port (Standard: 3128 für Squid)       |
| **Username/Password** | Falls der Proxy Authentifizierung erfordert |
| **Verify SSL certificate** | Prüft das TLS-Zertifikat der Gegenstelle bei ausgehenden Verbindungen über den Proxy und den Updater (Standard: **Yes**). Ersetzt dein Proxy Zertifikate durch ein eigenes Zertifikat, sorge dafür, dass der Server diesem Zertifikat vertraut, statt die Option auf **No** zu setzen. |

### SMTP

E-Mail-Konfiguration für [Benachrichtigungen](../auswertungen/benachrichtigungen.md), Passwort-Reset-Mails und Wartungsvertrag-Erinnerungen. Ohne korrekte SMTP-Konfiguration werden **keine E-Mails** versendet.

| Einstellung                | Beschreibung                                                                                   |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| **SMTP Host**              | Hostname des Mailservers, z.B. `smtp.firma.de`                                                 |
| **SMTP Port**              | Port — `587` für STARTTLS (empfohlen), `465` für SSL, `25` für unverschlüsselt                 |
| **SMTP Username/Password** | Zugangsdaten für den Mailserver                                                                |
| **SMTP TLS**               | TLS-Verschlüsselung aktivieren — **unbedingt einschalten** wenn dein Mailserver es unterstützt |
| **Sender**                 | Absender-Adresse, z.B. `idoit@firma.de`. Muss vom Mailserver akzeptiert werden.                |
| **Name**                   | Anzeigename des Absenders, z.B. `i-doit CMDB`                                                  |
| **Timeout**                | Verbindungs-Timeout in Sekunden (Standard: 60)                                                 |
| **SMTP Debug**             | Bei `Yes` werden SMTP-Dialoge ins Log geschrieben — hilfreich wenn Mails nicht ankommen        |
| **Subject prefix**         | Wird jedem Betreff vorangestellt, z.B. `[i-doit]`. Hilft beim Filtern in Outlook/Thunderbird.  |

!!! tip "Verbindung testen"
    Unter der SMTP-Konfiguration gibt es einen **Test**-Button. Nutze ihn nach jeder Änderung um sicherzustellen, dass Mails tatsächlich versendet werden.

### Security

| Einstellung    | Beschreibung                                                                                                                                                                           |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CSRF-Token** | Schutz gegen Cross-Site Request Forgery. Bei `Yes` (Standard) wird bei jedem Formular ein Token geprüft. **Nicht deaktivieren** — es sei denn, ein Add-on hat Kompatibilitätsprobleme. |

### Session

| Einstellung         | Beschreibung                                                                                                                                                                                 |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Session timeout** | Nach wie vielen Sekunden Inaktivität wird der Benutzer automatisch abgemeldet. Standard: `3600` (1 Stunde). In sicherheitskritischen Umgebungen auf `1800` (30 Minuten) oder weniger setzen. |

### Single Sign On

| Einstellung         | Beschreibung                                                                                                                                                |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Active**          | SSO aktivieren/deaktivieren. Voraussetzung: ein [SSO-Verfahren](../benutzerauthentifizierung-und-verwaltung/sso-vergleich/index.md) muss konfiguriert sein. |
| **Default tenant**  | Welcher Mandant bei SSO-Anmeldung automatisch ausgewählt wird                                                                                               |
| **Use Domain Part** | Bei `Yes` wird der Benutzername mit der Domain (z.B. `tester@i-doit.com`) für den Login verwendet                                                           |

### System Parameters

| Einstellung                | Beschreibung                                                                                                 |
| -------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **PHP Timezone**           | Zeitzone für Datumsanzeigen, z.B. `Europe/Berlin`. Muss mit der PHP-Zeitzone des Servers übereinstimmen.     |
| **File upload directory**  | Verzeichnis für hochgeladene Dateien. Standard: `upload/files/` relativ zum i-doit Installationsverzeichnis. |
| **Image upload directory** | Verzeichnis für hochgeladene Bilder (Objektbilder, Floorplan-Bilder).                                        |

### User interface

| Einstellung                           | Beschreibung                                                                          |
| ------------------------------------- | ------------------------------------------------------------------------------------- |
| **Wiki URL**                          | URL zu einem externen Wiki. Wird in der Oberfläche als Link angezeigt.                |
| **Sortfunction for login tenantlist** | Sortierung der Mandantenliste auf der Login-Seite: nach Titel oder benutzerdefiniert. |

## Expert settings (system-weit)

Über den Link **Expert settings** oben rechts auf der System-Settings-Seite erreichst du die system-weiten Key/Value-Experteneinstellungen. Hier sind die wichtigsten:

### Rechtesystem

| Key                            | Standard | Was passiert wenn du es änderst?                                                                                                                                                                                   |
| ------------------------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `auth.active`                  | `1`      | Bei `0` wird das **gesamte Rechtesystem deaktiviert** — jeder Benutzer kann alles sehen und bearbeiten. Nur in Notfällen verwenden, z.B. wenn du dich durch eine fehlerhafte Rechtekonfiguration ausgesperrt hast. |
| `api.authenticated-users-only` | `1`      | Bei `1` müssen API-Anfragen mit gültigen Benutzerdaten (Basic Auth) authentifiziert werden — nicht nur mit dem API-Key. **Empfohlen** für Produktionsumgebungen.                                                   |

### CMDB-Verhalten

| Key                                           | Standard         | Was passiert wenn du es änderst?                                                                                                          |
| --------------------------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `cmdb.quickpurge`                             | `0`              | Bei `1` können Objekte **direkt und unwiderruflich gelöscht** werden — ohne Archivieren → Löschen → Purgen. **Gefährlich in Produktion.** |
| `cmdb.unique.hostname`                        | `0`              | Bei `1` werden doppelte Hostnamen verhindert.                                                                                             |
| `cmdb.unique.ip-address`                      | `0`              | Bei `1` werden doppelte IP-Adressen verhindert. **Empfohlen.**                                                                            |
| `cmdb.unique.object-title`                    | `0`              | Bei `1` müssen Objektnamen eindeutig sein.                                                                                                |
| `cmdb.unique.layer-2-net`                     | `0`              | Bei `1` werden doppelte VLAN-IDs verhindert.                                                                                              |
| `cmdb.limits.obj-browser.objects-in-viewmode` | `8`              | Maximale Anzahl Objekte im Objekt-Browser.                                                                                                |
| `cmdb.limits.port-lists-vlans`                | `5`              | Wie viele VLANs in der Portliste angezeigt werden.                                                                                        |
| `cmdb.object.title.cable-prefix`              | `KABEL_DEFAULT_` | Prefix für automatisch generierte Kabel-Objektnamen.                                                                                      |
| `cmdb.objtype.X.auto-inventory-no`            | (leer)           | Muster für automatische Inventarnummern. Ersetze `X` durch die Objekttyp-ID. Beispiel: `SRV-%COUNTER%` → `SRV-001`.                       |

### Sicherheit und Passwörter

| Key                           | Standard | Was passiert wenn du es änderst?                                                                                     |
| ----------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------- |
| `security.passwort.minlength` | (leer)   | Mindestlänge für Benutzerpasswörter. Setze diesen Wert in Produktionsumgebungen auf mindestens **8**, besser **12**. |
| `system.verify-ip-between-requests` | `1` | i-doit bindet die Session an den Client: Bei jeder Anfrage wird geprüft, ob IP-Adresse und Browser (User Agent) noch zu den Werten vom Login passen. Bei einer Abweichung wird die Session beendet und der Benutzer abgemeldet. Seit i-doit 33 kannst du diese Prüfung mit diesem Key abschalten. Setze den Wert auf `0`, wenn sich die IP-Adresse des Clients zwischen den Anfragen ändern kann, zum Beispiel im Mobilfunknetz, über ein VPN, beim Wechsel zwischen IPv4 und IPv6 oder wenn dein Proxy oder Load Balancer den Header `X-Forwarded-For` nicht weitergibt. Der Key ist erst gelistet, wenn du ihn anlegst: Trage Key und Wert in die leere Zeile am Ende der Tabelle ein und speichere. |

### Begrenzung der Login-Versuche

Mit diesen Schlüsseln steuerst du, wie i-doit den Login nach zu vielen Fehlversuchen sperrt. Fehlversuche werden je Benutzername und je IP-Adresse gezählt. Der Login des Admin-Centers ist ebenfalls geschützt.

| Key | Standard | Was passiert wenn du es änderst? |
|-----|---------|----------------------------------|
| `system.security.login-throttle.active` | `1` | Bei `0` werden fehlgeschlagene Logins nicht mehr begrenzt. |
| `system.security.login-throttle.max-attempts` | `5` | Anzahl der Fehlversuche, nach denen der Login gesperrt wird. |
| `system.security.login-throttle.window` | `300` | Zeitraum in Sekunden, in dem Fehlversuche gezählt werden. |
| `system.security.login-throttle.lockout` | `900` | Dauer der Sperre in Sekunden. |
| `system.security.login-throttle.trusted-proxies` | (leer) | Kommagetrennte IP-Adressen vertrauenswürdiger Reverse Proxies. Nur bei Anfragen von diesen Adressen wird die IP-Adresse des Clients aus dem Header `X-Forwarded-For` übernommen. Läuft i-doit hinter einem Reverse Proxy und ist der Schlüssel leer, teilen sich alle Benutzer die IP-Adresse des Proxys. |

#### Was Benutzer bei einer Sperre sehen

Bis zur Grenze zeigt der Login bei jedem Fehlversuch die übliche Meldung **Invalid username or password!**. Ist die Grenze erreicht, lehnt i-doit jeden weiteren Versuch ab, auch mit dem richtigen Passwort, und zeigt die Meldung **Too many failed login attempts. Please try again later.** Die Meldung erscheint immer auf Englisch.

[![Login-Sperre nach zu vielen Fehlversuchen](../assets/images/de/administration/admin-center/login-sperre.png)](../assets/images/de/administration/admin-center/login-sperre.png)

- i-doit antwortet während der Sperre mit dem HTTP-Status `429` und nennt im Header `Retry-After` die verbleibende Zeit in Sekunden.
- Weitere Versuche während der Sperre verlängern sie nicht.
- Eine erfolgreiche Anmeldung vor Erreichen der Grenze setzt den Zähler zurück.
- Weil auch je IP-Adresse gezählt wird, sperrt i-doit nach zu vielen Fehlversuchen von einer IP-Adresse alle Benutzer, die sich von dieser Adresse anmelden, zum Beispiel hinter einem gemeinsamen Proxy oder NAT. Die Fehlversuche aller dieser Benutzer zählen dabei zusammen.

#### Sperre vorzeitig aufheben

Die Sperre endet nach der eingestellten Dauer von selbst. Eine Schaltfläche zum Entsperren einzelner Benutzer gibt es nicht. Muss sich ein gesperrter Benutzer sofort anmelden, gehst du so vor:

1. Melde dich im Admin-Center an und öffne **System settings → Expert settings**.
2. Setze `system.security.login-throttle.active` auf `0` und speichere. Der Login ist sofort wieder möglich.
3. Setze den Wert danach wieder auf `1`.

!!! warning "Die Sperre wird dabei nicht gelöscht"
    Solange der Schlüssel auf `0` steht, ist der Login gar nicht geschützt. Die bestehende Sperre bleibt gespeichert: Schaltest du den Schutz wieder ein, bevor sie abgelaufen ist, gilt sie bis zu ihrem Ablauf weiter.

#### Login des Admin-Centers

Das Admin-Center zählt Fehlversuche getrennt vom normalen Login und nur je IP-Adresse. Nach zu vielen Fehlversuchen erscheint die Meldung **Too many failed attempts. Please try again later.** Mit dem richtigen Passwort kommst du auch während der Sperre hinein. Du kannst dich als Administrator also nicht selbst aussperren.

### Logging und Debug

| Key                   | Standard | Was passiert wenn du es änderst?                                                                                              |
| --------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `ldap.debug`          | `1`      | LDAP-Debug-Logging. Bei `0` deaktiviert — spart Log-Volumen in Produktion.                                                    |
| `logbook.changes`     | `1`      | Bei `0` werden Änderungen nicht mehr im Logbuch protokolliert. **Nicht deaktivieren** — du verlierst die Nachvollziehbarkeit. |
| `logging.cmdb.import` | `1`      | Logging von Import-Vorgängen (CSV, JDisc).                                                                                    |
| `debug-bar.enabled`   | `1`      | PHP Debug Bar anzeigen. In Produktion auf `0` setzen.                                                                         |

### GUI und E-Mail-Templates

| Key                          | Standard               | Beschreibung                                              |
| ---------------------------- | ---------------------- | --------------------------------------------------------- |
| `gui.empty_value`            | (leer)                 | Darstellung leerer Felder in der UI, z.B. `—` oder `n/a`. |
| `gui.wysiwyg`                | `1`                    | WYSIWYG-Editor für Beschreibungsfelder aktivieren.        |
| `email.template.maintenance` | (Template)             | E-Mail-Vorlage für Wartungsvertrag-Benachrichtigungen.    |
| `email.template.password`    | `Ihr Passwort lautet:` | E-Mail-Text beim Passwort-Versand.                        |
| `maxlength.dialog_plus`      | `110`                  | Maximale Zeichenlänge für Dialog+-Einträge.               |

## Konfiguration (Config)

Hier änderst du drei grundlegende Einstellungen:

- **Admin-Center Credentials** — Zugangsdaten zum Admin-Center ändern
- **Security configuration** — Verschlüsselungsmethode auswählen
- **Connection to i-doit System Database** — Datenbankzugangsdaten ändern

[![Konfiguration](../assets/images/de/administration/admin-center/7-ac.png)](../assets/images/de/administration/admin-center/7-ac.png)

!!! tip "Notfall-Zugang"
    Im Notfall kannst du die Datenbankeinstellungen direkt in der Datei `src/config.inc.php` im Installationsverzeichnis ändern. Bei einem [Update](../wartung-und-betrieb/update-einspielen.md) legt i-doit automatisch ein Backup dieser Datei an.
