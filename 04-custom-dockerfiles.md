# Kapitel 4: Custom Dockerfiles

## 1. `Dockerfile`, `FROM` & `docker build`
* Ein `Dockerfile` ist ein Bauplan mit Anweisungen, aus dem `docker build` automatisiert ein Image erzeugt.
* `FROM <image>[:tag]` legt das Basis-Image fest (ohne Tag = `:latest`); nachfolgende Anweisungen bauen darauf auf.
* `MAINTAINER` ist veraltet (heute eher `LABEL maintainer="..."`), `CMD` definiert den Startbefehl.

```dockerfile
FROM ubuntu
MAINTAINER John Doe
RUN apt-get update
CMD ["echo", "Hello from DolfinED"]
```

---

## 2. Layers, `RUN` & `docker history`
* Ein Image besteht aus **Layers** (Schichten) – jede Anweisung erzeugt bzw. entspricht einem Layer und profitiert beim erneuten Build vom Layer-Cache.
* `RUN <command>` führt Befehle während des Builds aus und speichert das Ergebnis als neuen Layer.
* Mehrere `RUN`-Befehle mit `&&` und `\` bündeln spart Layers und sorgt dafür, dass der nächste Schritt nur bei Erfolg läuft:

```dockerfile
# Besser: nur 1 Layer statt 2 separater RUN-Layers
RUN apt-get update && apt-get install -y \
    vim \
    git
