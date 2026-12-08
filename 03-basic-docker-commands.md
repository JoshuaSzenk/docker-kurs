# Kapitel 3: Basic Docker Commands

## Übersicht: Wichtige Befehle (Host & Docker-Grundlagen)

| Befehl | Kurzbeschreibung | Typischer Einsatz / Hinweis |
| :--- | :--- | :--- |
| `sudo su` | Wechselt in eine Root-Shell auf dem Host | Spart dauerhaftes `sudo` vor Befehlen (Vorsicht: volle Root-Rechte) |
| `exit` | Beendet aktuelle Shell oder Container-Session | Verlässt Root-Shell oder interaktiven Container |
| `ps` | Zeigt laufende Prozesse im aktuellen Kontext | Zeigt, dass Container-Prozesse auf dem Host laufen |
| `docker --help` / `<cmd> --help` | Zeigt Hilfe & Optionen direkt im Terminal | Schnelles Nachschlagen von Befehlen und Flags |
| `docker pull <image>` | Lädt ein Image von Docker Hub herunter | Holt z. B. `nginx` oder `ubuntu:20.04` lokal ab |
| `docker images` | Listet lokal gespeicherte Images auf | Zeigt Repository, Tag, Image-ID und Größe |
| `docker rmi [-f] <image>` | Löscht lokale Images | `-f` erzwingt Löschen trotz abhängiger Container |
| `docker image prune [-a] [-f]` | Räumt ungenutzte Images auf | `-a` löscht alle unreferenzierten Images, `-f` ohne Rückfrage |
| `docker create <image>` | Erstellt einen Container, ohne ihn zu starten | Container landet zunächst im Status `Created` |
| `docker run [OPTS] <image> [CMD]` | Erstellt und startet einen Container in einem Schritt | Kombiniert `create` + `start`; lädt Image bei Bedarf nach |
| `docker run -d <image>` | Startet Container im Hintergrund (*Detached*) | Blockiert das Terminal nicht |
| `docker run -it <image> /bin/bash` | Startet Container mit interaktiver Shell | Wechselt direkt in den Container-Prompt |
| `docker run --rm ...` | Löscht Container automatisch nach Beenden | Ideal für Kurzläufer & Tests, nicht für Dauerbetrieb |
| `docker ps` / `docker ps -a` | Zeigt laufende (`ps`) bzw. alle (`-a`) Container | Zeigt ID, Name, Status (`Up`, `Exited`, `Created`) |
| `docker start <container>` | Startet einen bestehenden/gestoppten Container | Reaktiviert vorhandenen Container inkl. Zustand |
| `docker stop <container>` | Stoppt einen laufenden Container sauber | Status wechselt auf `Exited` |
| `docker exec -it <container> /bin/bash` | Öffnet Shell in einem **laufenden** Container | Statt `login` nutzen, um Hänger zu vermeiden |
| `docker rm [-f] <container>` | Löscht Container | Standardmäßig nur gestoppte; `-f` auch laufende |
| `docker inspect <objekt>` | Zeigt detaillierte technische Infos als JSON | Für Container, Images, Volumes oder Netzwerke |
| `docker logs [-f] <container>` | Zeigt Container-Logs (`stdout` / `stderr`) | `-f` verfolgt Logs live (mit `Strg+C` beenden) |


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

### 4. `docker create` – Container anlegen (ohne Start)
* **Zweck:** Erstellt einen neuen Container aus einem Image im gestoppten Zustand (`created`), startet ihn aber noch nicht automatisch. Falls das Image lokal fehlt, versucht Docker es automatisch von **Docker Hub** herunterzuladen.
* **Syntax:**
  ```bash
  docker create [OPTIONS] IMAGE [COMMAND] [ARG...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker create --name my-container nginx         # Legt den Container "my-container" mit dem Image nginx an (lädt nginx ggf. von Docker Hub)
  docker create --name my-container ubuntu:20.04  # Legt den Container "my-container" gezielt mit Ubuntu 20.04 an
  ```
  * `--name <Name>` vergibt einen eigenen, gut lesbaren Containernamen statt eines zufälligen Namens.
  * Da der Container nur angelegt und nicht gestartet wird, taucht er in `docker ps` noch nicht auf, ist aber mit `docker ps -a` sichtbar.


### 5. `docker start` – Bestehende Container starten
* **Zweck:** Startet einen bereits angelegten oder gestoppten Container, der aktuell nicht läuft. Als Ziel kann der Container-Name oder die Container-ID angegeben werden.
* **Syntax:**
  ```bash
  docker start [OPTIONS] CONTAINER [CONTAINER...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker start my-container              # Startet den Container anhand seines Namens
  docker start abc1234                   # Startet den Container anhand seiner ID (bzw. eines ID-Präfixes)
  docker start container1 container2 ... # Startet mehrere Container gleichzeitig
  ```
  * Nach dem Starten läuft der Container im Hintergrund bzw. gemäß seinem definierten Startbefehl und taucht in `docker ps` auf (solange er nicht sofort wieder beendet wird).

