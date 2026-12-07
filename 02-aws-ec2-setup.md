## Kapitel 2: AWS EC2 Setup (Docker-Host)

### 1. IAM-Rolle für Session Manager
* **Rollenname:** `IAMDocker`
* **Berechtigung (Policy):** `AmazonEC2RoleforSSM`
* **Zweck:** Ermöglicht später den direkten Terminal-Zugriff über den AWS Systems Manager (Session Manager).

### 2. EC2-Instanz Konfiguration
* **Name:** `Docker-Host`
* **Region:** Europa (Stockholm) / `eu-north-1`
* **Betriebssystem (AMI):** Ubuntu Server 26.04 LTS (64-Bit x86)
* **Instance-Typ:** `t3.micro` *(2 vCPUs, 1 GiB RAM – Free Tier eligible)*
* **Key Pair:** `Dockerkey.pem` *(im Downloads-Ordner gesichert)*
* **Netzwerk / Security Group:** `DockerSG` – Eingehender Datenverkehr: *Gesamter Datenverkehr* (`0.0.0.0/0`)
* **IAM-Instance-Profil:** `IAMDocker`
* **Aktueller Status:** Instanz nach dem Setup gestoppt (um keine unnötigen Laufzeit-Credits zu verbrauchen).

### 3. Verbindung zum Server, Basis-Checks & Kostenkontrolle
* **Session Manager:** In der EC2-Konsole bei `Docker-Host` auf **Verbinden** → **SSM Session Manager** → **Verbinden** klicken (Browser-Terminal öffnet sich ohne SSH-Key-Aufwand).
* **Benutzer wechseln:** Startet als `ssm-user`; mit `sudo su` (oder `sudo su - ubuntu`) zu `root` bzw. `ubuntu` wechseln (`whoami` prüft den aktuellen Benutzer).
* **Laufende Befehle stoppen:** Endlos laufende Befehle wie `ping 8.8.8.8` (Internet-Test) mit **`Strg` + `C`** (`Control` + `C`) abbrechen.
* **Instanz-Status immer beenden (Stop):** Wenn gerade nichts mehr gemacht wird, die Instanz in der EC2-Übersicht über **Instance-Status → Instance beenden** anhalten (nicht *Terminieren*, damit nichts gelöscht wird). So gehen keine unnötigen Laufzeit-Credits/Kosten verloren; beim nächsten Start gibt es einfach eine neue öffentliche IPv4-Adresse.

### 4. Wofür das alles gut ist (Kurz erklärt)
* **EC2-Instanz (`Docker-Host`):** Ein virtueller Linux-Computer im AWS-Rechenzentrum. Statt Docker lokal auf deinem eigenen Rechner zu installieren und zu verwalten, hast du hier eine saubere Testumgebung, die du jederzeit starten, anhalten oder komplett zurücksetzen kannst.
* **Security Group (`DockerSG`):** Wie eine Firewall vor deinem Server – sie legt fest, welcher Netzwerkverkehr überhaupt rein darf (hier offen für Tests im Kurs).
* **IAM-Rolle (`IAMDocker`) & Session Manager:** Gibt deinem Server die Erlaubnis, sich mit dem AWS-Session-Manager zu verbinden, damit du direkt im Browser ein Terminal bekommst, ohne dich über komplizierte SSH-Schlüssel einloggen zu müssen.
* **Benutzer (`ssm-user` / `ubuntu` / `root`):** Unterschiedliche Berechtigungsstufen auf Linux – `ubuntu` ist der normale Arbeitsbenutzer, `root` hat volle Admin-Rechte für Installationen und Systemänderungen.

### 5. Docker Engine installieren & prüfen
* **Paketquellen & GPG-Schlüssel einrichten:** `apt-get update` sowie `ca-certificates` und `curl` installiert, den offiziellen Docker-GPG-Schlüssel nach `/etc/apt/keyrings/docker.asc` geladen und das Repository in `/etc/apt/sources.list.d/docker.list` hinterlegt. *Warum wichtig:* Stellt sicher, dass Ubuntu aktuelle Docker-Pakete aus einer vertrauenswürdigen Quelle bezieht (bei mir Docker Engine 29.10.1 statt der älteren 28.1.1 aus dem Kurs).
* **Dienst prüfen & Autostart aktivieren:** Mit `systemctl status docker` geprüft, ob der Docker-Daemon (`dockerd`) aktiv läuft, und mit `systemctl enable docker` den automatischen Start beim Hochfahren aktiviert. *Warum wichtig:* Verhindert, dass Docker nach einem Neustart oder erneuten Starten der EC2-Instanz manuell gestartet werden muss.
* **Test-Container starten:** `docker run hello-world` lädt bei fehlendem lokalem Image das `hello-world`-Image vom Docker Hub, erstellt einen Container und gibt `Hello from Docker!` aus. *Warum wichtig:* Bestätigt Ende-zu-Ende, dass Client, Daemon, Netzwerkzugriff und Container-Ausführung funktionieren.
* **Docker-Arbeitsverzeichnis (`/var/lib/docker`):** Enthält interne Docker-Ordner (wie `containers`, `image`, `network`, `volumes` bzw. `rootfs`). *Warum wichtig:* Zeigt, wo Docker seine internen Daten verwaltet – man sollte dort nichts von Hand verändern und stattdessen für eigene Arbeiten z. B. `/home/ubuntu` nutzen.

### 6. Kurzzusammenfassung: Kapitel 2
In diesem Kapitel habe ich auf AWS eine eigene Ubuntu-Server-Umgebung (`Docker-Host`) aufgebaut und Docker einsatzbereit eingerichtet:

* **Cloud-Server & Sicherheit (`IAMDocker`, `DockerSG`, EC2):** Statt meinen eigenen Rechner zu belasten, läuft Docker auf einer isolierten `t3.micro`-Instanz in der Cloud, die über eine Security Group nach außen abgesichert ist.
* **Zugriff & Verwaltung (Session Manager & Benutzerrechte):** Über die IAM-Rolle kann ich mich direkt im Browser per Session Manager verbinden (ohne SSH-Key-Aufwand) und gezielt zwischen `ubuntu` und `root` wechseln.
* **Docker-Installation & Autostart (`apt`, `systemctl`):** Durch das offizielle Docker-Repository und den GPG-Schlüssel ist eine aktuelle, vertrauenswürdige Docker-Version installiert, die beim Hochfahren automatisch startet.
* **Funktionsprüfung & Kostenkontrolle (`hello-world` & Stop):** Der Test-Container bestätigt, dass Images geladen und Container gestartet werden können; durch das Anhalten (*Stop*) der Instanz nach dem Arbeiten vermeide ich unnötige Kosten.