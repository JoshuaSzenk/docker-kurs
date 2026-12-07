# Kapitel 1: Grundlagen & Architektur

## Warum Docker?

* **Environment Reproducibility (Reproduzierbarkeit):** Jeder erhält *exakt* dasselbe Setup – kein „Auf meinem Rechner funktioniert es“-Problem mehr.
* **Dependency Management (Abhängigkeitsverwaltung):** Keine Konflikte zwischen Bibliotheken, Python/Conda-Probleme oder betriebssystemspezifische Fehler mehr.
* **Portability (Portabilität):** Container laufen auf jeder Maschine, auf der Docker installiert ist (Entwickler-Laptop, eigener Server, Cloud-Instanz).
* **Version Control for Environments (Versionskontrolle für Umgebungen):** Da `Dockerfiles` einfache Textdateien sind, lassen sie sich problemlos in Git versionieren.

## Virtualisierung & Virtuelle Maschinen (VMs)
* **Mehrere Systeme auf einer Hardware:** Ein physischer Server kann über einen **Hypervisor** mehrere VMs mit eigenen Betriebssystemen (z. B. Linux, Windows) ausführen.
* **Isolation:** VMs laufen voneinander getrennt.
* **Snapshots / Backups:** Da eine VM im Wesentlichen aus Dateien besteht, lassen sich Zustände sichern – allerdings sind VMs oft viele GB groß, weil jedes OS extra mitläuft.

* **VM-Architektur & Ressourcen:** Der Hypervisor teilt die physische Hardware in virtuelle Komponenten auf (`vCPU`, `vRAM`, `vDisk`, `vNIC`). Jede VM benötigt dadurch ein eigenes komplettes **Guest OS**, was viel Speicherplatz und Arbeitsspeicher kostet.

### Nachteile / Probleme von Virtuellen Maschinen (VMs - Issues)
* **Schwerfällig (Heavyweight):** Langsamer Start, da jedes Mal ein komplettes Betriebssystem hochfahren muss.
* **Begrenzte Skalierbarkeit:** Wegen hohem RAM- und Speicherbedarf lassen sich nur begrenzt viele VMs parallel betreiben.
* **Schlechte Dev/Test/Prod-Parität:** Entwicklungs-, Test- und Produktivumgebungen weichen oft leicht voneinander ab, was zu unerwarteten Fehlern führt.
* **Redundanter OS-Overhead:** Jede VM bringt ihr eigenes komplettes Betriebssystem mit – selbst wenn auf dem Server schon dasselbe OS läuft.
* **Ineffizientes Image-Management:** VM-Images sind riesig (oft viele GB) und unhandlich beim Teilen oder Aktualisieren.
* **Geringe Portabilität:** Abhängig vom jeweiligen Hypervisor und der Umgebung; weniger flexibel als leichte Container.

## Container – Eigenschaften & Aufbau

* **Kein separates Betriebssystem nötig:** Container teilen sich das Host-Betriebssystem statt ein eigenes komplettes OS mitzubringen.
* **Isoliert & eigenständig:** Jeder Container läuft in seiner eigenen gekapselten Umgebung.
* **Schnelles Erstellen & Löschen:** Startet und stoppt deutlich schneller als klassische VMs.
* **Wiederholbar (Repeatable):** Lässt sich beliebig oft mit exakt demselben Ergebnis starten.
* **Portabel:** Läuft zuverlässig auf unterschiedlichen Rechnern und Umgebungen mit Docker.
* **Leicht skalierbar:** Durch geringen Ressourcenbedarf lassen sich bei Bedarf schnell weitere Instanzen hochfahren.

### Was steckt im Container?
* **Code:** Die eigentliche Anwendung.
* **Runtime Engine:** Die Laufzeitumgebung, die den Code ausführt.
* **Dependencies:** Benötigte Bibliotheken und Pakete für konsistente Umgebungen.
* **Configuration:** Einstellungen und Umgebungsparameter für den Betrieb.

### Vergleich: Virtuelle Maschinen (VMs) vs. Container

| Kriterium | Virtuelle Maschinen (VMs) | Container |
| :--- | :--- | :--- |
| **Startzeit & Größe** | Schwerfällig (langsamer Start) | Leichtgewichtig (Start in Millisekunden) |
| **Skalierbarkeit** | Begrenzt | Schnellere Skalierung |
| **Portabilität** | Gering | Sehr hoch (exzellent) |
| **Betriebssystem / Kernel** | Redundanter OS-Overhead (eigenes Guest OS) | Teilen sich den Kernel des Host-Betriebssystems |
| **Image-Management** | Ineffizient | Effizient |
| **Dev/Test/Prod & CI/CD** | Schlechte Dev/Test/Prod-Parität | Sehr gut geeignet für CI/CD |

## Docker-Architektur

* **Docker Client (Command CLI):** Schickt Befehle wie `docker pull`, `docker run` oder `docker build` an den Daemon.
* **Host:** Der Rechner/Server, auf dem Docker läuft – inklusive **Daemon** (`dockerd`), lokal gespeicherten **Images** und laufenden **Containern**.
* **Docker Daemon (`dockerd`):** Läuft im Hintergrund auf dem Host, baut Images, lädt sie herunter und erstellt/verwaltet Container.
* **Docker Registry (z. B. Docker Hub):** Zentrales Lager für Images zum Herunterladen (`pull`) und Bereitstellen (`push`).

### Wie Container intern gestartet werden (`dockerd` → `containerd` → `runC`)
* **Client / CLI (`>_`):** Nimmt den Befehl entgegen und gibt ihn an den Docker Daemon (`dockerd`) weiter.
* **`containerd`:** Verwaltet den gesamten Lebenszyklus von Containern, sowie Storage (Speicher) und Networking; lädt Images herunter (`pull`) und hoch (`push`).
* **`runC` (OCI-Runtime):** Die unterste Komponente – erstellt und startet letztlich die eigentlichen Container auf dem Host-System.

## Kurzfassung auf einen Blick

* **Warum Docker:** Pakete mit Code, Abhängigkeiten und Konfiguration laufen überall gleich, lassen sich leicht versionieren und vermeiden „Auf meinem Rechner geht’s“-Probleme.
* **VMs vs. Container:** Virtuelle Maschinen bringen für jede Instanz ein eigenes komplettes Betriebssystem mit (schwerer, langsamer). Container teilen sich das Host-Betriebssystem (leichtgewichtig, schneller Start, bessere Portabilität).
* **Kernprinzip:** Ein **Image** ist die feste Bauanleitung, ein **Container** die daraus gestartete, isolierte Laufzeitumgebung.
* **Architektur im Zusammenspiel:** Der **Client** sendet Befehle an den Host, wo **Registry** (Images), **`dockerd`**, **`containerd`** und **`runC`** zusammenarbeiten, um Container bereitzustellen und auszuführen.