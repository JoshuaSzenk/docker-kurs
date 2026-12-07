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