```

* Mit `docker history <image name>` lässt sich der Layer-Aufbau eines Images (Befehle, Alter, Größe) einsehen, z. B. `docker history nginx`.

## 3. Startbefehl mit `CMD` & Unterschied zu `RUN`
* **`CMD`** legt den Standardbefehl fest, der **beim Starten des Containers** (*Runtime*) ausgeführt wird.
* Pro `Dockerfile` sollte es nur **ein** `CMD` geben (bei mehreren gilt nur das letzte).
* Ein `CMD` lässt sich beim `docker run`-Aufruf überschreiben (z. B. wenn du stattdessen `/bin/bash` übergibst).
* **Syntax (Exec-Form):** `CMD ["executable", "param1", "param2"]`
  ```dockerfile
  CMD ["echo", "Hello from DolfinED"]   # Gibt beim Container-Start den Text aus
  CMD ["python", "app.py"]              # Startet beim Container-Start die Python-App
  ```[cite: 12]

| Kriterium | `RUN` | `CMD` |
| :--- | :--- | :--- |
| **Zeitpunkt** | **Build Time** (beim Bauen des Images) | **Runtime** (beim Starten des Containers) |
| **Aufgabe** | Installiert Pakete/Apps & erzeugt neue Image-Layers | Startet den eigentlichen Prozess/Befehl im Container |

---

## 4. Images bauen mit `docker build`
* **Syntax:** `docker build [OPTIONS] PATH | URL | -`
* **`PATH` (Build-Kontext):** Das Verzeichnis mit den Dateien für den Build – meistens `.` (aktuelles Verzeichnis). Standardmäßig sucht Docker dort nach einer Datei namens `Dockerfile`[cite: 14].
* **Wichtige Flags & Beispiele:**
  ```bash
  # Baut das Image "myapp" aus dem Dockerfile im aktuellen Verzeichnis (.)
  docker build -t myapp .

  # Abweichender Dateiname/Pfad (-f) und eigener Build-Kontext (/imagefiles)
  docker build -f files/test.txt -t image3 /imagefiles

  # Mit vollständigen (absoluten) Pfaden
  docker build -f /home/ubuntu/apps/imagefiles/test.txt -t image3 /home/ubuntu/build/contextfiles/app1
  ```
  * `-t <name>[:tag]`: Vergibt einen Namen (und optional einen Tag) für das gebaute Image[cite: 14].
  * `-f <pfad>`: Gibt eine abweichende Dockerfile-Datei an, falls sie nicht `Dockerfile` heißt oder woanders liegt.
  * **Build-Kontext (`PATH`):** Alle Dateien, die während des Builds ins Image kopiert werden sollen, müssen innerhalb dieses Kontext-Ordners liegen.

  ## 5. Ports dokumentieren mit `EXPOSE`
* `EXPOSE <port>` ist **rein informativ** (eine Art Dokumentation für Entwickler und Tools) – der Port wird dadurch **nicht** automatisch nach außen für den Host geöffnet oder veröffentlicht.
* Damit der Container von außen erreichbar ist, musst du den Port beim Starten weiterhin explizit freigeben (z. B. mit `docker run -p 8080:80 ...`).
* Hilfreich für Orchestrierungs- und Automatisierungs-Tools (wie Docker Compose, Swarm oder Kubernetes), die daraus Konfigurationen ableiten können.

---

## 6. Dateien ins Image kopieren mit `COPY`
* `COPY <src> <dest>` kopiert Dateien oder Verzeichnisse vom Host (`<src>`) in das Dateisystem des Images/Containers (`<dest>`).
* **Wichtige Regel:** Es können **nur Dateien aus dem Build-Kontext** kopiert werden (also aus dem Ordner, den du `docker build` übergibst – nicht von beliebigen Orten auf dem Host).
* **Syntax & Beispiele:**
  ```dockerfile
  # Kopiert den Inhalt des Ordners 'app/utils' nach '/app/code/utils' im Image
  COPY app/utils /app/code/utils

  # Kopiert die einzelne Datei 'app/main.py' in den Ordner '/app/code/' im Image
  COPY app/main.py /app/code/
  ```
  * *Hotelbuchungs-Analogie:* Während `RUN` die Küche (Laufzeitumgebung) einrichtet, bringt `COPY` dein eigenes Rezeptbuch und deine Zutaten (deinen App-Code) vom Host in das Image.

## 7. Arbeitsverzeichnis festlegen mit `WORKDIR`
* `WORKDIR </path>` legt das aktuelle Arbeitsverzeichnis im Image/Container fest (ähnlich wie `mkdir` + `cd`). Existiert der Ordner noch nicht, erstellt Docker ihn automatisch.
* Alle nachfolgenden Anweisungen (`RUN`, `CMD`, `COPY`, `ADD`) werden direkt in diesem Verzeichnis ausgeführt.
* Mehrere `WORKDIR`-Anweisungen sind möglich – das zuletzt gesetzte Verzeichnis ist der Startordner beim Container-Start:
  ```dockerfile
  FROM python:3.10-slim
  WORKDIR /usr/src/app
  COPY app/utils /usr/src/app/code/utils
  COPY app/main.py /usr/src/app/code/
  WORKDIR /usr/src/app/code
  CMD ["python3", "main.py"]
  ```[cite: 15, 16]

---

## 8. Umgebungsvariablen setzen mit `ENV`
* `ENV <key>=<value>` (oder `ENV <key> <value>`) definiert Umgebungsvariablen und Standardwerte im Container.
* Diese Standardwerte lassen sich beim Container-Start (`docker run -e ...`) flexibel überschreiben, ohne das Image neu bauen zu müssen:
  ```dockerfile
  FROM alpine
  RUN apk add --no-cache iputils curl
  ENV action=ping
  ENV target=8.8.8.8
  # Shell ("sh -c") sorgt dafür, dass Variablen ($action,$target) aufgelöst werden
  CMD ["sh", "-c", "exec $action$target"]
  ```
  * Standard-Start (`docker run myimage`): führt `ping 8.8.8.8` aus.
  * Überschrieben (`docker run -e action=curl -e target=10.10.1.1 myimage`): führt `curl 10.10.1.1` aus.
  * *Hotelbuchungs-Analogie:* Mit `ENV` hinterlegst du Standard-Einstellungen (z. B. `DB_HOST=localhost`), die du beim Starten auf dem Server per `-e` einfach auf die echte Datenbank umstellst.

---

## 9. Metadaten hinzufügen mit `LABEL`
* `LABEL key="value"` fügt dem Image beschreibende Metadaten hinzu (z. B. Autor/Owner, Version, Beschreibung oder Umgebung) und ersetzt das veraltete `MAINTAINER`.
* Beispiel:
  ```dockerfile
  LABEL Owner="DolfinED Academy Team <team@support.dolfined.com>"

### Kurz-Zusammenfassung: Was macht Kapitel 4?
In Kapitel 4 wechselst du vom reinen Nutzen fertiger Images hin zum **eigenen Image-Bau per `Dockerfile`**:

* **Bauplan & Build:** Du schreibst in ein `Dockerfile` als Text-Rezept, wie dein Image aufgebaut sein soll, und erzeugst daraus mit `docker build` (inkl. Build-Kontext, `-t` und `-f`) ein fertiges Image.
* **Schichten & Inspection:** Jede Anweisung erzeugt Layers; mehrere `RUN`-Befehle bündelst du mit `&&` und `\`, um Schichten zu sparen, und prüfst den Aufbau mit `docker history`.
* **Die wichtigsten Instruktionen:**
  * `FROM` legt das Basis-Image fest, `LABEL` ergänzt Metadaten.
  * `WORKDIR` definiert das Arbeitsverzeichnis, `COPY` holt Dateien aus dem Build-Kontext ins Image.
  * `ENV` setzt Standard-Umgebungsvariablen (überschreibbar zur Laufzeit mit `-e`), `EXPOSE` dokumentiert Ports rein informativ.
* **Build Time vs. Runtime:** `RUN` läuft **beim Bauen** des Images (z. B. Pakete installieren), `CMD` legt den Befehl fest, der **beim Starten** des Containers läuft.
