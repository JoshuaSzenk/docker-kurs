# Kapitel 3: Basic Docker Commands

### 1. `docker pull` – Images herunterladen
* **Zweck:** Lädt ein Docker-Image aus einer Registry (standardmäßig **Docker Hub**) lokal auf den Docker-Host (`dockerd`), damit daraus Container gestartet werden können.
* **Syntax:**
  ```bash
  docker pull [OPTIONS] IMAGE[:TAG|@DIGEST]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker pull ubuntu              # Lädt die neueste Version (Tag: latest)
  docker pull ubuntu:20.04        # Lädt gezielt Ubuntu Version 20.04
  docker pull --all-tags ubuntu   # Lädt alle verfügbaren Tags/Versionen des Images herunter
  ```
  * `:TAG` gibt die konkrete Version/Variante an; ohne Tag nutzt Docker automatisch `:latest`.
  * `--all-tags` lädt alle verfügbaren Tags eines Images (in der Praxis selten nötig, da es viel Speicher und Zeit kostet).

### 2. `docker images` – Lokale Images auflisten
* **Zweck:** Zeigt alle Docker-Images an, die aktuell lokal auf deinem Docker-Host gespeichert sind (inklusive Repository, Tag, Image-ID, Erstellungszeitraum und Größe).
* **Syntax:**
  ```bash
  docker images [OPTIONS]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker images     # Listet alle lokal vorhandenen Images auf dem Host auf
  docker images -q  # Gibt nur die Image-IDs aus (praktisch für Skripte oder Weiterverarbeitung)
  ```
  * In neueren Docker-Versionen (`containerd`) sind die Spalten moderner aufgebaut (`IMAGE`, `ID`, `DISK USAGE`, `CONTENT SIZE`, `EXTRA` mit z. B. `U` für *in use*) – das ist normal und kein Fehler.

### 3. `docker ps` – Container anzeigen
* **Zweck:** Listet Container auf dem Docker-Host inklusive wichtiger Details wie Container-ID, Name, Status, Image, Ports und Laufzeit auf.
* **Syntax:**
  ```bash
  docker ps [OPTIONS]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker ps        # Zeigt nur aktuell laufende Container
  docker ps -a     # Zeigt alle Container (inkl. gestoppter/beendeter)
  docker ps --all  # Identisch zu -a (ausgeschriebene Variante)
  ```
  * Ohne Option siehst du nur aktive Container; mit `-a` bzw. `--all` auch beendete Container (wie z. B. `hello-world` nach dem Durchlauf).