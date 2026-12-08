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