### 6. `docker stop` – Laufende Container sauber stoppen
* **Zweck:** Stoppt einen laufenden Container geordnet (*gracefully*), indem zuerst ein Stoppsignal gesendet wird. Beendet sich der Prozess nicht innerhalb der Timeout-Zeit (Standard: **10 Sekunden**), wird er erzwungen beendet.
* **Syntax:**
  ```bash
  docker stop [OPTIONS] CONTAINER [CONTAINER...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker stop my-container              # Stoppt den Container "my-container" (Standard-Timeout: 10s)
  docker stop -t 30 my-container        # Stoppt "my-container" und wartet bis zu 30 Sekunden auf sauberes Beenden
  docker stop container1 container2 ... # Stoppt mehrere angegebene Container gleichzeitig
  ```
  * Mit `-t <Sekunden>` (bzw. `--time`) passt du die Wartezeit vor dem erzwungenen Abbruch an.
  * Gestoppte Container bleiben erhalten und tauchen weiterhin in `docker ps -a` auf (nicht mehr in `docker ps`).

### 7. `ps` – Laufende Linux-Prozesse anzeigen (Container als Prozess)
* **Zweck:** Zeigt laufende Prozesse auf dem Host-System an. Da ein Docker-Container intern ebenfalls ein normaler Linux-Prozess (bzw. eine Gruppe von Prozessen) ist, lässt sich damit prüfen, ob ein Container-Prozess tatsächlich läuft.
* **Syntax:**
  ```bash
  ps [OPTIONS]
  ```
* **Beispiele & Erklärung:**
  ```bash
  ps a      # Zeigt Prozesse aller Benutzer (nicht nur deiner eigenen)
  ps -A     # Zeigt alle Prozesse auf dem System an
  ps x      # Zeigt Prozesse ohne Terminal-Zuordnung (z. B. Hintergrunddienste / Daemons)
  ps u      # Zeigt den Prozess-Besitzer (User) und ein nutzerfreundlicheres Format
  ```
  * In der Praxis wird oft `ps aux` (oder `ps -ef`) kombiniert, um alle laufenden Prozesse inklusive Benutzer und Hintergrundprozessen zu sehen und z. B. mit `grep` nach einem Container- oder Dienstnamen zu filtern.

### 8. `docker exec` – Befehl in einem laufenden Container ausführen
* **Zweck:** Führt einen Befehl direkt in einem **bereits laufenden** Container aus – ideal, um mit dessen Dateisystem, Prozessen oder Umgebungsvariablen zu interagieren.
* **Syntax:**
  ```bash
  docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker exec my-container ls /usr/src/app  # Führt "ls /usr/src/app" im laufenden Container "my-container" aus und listet den Ordnerinhalt auf
  ```
  * Der Ziel-Container muss laufen (sonst schlägt der Befehl fehl).
  * Besonders geeignet für nicht-interaktive Befehle, die keine Benutzereingabe erwarten (wie `ls`, `cat`, `echo`).

### 9. `docker exec -t` – Pseudo-Terminal (TTY) zuweisen
* **Zweck:** Weist beim Ausführen eines Befehls im laufenden Container ein Pseudo-Terminal (`tty`) zu, damit Ein- und Ausgabefunktionen eines Terminals (z. B. Formatierung, Farben, interaktive Shells wie `bash`) nutzbar sind.
* **Syntax:**
  ```bash
  docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker exec -t my-container ls /app  # Führt "ls /app" im Container "my-container" mit zugewiesenem Pseudo-TTY aus
  ```
  * `-t` bzw. `--tty` hängt ein Pseudo-TTY an den Container an und ermöglicht Terminal-Ein-/Ausgabefunktionen.
  * Für echte interaktive Eingaben (wie eine interaktive `bash`-Shell) wird `-t` in der Praxis meist mit `-i` (`--interactive`) zu `-it` kombiniert.

### 10. `docker exec -i` – Standardeingabe (`STDIN`) offen halten
* **Zweck:** Hält die Standardeingabe (`STDIN`) des Containers offen, sodass du Eingaben (Befehle oder Daten) über `stdin` an den Container senden kannst – gedacht für interaktive Befehle/Anwendungen, die Benutzereingaben erwarten.
* **Syntax:**
  ```bash
  docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker exec -i my-container cat /etc/hostname  # Führt "cat /etc/hostname" im Container "my-container" mit offenem STDIN aus
  ```
  * `-i` bzw. `--interactive` hält `STDIN` offen (auch wenn kein Pseudo-TTY zugewiesen ist).
  * Typisch für interaktive Tools/Shells wie `vim`, `bash`, `sh` oder Anwendungen mit Eingabeaufforderung – in Kombination mit `-t` (`docker exec -it ... bash`) erhältst du eine komfortable interaktive Terminal-Session im Container.

