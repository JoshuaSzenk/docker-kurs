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