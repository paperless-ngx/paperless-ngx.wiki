# Noob Documentation in German for First Docker Image Using :+1: 

Paperless-NGX besteht aus diversen Einzelserverkomponenten,
damit man mit diesem Docker-Image die erste Einrichtung schafft, habe ich diese Kleine Anleitung erstellt.

Ihr Benötigt erst ein aktuelles Image des Redis Images, im nächsten Schritt benötigt ihr das Image von:
paperless-ngx/paperless-ngx

Bis das System angepasst ist an eure Bedürnisse müsst ihr wie ich weitere Parameter Suchen.

Und folgende Parameter sind an zu passen:

## Image

Name: `paperlessngx/paperless-ngx:latest`

Registrierung: `Docker Hub`

Neustartrichtlinie: `Sofern nicht gestoppt`

Automatisch entfernen: `Deaktiviert`

## Befehle
Befehl: `/usr/local/bin/paperless_cmd.sh`

Einstiegspunkt: `/sbin/docker-entrypoint.sh`

Interaktive Prozesse (-i): `Aktiviert`

TTY-Prozesse (-t): `Aktiviert`

## Netzwerk
Netzwerkmodus: `Bridge`

Virtueller Switch/Schnittstelle: Adapter 1+2 - Virtual Switch 3 (x.x.x.x) = euer Neztwerk

## Umgebung

|Variable|Wert||
|---|---|---|
|GPG_KEY|<value>|vorgegeben|
|LANG|de.DE_.UTF-8|Ändern auf Eure Systemsprache|
|PAPERLESS_ADMIN_PASSWORD|EuerAdminPW|Ändern auf euren Wert|
|PAPERLESS_ADMIN_USER|admin|Ändern auf euren Wert|
|PAPERLESS_OCR_LANGUAGE|deu+eng|OCR Sprache anpassen|
|PAPERLESS_REDIS|redis://x.x.x.x:6379|Ändern auf euren Redis Server|
|PAPERLESS_TIME_ZONE|Europe/Berlin|Ändern auf eure Zeitzone|
|PATH|/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin||
|PYTHON_GET_PIP_SHA256|<Value>|vorgegeben|
|PYTHON_GET_PIP_URL|https://github.com/pypa/get-pip/raw/0d8570dc44796f4369b652222cf176b3db6ac70e/public/get-pip.py||
|PYTHON_PIP_VERSION|22.0.4|Muss i.d.r. nicht gesetzt werden|
|PYTHON_SETUPTOOLS_VERSION|58.1.0|Muss i.d.r. nicht gesetzt werden|
|PYTHON_VERSION|3.9.16|Muss i.d.r. nicht gesetzt werden|

## LABELS

|||
|---|---|
|org.opencontainers.image.authors|paperless-ngx team <hello@paperless-ngx.com>|
|org.opencontainers.image.created|2023-05-15T15:22:03.551Z|
|org.opencontainers.image.description|A community-supported supercharged version of paperless: scan, index and archive all your physical documents|
|org.opencontainers.image.documentation|https://docs.paperless-ngx.com/|
|org.opencontainers.image.licenses|GPL-3.0|
|org.opencontainers.image.revision|3e129763c799a7141e5ecd04862c0160caeeef5b|
|org.opencontainers.image.source|https://github.com/paperless-ngx/paperless-ngx|
|org.opencontainers.image.title|paperless-ngx|
|org.opencontainers.image.url|https://github.com/paperless-ngx/paperless-ngx|
|org.opencontainers.image.version|1.14.5|

## Speicher

An euer System anpassen

|Volume-/Host-Pfad|Container-Pfad|Berechtigungen|
|---|---|---|
|/HostData/HostFreigabe/Scan_Neu|/usr/src/paperless/consume|Beschreibbar|
|/HostData/HostFreigabe/media|/usr/src/paperless/media|Beschreibbar|
|/HostData/HostFreigabe/export|/usr/src/paperless/export|Beschreibbar|
|/HostData/HostFreigabe/data|/usr/src/paperless/data|Beschreibbar|

## Laufzeit

Laufzeit: `runc`

Privilegierter Modus: `Deaktiviert`

## Ressourcen
CPU-Limit: `Unbegrenzt`

Arbeitsspeicherlimit: `Unbegrenzt`

Arbeitsspeicherreservierung: `Unbegrenzt`