### 11. `docker exec -it` – Interaktives Terminal im Container öffnen
* **Zweck:** Kombiniert `-i` (`STDIN` offen halten) und `-t` (Pseudo-TTY zuweisen), um die I/O-Streams an ein Pseudo-Terminal zu binden und eine interaktive Terminal-Session im laufenden Container zu starten.
* **Syntax:**
  ```bash
  docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker exec -it my-container /bin/bash      # Öffnet eine interaktive Bash-Shell im Container "my-container"
  docker exec -it my-container cat /etc/shells  # Zeigt an, welche Shells im Container verfügbar sind
  ```
  * Statt `/bin/bash` können je nach Container-Image auch andere Shells wie `sh` oder `zsh` verwendet werden (mit `cat /etc/shells` lässt sich prüfen, welche vorhanden sind).

  ### 12. `docker run` – Container in einem Schritt erstellen und starten
* **Zweck:** Erstellt einen neuen Container aus einem angegebenen Image und startet ihn direkt in einem einzigen Schritt (kombiniert quasi `docker create` und `docker start`). Falls das Image lokal noch nicht vorhanden ist, lädt Docker es automatisch von Docker Hub herunter.
* **Syntax:**
  ```bash
  docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker run nginx                       # Erstellt und startet einen Container mit dem neuesten nginx-Image
  docker run --name cont1 ubuntu:20.04   # Erstellt und startet einen Container mit Ubuntu 20.04 und dem Namen "cont1"
  docker run -d nginx                    # Erstellt und startet einen nginx-Container im Hintergrund (Detached Mode)
  ```
  * `-d` (`--detach`) startet den Container im Hintergrund, sodass das Terminal nicht durch die Container-Ausgabe blockiert wird.
  * Ohne `-d` läuft der Container im Vordergrund (*Attached Mode*) und bindet dein aktuelles Terminal an die Ein-/Ausgabe des Containers.

### 13. `docker run -it` – Container direkt mit interaktivem Terminal starten
* **Zweck:** Erstellt und startet einen neuen Container und öffnet sofort eine interaktive Terminal-Session darin (`-i` hält `STDIN` offen, `-t` weist ein Pseudo-TTY zu), sodass du direkt in den Container-Prompt wechselst.
* **Syntax:**
  ```bash
  docker run -it [OPTIONS] IMAGE [COMMAND] [ARG...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker run -it ubuntu /bin/bash  # Erstellt & startet einen Ubuntu-Container und öffnet direkt eine Bash-Shell
  docker run -it ubuntu bash       # Macht dasselbe, sofern "bash" im $PATH des Containers liegt
  ```
  * Im Gegensatz zu `docker exec -it` wird hier ein **neuer** Container erstellt und gestartet (statt einen bereits laufenden anzusteuern).
  * Verlässt du die Shell im Container (z. B. mit `exit`), endet der Hauptprozess des Containers und der Container stoppt.

### 14. `docker run --rm` – Container nach Beenden automatisch löschen
* **Zweck:** Erstellt und startet einen Container und löscht ihn automatisch, sobald der Container-Prozess bzw. die Shell beendet wird. Ideal für einmalige Tests/Kurzläufer, damit keine „toten“ Container (`Exited`) in `docker ps -a` liegen bleiben.
* **Syntax:**
  ```bash
  docker run --rm [OPTIONS] IMAGE [COMMAND] [ARG...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker run --rm ubuntu echo "this will self-destruct"  # Startet Ubuntu, gibt den Text aus und löscht den Container danach sofort
  docker run -it --rm ubuntu bash                        # Öffnet eine interaktive Bash-Shell und löscht den Container beim Verlassen ("exit")
  ```
  * Gut geeignet für kurzlebige Test-Container (z. B. `curl`, `ping` oder schnelle Checks).
  * Nicht für dauerhafte Dienste/Container verwenden (z. B. Webserver oder Datenbanken), da sonst nach dem Stoppen/Beenden der Container samt seines beschreibbaren Dateisystems weg ist.

### 15. `docker inspect` – Detaillierte Systeminformationen (JSON) abrufen
* **Zweck:** Liefert tiefgehende technische Details zu Docker-Objekten wie Containern, Images, Volumes oder Netzwerken im JSON-Format.
* **Syntax:**
  ```bash
  docker inspect [OPTIONS] OBJECT [OBJECT...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker inspect my-container   # Gibt detaillierte Infos zum Container aus (z. B. Name, ID, Netzwerk, Konfiguration)
  docker inspect nginx:latest   # Gibt Infos zum Image "nginx:latest" aus (z. B. Image-ID, Erstellungszeitpunkt und weitere Metadaten)
  ```
  * Funktioniert sowohl für **laufende** als auch für **gestoppte** Container.

### 16. `docker rm` – Einen oder mehrere Container löschen
* **Zweck:** Entfernt einen oder mehrere Container. Standardmäßig werden nur **gestoppte** Container gelöscht, keine laufenden.
* **Syntax:**
  ```bash
  docker rm [OPTIONS] CONTAINER [CONTAINER...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker rm my-container                        # Löscht den gestoppten Container "my-container"
  docker rm container1 container2 container3      # Löscht mehrere angegebene Container auf einmal
  docker rm -f my-container                     # Stoppt "my-container" und löscht ihn, selbst wenn er gerade läuft
  ```
  * Mit `-f` (`--force`) wird ein laufender Container zwangsweise gestoppt (`SIGKILL`) und direkt entfernt.

### 17. `docker rmi` – Ein oder mehrere Docker-Images lokal löschen
* **Zweck:** Entfernt ein oder mehrere Images vom lokalen System, um Speicherplatz freizugeben oder aufzuräumen.
* **Syntax:**
  ```bash
  docker rmi [OPTIONS] IMAGE [IMAGE...]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker rmi my-image                  # Löscht das Image "my-image" vom lokalen System
  docker rmi image1 image2 image3      # Löscht mehrere angegebene Images auf einmal
  docker rmi -f my-image               # Erzwingt das Löschen von "my-image", auch wenn abhängige Container existieren
  ```
  * Mit `-f` (`--force`) lassen sich Images entfernen, auf denen noch Container basieren oder die mehrere Tags haben; im Alltag ist es aber meist sauberer, zuerst die zugehörigen Container mit `docker rm` zu löschen.

### 18. `docker logs` – Container-Logs abrufen und live verfolgen
* **Zweck:** Ruft die Standardausgabe- und Fehlerausgabe-Logs (`stdout` / `stderr`) eines Containers ab. Hilfreich für Troubleshooting, Debugging und das Überwachen laufender Container-Prozesse.
* **Syntax:**
  ```bash
  docker logs [OPTIONS] CONTAINER
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker logs my-container     # Gibt die bisherigen Logs des Containers "my-container" aus
  docker logs -f my-container  # Zeigt die Logs an und aktualisiert das Terminal live mit neuen Einträgen
  ```
  * `-f` (`--follow`) folgt neuen Log-Ausgaben in Echtzeit (lässt sich mit `Strg+C` wieder beenden, ohne den Container zu stoppen).

### 19. `docker --help` / `<command> --help` – Hilfe und Optionen direkt im Terminal anzeigen
* **Zweck:** Zeigt die Hilfedokumentation für Docker (inklusive aller verfügbaren Befehle und Beschreibungen) oder für einen konkreten Unterbefehl (inklusive aller verfügbaren Optionen und Flags) direkt im Terminal an.
* **Syntax:**
  ```bash
  docker --help
  docker <COMMAND> --help
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker --help      # Listet alle verfügbaren Docker-Befehle mit Kurzbeschreibung auf
  docker run --help  # Zeigt alle verfügbaren Optionen und Flags speziell für "docker run" an
  ```
  * Funktioniert bei fast jedem Docker-Befehl (z. B. auch `docker exec --help` oder `docker rm --help`), wenn du eine Option schnell nachschlagen möchtest, ohne den Browser zu öffnen.

### 20. `docker image prune` – Ungenutzte Docker-Images aufräumen
* **Zweck:** Entfernt ungenutzte Docker-Images auf dem Host, um Speicherplatz freizugeben. Standardmäßig werden nur *dangling* Images (ungenutzte Images ohne Tag/Referenz) gelöscht; mit `-a` (`--all`) lassen sich alle Images entfernen, die von keinem Container (auch keinem gestoppten) referenziert werden.
* **Syntax:**
  ```bash
  docker image prune [OPTIONS]
  ```
* **Beispiele & Erklärung:**
  ```bash
  docker image prune     # Löscht ungenutzte "dangling" Images (fragt vorab nach Bestätigung)
  docker image prune -a  # Löscht alle Images, die aktuell von keinem Container verwendet werden
  docker image prune -f  # Überspringt die Sicherheitsabfrage und löscht direkt
  ```
  * Praktisch, um nach vielen Tests oder Updates wieder Plattenplatz auf dem Host freizumachen, ohne jede Image-ID einzeln per `docker rmi` heraussuchen zu müssen
